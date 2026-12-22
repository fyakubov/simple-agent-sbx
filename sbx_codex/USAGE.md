# sbx-codex

Codex in container `sbx-codex`. Requirements, the mount aliases and how `/work` and `/mount` work are in the [root README](../README.md).

## Setup

After the root setup:

```bash
mkdir -p ~/.sbx/codex_home   # Codex's home: settings, credentials, sessions
cd ./sbx_codex
touch .env                   # required by compose; extra environment variables go here
docker compose up -d --build
```

Add to `~/.bashrc`:

```bash
# Mount the current folder (.git read-only), then start the Agent in it
alias sbxcodex='sbxmountgit && docker exec -it -w "/work/${PWD##*/}" sbx-codex codex'
```

Log in on the first `sbxcodex`. The login is kept in `~/.sbx/codex_home`. To use an API key instead, store it in the home once (`-i`, not `-it`, to pipe it in):

```bash
printenv OPENAI_API_KEY | docker exec -i sbx-codex codex login --with-api-key
```

## Config

`etc-codex/` in this folder is mounted read-only at `/etc/codex`. Edit the files here; a new session applies them.

- `requirements.toml` holds locks that the user config, profiles and CLI flags cannot override: the update check, feedback uploads and approval prompts are off, and Codex's own sandbox can only be off, since the container is the sandbox, or `read-only`, which Codex requires to be allowed.
- `config.toml` holds defaults that `~/.codex/config.toml` in the home can override: analytics off, which cannot be locked, and the sandbox and approval values that the requirements allow.

## Use

One project:

```bash
cd ~/my-project
sbxcodex
```

Several projects, the Agent started in one of them:

```bash
cd ~/lib-a && sbxmount
cd ~/lib-b && sbxmount
cd ~/app   && sbxcodex --add-dir /work/lib-a --add-dir /work/lib-b
```

Anything after `sbxcodex` goes to `codex`. A folder mounted while the Agent runs is at `/work/<name>` at once: give Codex the path in the session.

## Version

The version is pinned in `compose.yaml` (`CODEX_VERSION`); a value in `.env` overrides it. The update check is off, and Codex cannot update itself: it is installed as root. To change the version, edit the pin and run `docker compose up -d --build`. This recreates the container and ends running sessions; the home is kept.
