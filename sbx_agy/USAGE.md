# sbx-agy

Antigravity CLI (`agy`) in container `sbx-agy`. Requirements, the mount aliases and how `/work` and `/mount` work are in the [root README](../README.md).

## Setup

After the root setup:

```bash
mkdir -p ~/.sbx/agy_home   # Antigravity's home: settings, credentials, sessions
cd ./sbx_agy
touch .env                 # required by compose; extra environment variables go here
docker compose up -d --build
```

Add to `~/.bashrc`:

```bash
# Mount the current folder (.git read-only), then start the Agent in it without permission prompts
alias sbxagy='sbxmountgit && docker exec -it -w "/work/${PWD##*/}" sbx-agy agy --dangerously-skip-permissions'
```

The container is the sandbox, so `--dangerously-skip-permissions` lets the Agent run commands and tools without asking; deny rules still apply. Remove it from the alias to get the prompts back.

The container has no browser, so log in once with a sign-in URL and paste back the code:

```bash
docker exec -it sbx-agy agy login --no-browser
```

The login is kept in `~/.sbx/agy_home`.

## Use

One project:

```bash
cd ~/my-project
sbxagy
```

Several projects, the Agent started in one of them:

```bash
cd ~/lib-a && sbxmount
cd ~/lib-b && sbxmount
cd ~/app   && sbxagy --add-dir /work/lib-a --add-dir /work/lib-b
```

Anything after `sbxagy` goes to `agy`. A folder mounted while the Agent runs is added with `/add-dir /work/<name>` in the session.

## Version

Google's installer always installs the latest `agy` and cannot pin a version. The binary is owned by root, so it cannot update itself. To update, run `docker compose build --no-cache && docker compose up -d`. This recreates the container and ends running sessions; the home is kept.
