# Getting Started

The [installation guide](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/installation.md) is the complete procedure. The image supplies Claude Code, Git, shell tools and tmux; you supply a Docker host and your own authorized account. No provider account or personal configuration is bundled.

| Step | Canonical guide |
| --- | --- |
| Requirements and host/architecture limits | [Requirements](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/installation.md#requirements) |
| Clone `main` and build all COPY inputs | [Full build context](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/installation.md#obtain-the-full-build-context) |
| First-run authentication and a minimal session | [First session](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/installation.md#first-run-authentication-and-a-first-session) |
| Safe stop/down and persistence | [State safety](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/installation.md#persistence-and-safe-shutdown) |
| Portainer's endpoint-local image/full context | [Portainer](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/installation.md#portainer) |
| Rebuilding and updating | [Maintenance](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/maintenance.md#rebuilding-and-updating) |

Work in `/workspace` as `dev`; the entire `/home/dev` persists user-local Claude and MCP state. A container recreation ends running processes and tmux even when the files survive. Never use `down -v` for a routine update.

`claude --version` proves executable availability. A consenting account holder must complete the supported login flow and a real task before declaring authentication accepted. Headless MCP callbacks are covered separately in [Remote Operation](https://github.com/thetechbenders/DockerCatAgent/wiki/Remote-Operation).

Next: [Architecture](https://github.com/thetechbenders/DockerCatAgent/wiki/Architecture), [Security](https://github.com/thetechbenders/DockerCatAgent/wiki/Security), [Integrations](https://github.com/thetechbenders/DockerCatAgent/wiki/Integrations). [Documentation home](https://github.com/thetechbenders/DockerCatAgent/wiki/Home).
