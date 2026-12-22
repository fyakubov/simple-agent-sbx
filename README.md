# Simple Agent Sandbox

Long-running, extendable sandboxes for coding agents, built from plain Docker configuration. Made for developers who are comfortable adjusting Docker and Compose files and making the setup their own.

Most agent sandboxes are per project, like a dev container. Each has its own home, so the next project starts without the login, settings, memory and sessions of the last one, and folders cannot be added while it runs.

Here each Agent runs in one long-lived container that behaves like a local install: it keeps one home over time and across projects, and project folders can be added or removed while it runs. Unlike a local install, the sandbox decides:

- **Files:** only the folders you mount are visible, read-only or writable, optionally with `.git` read-only so you commit on the host.
- **Tools:** only what the Agent's image installs.
- **Privileges:** no capabilities, no privilege escalation, a non-root user.
- **Network:** Docker's default, open outbound and closed inbound. It can be restricted in the Agent's compose file as needed.

What keeps it simple is that it adds no extra layer. There is no sandbox application, dev container tooling or background service to install and trust: another hidden layer that can have its own vulnerabilities. It is Docker, Compose and standard Linux mounts, configured in a few short files, and every boundary is visible in the Agent's `Dockerfile` and `compose.yaml`.

That also makes it extendable. A packaged sandbox app is quicker to start with, but it decides what can be changed. Here the whole sandbox is configuration you already know how to edit: add tools to the image, restrict the network, mount more folders, tighten or loosen any limit, or add another Agent's sandbox config next to `sbx_claude/`. It is a working starting point, meant to be changed and made your own.

## How it works

- **`/work`** is a bind of `~/.sbx/work` with `rslave` propagation. The aliases below bind-mount a project into `~/.sbx/work/<name>` on the host, and it appears in every agent container at `/work/<name>` at once, without a restart. Nothing stays mounted after a reboot.
- **`/mount`** is for permanent mounts (reference files, shared folders) listed in an Agent's `compose.override.yaml`. Changing them recreates the container.
- **`~/.sbx/<agent>_home`** is the Agent's home: settings, credentials, memory and sessions. It lives outside the repo and survives container re-creation.
- Each Agent's sandbox config is a subfolder (`sbx_claude/`, …). Its `docker compose` commands run from that folder and are only needed for the initial setup and later config changes.
- Day to day, Docker stays in the background: the Agent's start alias (`sbxclaude` for Claude Code) mounts the current folder and opens a session there.

## Requirements

- Linux; a Debian-based distro is recommended.
- Docker Engine and Compose v2, usable without `sudo` (your user in the `docker` group). Under `sudo`, `${HOME}` in the compose files points to root's home. Docker Desktop, rootless and snap Docker are not supported: host mounts do not reliably propagate into their containers.
- `sudo` for `mount`: the mount aliases bind-mount project folders on the host, which needs root.
- `mount`, `umount`, `mountpoint` and `findmnt` (util-linux, installed by default on Debian-based distros). 2.39 or later for a read-only `.git`.
- Propagation `shared` on the mount that holds `~/.sbx/work` (the default on systemd distros).

The containers run as UID/GID 1000, the first user on most installs (`id -u`). If yours differs, change `user:` in the Agent's `compose.yaml`, or files the Agent creates will belong to another user on the host.

Tested on a Debian-based distro.

## Setup

Once per host:

```bash
mkdir -p ~/.sbx/work
findmnt -no PROPAGATION -T ~/.sbx/work   # must say "shared"
mount --version                          # 2.39 or later for a read-only .git
```

Add to `~/.bashrc`:

```bash
# Mount the current folder at /work/<folder name> (skipped if already mounted)
alias sbxmount='d=~/.sbx/work/${PWD##*/}; mkdir -p "$d" && { mountpoint -q "$d" || sudo mount --bind "$PWD" "$d"; }'
# Same, plus the folder's .git mounted read-only on top (skipped if no .git folder)
alias sbxmountgit='sbxmount && { [ ! -d .git ] || mountpoint -q "$d/.git" || sudo mount --bind -o ro "$PWD/.git" "$d/.git"; }'
# Unmount the current folder (and its .git) and remove the empty mount point
alias sbxumount='d=~/.sbx/work/${PWD##*/}; { ! mountpoint -q "$d" || sudo umount -R "$d"; } && rmdir "$d"'
# Unmount every project and remove the empty mount points (run from anywhere)
alias sbxumountall='for d in ~/.sbx/work/*/; do ! mountpoint -q "$d" || sudo umount -R "$d"; done; rmdir ~/.sbx/work/* 2>/dev/null; ls ~/.sbx/work'
```

Then set up an Agent: see [Agents](#agents).

## Use

From a project folder:

```bash
sbxmountgit    # mount at /work/<name>, .git read-only
sbxmount       # mount at /work/<name>, .git writable
sbxumount      # unmount it
sbxumountall   # unmount everything
```

Running a mount alias again reuses the existing mount.

`sbxumount` failing with "target is busy" means a session or shell in a container still uses the folder: exit it first. After unmounting, `sbxumount` removes the mount point with `rmdir`, which only works on an empty folder, so project files are never deleted.

### Permanent mounts

In an Agent's folder, copy `compose.override.example.yaml` to `compose.override.yaml` (gitignored), list host folders under `/mount/<name>`, and run `docker compose up -d`. This recreates the container and ends running sessions; the home is kept.

### What happens to mounts on restart

Mounts are host state, not container state.

| Event | `/work` mounts |
|---|---|
| Host reboot | **Gone.** Empty folders stay in `~/.sbx/work`. Mount again. |
| Container or Docker daemon restart | **Kept.** Docker binds `~/.sbx/work` with everything mounted under it. |
| `docker compose up -d --build`, or `down` then `up` | **Kept**, for the same reason. |
| `sbxumount` while the container runs | **Gone at once**, inside too. |

## Agents

| Folder | Agent | Setup and use |
|---|---|---|
| `sbx_claude/` | Claude Code | [sbx_claude/USAGE.md](sbx_claude/USAGE.md) |
| `sbx_codex/` | Codex | [sbx_codex/USAGE.md](sbx_codex/USAGE.md) |
| `sbx_agy/` | Antigravity CLI | [sbx_agy/USAGE.md](sbx_agy/USAGE.md) |

## Notes

- `sbxmountgit` relies on `mount --bind -o ro` making the mount read-only before it propagates, which util-linux does from 2.39. Older versions set read-only in a second step that does not reach the container.
- `sbxmountgit` protects a normal repo, where `.git` is a folder. Worktrees and submodules, where `.git` is a file, are mounted without that protection.
- Two projects with the same folder name share `/work/<name>`. Rename one first.

## Important

The Agent's work should be reviewed before it is run on the host. Anything it writes into a mounted folder runs as you once it is built, run or opened there, and the sandbox does not protect what runs outside it. Running unreviewed code defeats the purpose of the sandbox: such code may undo it, or leave it in place but widen the Agent's mounts or raise its privileges.

## AI use disclosure

The sandbox design and its configuration are the author's. The configuration was linted with LLM tools, which also researched and wrote some environment settings under the author's direction. `README.md` and each Agent's `USAGE.md` were written or heavily edited with LLM tools, under the author's direction.

## License

[MIT](LICENSE)
