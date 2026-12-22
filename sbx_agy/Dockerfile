FROM node:24-trixie-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates curl git ripgrep tmux less procps \
 && rm -rf /var/lib/apt/lists/*

# Google's installer always fetches the latest agy; it cannot be pinned.
# The binary goes to /usr/local/bin, owned by root, so it cannot replace
# itself at run time. To update: docker compose build --no-cache.
RUN curl -fsSL https://antigravity.google/cli/install.sh -o /tmp/agy-install.sh \
 && bash /tmp/agy-install.sh --dir /usr/local/bin \
 && rm -f /tmp/agy-install.sh \
 && agy --version

USER node
