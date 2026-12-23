# DeployPop architecture

[简体中文](./README.zh-CN.md) · [Build log](../build-log/README.md)

## 001 · System overview

[SVG](./001-overview.en.svg) · [PNG](./001-overview.en.png) · [003 · Follow a release](./003-release.en.md)

![The CLI publishes through a control host and an isolated build host. Visitors reach the app through a gateway.](./001-overview.en.png)

Start at the top left to follow a creator publishing a project. Start at the bottom left to follow a visitor opening its URL. The gateway is a logical component. The control, build and runtime hosts are the three machines.

A solid dot marks a capability we have in place. A half-filled dot marks a controlled experiment. An open dot marks pending work. Only the solid arrow has been tested between hosts as drawn. We still need to connect the CLI, build pipeline and public HTTPS endpoint.

## 003 · Build and release

[Read the walkthrough and implementation references](./003-release.en.md) · [SVG](./003-release.en.svg) · [PNG](./003-release.en.png)

![Proposed release sequence from a project folder to a verified URL.](./003-release.en.png)
