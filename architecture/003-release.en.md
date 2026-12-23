# 003 · Build and release

[简体中文](./003-release.zh-CN.md) · [SVG](./003-release.en.svg) · [PNG](./003-release.en.png) · [003-1 · Build sandbox and image delivery](./README.md#003-1-build-sandbox-and-image-delivery)

Imagine changing a button in a Node.js app from “Submit” to “Send inquiry.” What should happen between running `deploypop` in your project folder and seeing the new button at the same URL?

**This is a proposed workflow.** The CLI can preview local projects. We have tested isolated builds, cross-host scheduling and updates separately. The full CLI-to-HTTPS path is still in development.

![Read down the four lanes for the local computer, control host, build host and runtime host.](./003-release.en.svg)

## Follow one change through the system

The solid arrow represents a tested Swarm scheduling path. Dashed arrows are planned integrations. The build agent and private registry are proposals. Diagram 003-1 proposes testing the registry on the control host. The HTTPS response comes through the app gateway, so each app can keep its own port private.

| Step | What happens | Responsibility |
| --- | --- | --- |
| 01 Preview | Show the files, start command, missing variable names and target app. Upload only after sign-in and confirmation. Current filename filters cannot detect secrets embedded in source | DeployPop CLI |
| 02 Record the release | Before accepting source, check identity, workspace membership and quota. Reuse the app binding on updates. Serialize releases per app and return the same release ID on matching retries | DeployPop handles authorization and release history. Dokploy supplies Project, Environment and Application |
| 03 Build | A worker takes a scoped job. For this npm project with a lockfile, run `npm ci` and the build script inside a temporary gVisor sandbox. Limit time, resources and network access. Clean up the workspace | DeployPop controls the sandbox. The offline test had no third-party dependencies |
| 04 Package | A trusted process checks the output and packages it with a controlled base image. Keep registry credentials outside the sandbox. Record an immutable image digest for this release | Reuse a registry. DeployPop packages the output and binds it to the release |
| 05 Deploy | Point the existing Application at the image. Submit the deployment and correlate it with this release. Reconcile uncertain submissions before retrying | Dokploy provides image sources, a queue and deployment history. DeployPop tracks the mapping |
| 06 Run | Constrain the task to the runtime host. Pull the image and launch it in gVisor on an app-specific network. Verify placement, isolation, limits and readiness | Dokploy configures the service. Swarm schedules it. DeployPop enforces policy and checks the result |
| 07 Verify | Request the app over HTTPS. Confirm the intended service, digest and platform-controlled revision evidence. Then report the URL and success to the CLI | Dokploy and Traefik support routing and certificates. DeployPop owns domain assignment and external verification |

## Why hand off an image?

Dokploy v0.31.13 supports two relevant paths.

- **ZIP upload.** The control side parses the ZIP. If a build host is configured, Dokploy sends files there and runs build commands there. Otherwise it can fall back to the deployment server or the local host. A successful `application.dropDeployment` response acknowledges submission. Selecting a remote host alone does not establish how each untrusted script is isolated.
- **Prebuilt image.** This is the path we propose testing first. DeployPop controls where user code runs. Dokploy deploys the resulting image to the existing service. Choose one path per release to avoid building twice.

We still need to verify that a private image pinned by digest reaches the worker and that service updates preserve isolation and resource settings. Block public use if the required controls cannot be enforced. A default runtime setting alone cannot prove the state of a running task.

## Three acceptance tests

1. **v1** Open the URL on a phone and see “Submit.”
2. **v2** Visit the same URL and see “Send inquiry.” An HTTP 200 from v1 cannot confirm v2.
3. **v3** Deliberately fail the build. Report the failure without submitting a deployment, then confirm the URL still serves v2.

A failure after deployment needs separate handling. Mark the release unverified, inspect live traffic and verify the previous version before claiming recovery.

## Implementation references

[Dokploy v0.31.13](https://github.com/Dokploy/dokploy/tree/v0.31.13)

- [Build Server](https://docs.dokploy.com/docs/core/remote-servers/build-server) · [ZIP API](https://github.com/Dokploy/dokploy/blob/v0.31.13/apps/dokploy/server/api/routers/application.ts#L1114-L1172) · [ZIP → SFTP](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/utils/builders/drop.ts#L15-L104) · [Build dispatch](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/services/application.ts#L179-L245)
- [Docker provider](https://github.com/Dokploy/dokploy/blob/v0.31.13/apps/dokploy/server/api/routers/application.ts#L714-L735) · [Image selection](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/utils/builders/index.ts#L344-L362) · [Deploy](https://github.com/Dokploy/dokploy/blob/v0.31.13/apps/dokploy/server/api/routers/application.ts#L938-L980) · [Deployment history](https://github.com/Dokploy/dokploy/blob/v0.31.13/apps/dokploy/server/api/routers/deployment.ts#L47-L54)
- [Swarm settings](https://docs.dokploy.com/docs/core/applications/advanced) · [Service specification](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/utils/builders/index.ts#L178-L285) · [Network selection](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/services/network.ts#L364-L388) · [Domains](https://docs.dokploy.com/docs/core/domains)
