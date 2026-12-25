# Jenkins

The pipeline is defined in the repository root `Jenkinsfile`. This folder holds a
controller configured entirely as code, so the job can be recreated from scratch.

## Run locally

```bash
cd ci/jenkins
JENKINS_ADMIN_PASSWORD=change-me docker compose up -d --build
```

Open http://localhost:8080 and sign in as `admin`. Configuration as Code creates a
multibranch job, `rtlbench`, that scans the repository every 5 minutes and builds
every branch that has a `Jenkinsfile`.

To enable real-model builds, start the stack with `ANTHROPIC_API_KEY` set. It is
stored as the `anthropic-api-key` credential and bound only in the Benchmark stage
of `PROVIDER=anthropic` builds.

## Pipeline

| stage | what it does |
|---|---|
| Setup | builds `ci/Dockerfile` (Python 3.12 + Icarus Verilog), creates a virtualenv |
| Verify (parallel) | Ruff lint → Warnings NG; reference designs vs testbenches; pytest → JUnit + coverage |
| Benchmark | runs the experiments for the chosen provider |
| Gate | fails the build if pass rate or cost per task crosses the thresholds |
| Report | builds the HTML report, published as **Benchmark Report** on each build |

Build parameters: `PROVIDER` (mock / anthropic), `EXPERIMENTS`, `GATE_EXPERIMENT`,
`MIN_PASS`, `MAX_COST_PER_TASK`.

Each build archives the JUnit XML, coverage, lint output, the HTML report and the
SQLite telemetry database. Concurrent builds of the same branch abort the older one.

## Using an existing Jenkins

Install the plugins in `plugins.txt`, make sure agents can run Docker, add a secret
text credential `anthropic-api-key` (optional), and create a Multibranch Pipeline
pointing at this repository. For push-triggered builds, add a GitHub webhook to
`https://<jenkins>/github-webhook/` (needs the GitHub plugin) instead of polling.
