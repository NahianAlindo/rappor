// Declarative pipeline for rtlbench.
// Requires plugins: Pipeline, Docker Pipeline, JUnit, HTML Publisher,
// Coverage, Warnings Next Generation, Credentials Binding, Workspace Cleanup.
// See ci/jenkins/README.md for a preconfigured controller.

pipeline {
    agent {
        dockerfile {
            filename 'ci/Dockerfile'
            additionalBuildArgs '--pull'
        }
    }

    parameters {
        choice(name: 'PROVIDER', choices: ['mock', 'anthropic'],
               description: 'mock runs offline; anthropic calls the real API (billed).')
        string(name: 'EXPERIMENTS', defaultValue: '',
               description: 'Experiment globs. Empty = experiments/mock/*.yaml for mock, experiments/*.yaml for anthropic.')
        string(name: 'GATE_EXPERIMENT', defaultValue: 'mock-cascade',
               description: 'Experiment whose latest run must pass the gate.')
        string(name: 'MIN_PASS', defaultValue: '0.85', description: 'Minimum pass rate (0-1).')
        string(name: 'MAX_COST_PER_TASK', defaultValue: '0.005', description: 'Maximum USD per task.')
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
        disableConcurrentBuilds(abortPrevious: true)
        buildDiscarder(logRotator(numToKeepStr: '30', artifactNumToKeepStr: '10'))
    }

    environment {
        // PATH is not overridden: that is unreliable inside container agents.
        // Each step activates the virtualenv instead.
        ACTIVATE = '. .venv/bin/activate'
        RTLBENCH_DB = 'results/telemetry.db'
    }

    stages {
        stage('Setup') {
            steps {
                sh '''
                    python -m venv .venv
                    $ACTIVATE
                    pip install -q -e ".[dev]"
                    python --version
                    iverilog -V 2>&1 | head -n 1
                    mkdir -p reports results
                '''
            }
        }

        stage('Verify') {
            parallel {
                stage('Lint') {
                    steps {
                        sh '$ACTIVATE && ruff check --output-format=concise rtlbench tests > reports/ruff.txt || true'
                    }
                    post {
                        always {
                            recordIssues(tools: [flake8(id: 'ruff', name: 'Ruff', pattern: 'reports/ruff.txt')],
                                         qualityGates: [[threshold: 1, type: 'TOTAL', unstable: true]])
                        }
                    }
                }
                stage('Reference designs') {
                    steps {
                        sh '$ACTIVATE && rtlbench check-tasks'
                    }
                }
                stage('Unit tests') {
                    steps {
                        sh '''
                            $ACTIVATE
                            pytest -q --junitxml=reports/junit.xml \
                                   --cov=rtlbench --cov-report=xml:reports/coverage.xml
                        '''
                    }
                    post {
                        always {
                            junit testResults: 'reports/junit.xml', allowEmptyResults: false
                            recordCoverage(tools: [[parser: 'COBERTURA', pattern: 'reports/coverage.xml']],
                                           sourceCodeRetention: 'EVERY_BUILD')
                        }
                    }
                }
            }
        }

        stage('Benchmark') {
            steps {
                script {
                    def exps = params.EXPERIMENTS?.trim()
                    if (!exps) {
                        exps = params.PROVIDER == 'mock' ? 'experiments/mock/*.yaml' : 'experiments/*.yaml'
                    }
                    if (params.PROVIDER == 'anthropic') {
                        withCredentials([string(credentialsId: 'anthropic-api-key', variable: 'ANTHROPIC_API_KEY')]) {
                            sh "\$ACTIVATE && rtlbench --db \"\$RTLBENCH_DB\" run --no-cache ${exps}"
                        }
                    } else {
                        sh "\$ACTIVATE && rtlbench --db \"\$RTLBENCH_DB\" run --no-cache ${exps}"
                    }
                }
            }
        }

        stage('Gate') {
            steps {
                script {
                    def out = sh(returnStdout: true, script: """
                        \$ACTIVATE
                        rtlbench --db "\$RTLBENCH_DB" gate '${params.GATE_EXPERIMENT}' \
                            --min-pass '${params.MIN_PASS}' \
                            --max-cost-per-task '${params.MAX_COST_PER_TASK}'
                    """).trim()
                    echo out
                    currentBuild.description = "${params.PROVIDER}: ${out}"
                }
            }
        }

        stage('Report') {
            steps {
                sh '$ACTIVATE && rtlbench --db "$RTLBENCH_DB" report --html reports/site/index.html --markdown reports/summary.md'
            }
        }
    }

    post {
        always {
            publishHTML(target: [reportName: 'Benchmark Report', reportDir: 'reports/site',
                                 reportFiles: 'index.html', keepAll: true,
                                 alwaysLinkToLastBuild: true, allowMissing: true])
            archiveArtifacts artifacts: 'reports/**, results/telemetry.db',
                             allowEmptyArchive: true, fingerprint: true
        }
        failure {
            echo 'Build failed: see the stage logs and the Benchmark Report.'
        }
        cleanup {
            cleanWs(deleteDirs: true, disableDeferredWipeout: true)
        }
    }
}
