# DeployPop architecture

[简体中文](README.zh-CN.md) · [CLI quickstart](https://github.com/deploypop/cli#quickstart) · [Go server](https://github.com/deploypop/server) · [Build log](../build-log/README.md)

## 001 · System overview

Creators can upload static sites in the browser or use the CLI and Skill for static sites, Node.js and Go apps. Visitors open the app directly through the gateway. The build host stays out of the visitor’s request path.

[SVG](001-overview.en.svg) · [PNG](001-overview.en.png) · [Resource model](https://github.com/deploypop/server/blob/main/docs/architecture.md)

![The control, build and runtime hosts serve two paths, publishing and visiting.](001-overview.en.png)

- [Runtime settings and outbound HTTPS](../build-log/README.md#runtime-settings-and-outbound-https) passed separate local tests. Hosted container integration and rollout are pending.
- **Website-only releases** passed the [first production switch](../build-log/README.md#my-apps-waits-for-session-recovery). Seven other roles and migration history stayed unchanged. Production rollback remains untested.
- [Third-party sign-in](../build-log/README.md#google-and-github-sign-in-buttons) on the main site offers Google in external testing and GitHub. [Google sign-in without a second code](../build-log/README.md#google-sign-in-without-a-second-code) is live for eligible accounts. Workspace reuse passed in isolation. Real account sign-in is pending. WeChat is on hold.
- **Available now** — Verify your email to publish 10 static sites and one Node.js or Go app for free. Managed databases require Node.js. Visitors need no account. [My Apps](../build-log/README.md#daily-traffic-and-device-breakdown) shows views, estimated visitors and devices for each of the last seven days.
- **Custom domains** — [Connect one domain](../build-log/README.md#connect-a-custom-domain) per published app. HTTPS was tested with a private CA. Public issuance for a third-party domain is pending verification.
- **Platform upgrades** — [Signed upgrades](../build-log/README.md#upgrading-deploypop-with-its-own-cli) passed live checks. Rollback across a database change was tested in isolation.
- **Go deployment** — Hosted apps use the official proxy for public modules. It sees module paths and versions. Platform builds still use preloaded modules. See the [in-place Gin update](../build-log/README.md#go-deployment-with-the-npm-cli).
- **Skill updates** — [Skill 0.6.0](../build-log/README.md#signed-updates-for-the-deploypop-skill) checks for signed updates on use. Earlier installations require one manual upgrade.
- **Coding agents** — [Skill 0.5.0](../build-log/README.md#local-agents-fix-and-retest-projects) supports authorized source edits and local checks before browser approval.
- **Local repairs** — [Fix website files before publishing](../build-log/README.md#fix-website-files-before-publishing) or copy a task for a local coding agent.
- **Manual controls** — [Pause and resume an app](../build-log/README.md#pause-and-resume-an-app) at the same URLs. The app keeps its data and slot.
- **App deletion** — [Delete an app](../build-log/README.md#delete-an-app-and-free-its-slot) to stop serving all URLs and free the slot. The subdomain stays reserved.
- **Prototype only** — [sleep and wake](../build-log/README.md#what-happens-when-someone-visits-a-sleeping-app) and [private access](../build-log/README.md#public-and-private-apps) are outside the hosted release.

## 003 · Build and release

[Follow a change from the project folder to the live URL](003-release.en.md) · [SVG](003-release.en.svg) · [PNG](003-release.en.png)

![The CLI verifies the public URL after the publisher checks the candidate and the live route.](003-release.en.png)

## 003-1 Build sandbox and image delivery

[Original sketch (SVG)](003-1-delivery.en.svg) · [PNG](003-1-delivery.en.png) · [Early proposal](https://github.com/deploypop/.github/blob/fec70e7bcc068ffdc6c660fa75eed92c8aa190e9/architecture/003-release.en.md)

This earlier design explored Dokploy. The current [Publisher](https://github.com/deploypop/server/blob/main/docs/publisher.md) schedules a candidate directly through Swarm. See 003 above for the current flow.
