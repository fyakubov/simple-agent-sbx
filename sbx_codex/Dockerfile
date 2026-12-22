FROM node:24-trixie-slim

# set in compose.yaml
ARG CODEX_VERSION

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates curl git ripgrep tmux less procps \
 && rm -rf /var/lib/apt/lists/*

RUN npm install -g "@openai/codex@${CODEX_VERSION}" \
 && npm cache clean --force

USER node
