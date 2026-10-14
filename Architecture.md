# Architecture

One Debian container provides one interactive Claude Code environment. Docker Compose owns runtime configuration. There is no HTTP service, orchestration layer or hosted control plane.

| Question | Canonical explanation |
| --- | --- |
| How is Claude installed, and what does health mean? | [Image/process model](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/architecture.md#image-and-process-model) |
| Which Compose files are optional? | [Base and overlays](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/architecture.md#compose-profiles-and-overlays) |
| Which files survive recreation? | [Storage and identity](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/architecture.md#storage-and-identity) |
| What is the runtime user and SSH privilege difference? | [Identity/capability model](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/architecture.md#storage-and-identity) |
| How do login, expiry and revocation affect persisted state? | [Authentication lifecycle](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/architecture.md#authentication-state-lifecycle) |
| Where are filesystem/network trust boundaries? | [Boundaries](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/architecture.md#filesystem-and-network-trust) |
| Why were these choices made? | [Architecture decisions](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/architecture-decisions.md) |

The base runs UID/GID 1000 and publishes no ports. SSH explicitly adds a root daemon while keeping `dev` login shells; its own host-key volume persists server identity. Vault access is absent by default and read-only when that overlay is selected. Mem remains user-local and optional.

Preserving home files does not guarantee provider authorization remains valid. Read-only mounts do not prevent data disclosure. Use [Security](https://github.com/thetechbenders/DockerCatAgent/wiki/Security) for the consequences and [Maintenance](https://github.com/thetechbenders/DockerCatAgent/wiki/Operations) for updates/recovery.

[Documentation home](https://github.com/thetechbenders/DockerCatAgent/wiki/Home).
