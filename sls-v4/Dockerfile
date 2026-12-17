# syntax=docker/dockerfile:1
# Node 26 is the Active LTS line (maintenance from 2027-10-20, end of life 2029-04-30).
# Debian 13 "trixie" ships Python 3.13. Unlike node:24, the node:26 image does not bundle yarn.
FROM node:26.15.0-trixie

ARG NPM_VERSION=12.2.3
ARG AWSCLI_VERSION=2.44.2
ARG SLS_VERSION=4.11.0
ARG PNPM_VERSION=12.29.0
ARG YARN_VERSION=1.22.22

LABEL org.opencontainers.image.title="anp" \
      org.opencontainers.image.description="AWS CLI, Node, Python & Serverless framework (osls)" \
      org.opencontainers.image.source="https://github.com/halx4/anp"

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Python
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3 python3-pip python3-venv python-is-python3 unzip \
 && rm -rf /var/lib/apt/lists/*

# AWS CLI v2 (uname -m gives x86_64 or aarch64, so the image builds for amd64 and arm64)
RUN curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-$(uname -m)-${AWSCLI_VERSION}.zip" -o /tmp/awscliv2.zip \
 && unzip -q /tmp/awscliv2.zip -d /tmp \
 && /tmp/aws/install \
 && rm -rf /tmp/awscliv2.zip /tmp/aws

# npm (the Node image bundles npm 11; pinned here to 12)
RUN npm install -g --no-fund --no-audit "npm@${NPM_VERSION}" \
 && npm cache clean --force

# pnpm, osls (sls), yarn
RUN npm install -g --no-fund --no-audit \
      "pnpm@${PNPM_VERSION}" \
      "osls@${SLS_VERSION}" \
      "yarn@${YARN_VERSION}" \
 && npm cache clean --force

RUN node --version
RUN npm --version
RUN python --version
RUN pip --version
RUN aws --version
RUN sls --version
RUN yarn --version
RUN pnpm --version
