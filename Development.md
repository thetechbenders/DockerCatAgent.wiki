# Development

Start with the [development guide](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/development.md) and [contribution guide](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/CONTRIBUTING.md). Select defined work from live issues and keep changes focused and reviewable.

| Topic | Source |
| --- | --- |
| Source layout and runtime files | [Source layout](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/development.md#source-layout) |
| Shell/Compose/static checks | [Local validation](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/development.md#local-static-checks) |
| Building and disposable runtime regression tests | [Build/runtime](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/development.md#build-and-runtime) |
| Optional trusted proxy CA build secret | [Build-network CA](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/development.md#optional-trusted-build-network-ca) |
| Exact-head CI and review evidence | [CI evidence](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/development.md#ci-evidence-and-documentation-review) |
| Manual versus synthetic acceptance | [Validation matrix](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/validation.md) |
| Security reporting | [Private reporting policy](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/SECURITY.md) |
| Product direction and dependencies | [Roadmap](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/ROADMAP.md) |
| Accepted choices and outstanding decisions | [Architecture decisions](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/architecture-decisions.md) |
| Wiki review/export/publish separation | [Wiki synchronization](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/wiki-publishing.md) |
| Issues, labels, milestones and project status | [Repository governance](https://github.com/thetechbenders/DockerCatAgent/blob/db1852e53486a6b1c84a699d61aeff31ac099011/docs/github-management.md) |

CI must use harmless fixtures without personal Claude/Mem secrets. Static checks and version output cannot stand in for real OAuth, host or hardware acceptance. Inspect the run's exact head SHA and resolve failures/warnings before claiming success.

The foundation source was merged through [PR #1](https://github.com/thetechbenders/DockerCatAgent/pull/1); green CI does not establish product acceptance or authorize a release. No license has been selected, and distribution still requires an owner decision.

[Documentation home](https://github.com/thetechbenders/DockerCatAgent/wiki/Home).
