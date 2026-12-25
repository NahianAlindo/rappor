# Build environment for the Jenkins pipeline: Python + Icarus Verilog.
FROM python:3.12-slim-bookworm

RUN apt-get update \
 && apt-get install -y --no-install-recommends iverilog git \
 && rm -rf /var/lib/apt/lists/*

# Jenkins runs the container as the agent's uid, which has no home here.
ENV HOME=/tmp \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONDONTWRITEBYTECODE=1
