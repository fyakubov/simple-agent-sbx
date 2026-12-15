# sbx-claude

Claude Code in container `sbx-claude`. Requirements, the mount aliases and how `/work` and `/mount` work are in the [root README](../README.md).

## Setup

After the root setup:

```bash
mkdir -p ~/.sbx/claude_home   # Claude's home: settings, credentials, sessions
cd ./sbx_claude
touch .env                    # required by compose; extra environment variables go here
docker compose up -d --build
```

Add to `~/.bashrc`:

```bash
# Mount the current folder (.git read-only), then start the Agent in it
alias sbxclaude='sbxmountgit && docker exec -it -w "/work/${PWD##*/}" sbx-claude claude'
```

Log in on the first `sbxclaude`. The login is kept in `~/.sbx/claude_home`. Or set `ANTHROPIC_API_KEY` in `.env` to use an API key instead of a login.

## Use

One project:

```bash
cd ~/my-project
sbxclaude
```

Several projects, the Agent started in one of them:

```bash
cd ~/lib-a && sbxmount
cd ~/lib-b && sbxmount
cd ~/app   && sbxclaude --add-dir /work/lib-a /work/lib-b
```

Anything after `sbxclaude` goes to `claude`. A folder mounted while the Agent runs is added with `/add-dir /work/<name>` in the session.

## Version

The version is pinned in `compose.yaml` (`CLAUDE_CODE_VERSION`); a value in `.env` overrides it. Autoupdate, telemetry and error reporting are off. To change it, edit the pin and run `docker compose up -d --build`. This recreates the container and ends running sessions; the home is kept.
