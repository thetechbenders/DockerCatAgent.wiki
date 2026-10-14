# DockerCatAgent documentation

DockerCatAgent is a self-hosted Claude Code terminal environment with persistent home/workspace and optional SSH, vault and MCP access. The foundation source is on `main` following [PR #1](https://github.com/thetechbenders/DockerCatAgent/pull/1), but there is no published release, registry image or production approval.

These navigation pages are maintained as reviewed source in the repository and published separately under the [synchronization procedure](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/wiki-publishing.md). The [repository guides](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/README.md) remain canonical, and [validation evidence](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/validation.md) separates implemented features from pending account and host acceptance.

## Start here

1. Read [Getting Started](https://github.com/thetechbenders/DockerCatAgent/wiki/Getting-Started) for requirements, full-context installation, authentication and a first session.
2. Review [Architecture](https://github.com/thetechbenders/DockerCatAgent/wiki/Architecture) and [Security](https://github.com/thetechbenders/DockerCatAgent/wiki/Security) before granting filesystem or account access.
3. Choose [Remote Operation](https://github.com/thetechbenders/DockerCatAgent/wiki/Remote-Operation) and [Integrations](https://github.com/thetechbenders/DockerCatAgent/wiki/Integrations) only if those optional features are needed.
4. Use [Maintenance and Recovery](https://github.com/thetechbenders/DockerCatAgent/wiki/Operations) for updates, volume safety, logs and troubleshooting.

## Documentation map

| Section | Topics |
| --- | --- |
| [Getting Started](https://github.com/thetechbenders/DockerCatAgent/wiki/Getting-Started) | Introduction, requirements, installation, login, first Claude session, image updates |
| [Architecture](https://github.com/thetechbenders/DockerCatAgent/wiki/Architecture) | Image, Compose overlays, persistent volumes, runtime identities, filesystem/network boundaries, authentication lifecycle |
| [Remote Operation](https://github.com/thetechbenders/DockerCatAgent/wiki/Remote-Operation) | SSH keys/host identity, localhost/VPN, tmux observation, mobile clients, callbacks, connection failures |
| [Integrations](https://github.com/thetechbenders/DockerCatAgent/wiki/Integrations) | Obsidian mount/write risks, Mem/headless OAuth, tool/account scopes, personal instructions, future MCP recipes |
| [Maintenance](https://github.com/thetechbenders/DockerCatAgent/wiki/Operations) | Rebuild/update, state, draft backup/restore, resource limits, diagnostics, upgrade/recovery |
| [Development](https://github.com/thetechbenders/DockerCatAgent/wiki/Development) | Source layout, build, CI/tests, local acceptance, contribution, security reports, decisions |
| [Security](https://github.com/thetechbenders/DockerCatAgent/wiki/Security) | Threat model, credentials, privileges, disclosure and residual risk |
| [Roadmap](https://github.com/thetechbenders/DockerCatAgent/wiki/Roadmap) | Milestones, dependencies, foundation gates, exploratory work and non-goals |

## Status and evidence

A successful version check or CI build does not validate a real Claude/Mem account, ARM64 hardware, Portainer deployment, remote mobile client or recovery of credentials. Use the [acceptance matrix](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/validation.md), [GitHub issues](https://github.com/thetechbenders/DockerCatAgent/issues) and the merged [foundation PR #1](https://github.com/thetechbenders/DockerCatAgent/pull/1) for implementation history and the remaining acceptance scope.

No license has been selected. Owners must approve licensing and any later release/distribution. See [contributing](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/CONTRIBUTING.md) and [private security reporting](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/SECURITY.md).
