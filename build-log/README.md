# DeployPop build log

[简体中文](./README.zh-CN.md) · [Architecture](../architecture/README.md)

We're building a CLI to publish an existing web app from its project folder. These notes cover what we tried, what we learned and what we want to test next.

## 2026-12-23

### Can several apps share a runtime host?

We ran 20 small Node.js test services on one host. Each had a gVisor sandbox and its own network. In a separate experiment, a temporary gateway received 21 concurrent requests for a sleeping app. One instance started, all requests succeeded, and the single POST reached the app once. The gateway is still a prototype.

We also ran an offline npm build without third-party dependencies. The next question is how to connect that isolated build to a real release. Our [release sketch](../architecture/003-release.en.md) shows a proposed handoff. A trusted process packages the build output, then Dokploy deploys the image.

**End-to-end test** — Publish v1 over HTTPS, update the same URL to v2, then break the v3 build and check that visitors still get v2.

### Does a creator need a Git repository to deploy?

We drew [a closer look at the build and image handoff](../architecture/README.md#003-1-build-sandbox-and-image-delivery). The proposed CLI uploads a snapshot from the project folder. Each app gets its own image repository inside one shared registry. Our next integration check is whether a worker without a cached image can pull the exact version built for that app.

### Can object storage hold our images?

We compared saving a full archive for each release with keeping the registry API and storing layers and manifests in object storage. Archives can repeat the same base layers. A registry backed by object storage could free up local disk, though Docker would still cache images. We plan to change a few lines in a second release, measure the extra bytes stored and test a pull with an empty cache.

## 2026-12-22

### What will leave my laptop?

We added a local preview for plain HTML, Vite and Node.js projects. It lists candidate files and their total size without running scripts or uploading anything. The filters use filenames, so a secret pasted inside a source file can still slip through.

We also decided that updating an app should reuse its existing deployment target. Each release gets its own record, so we can distinguish a failed update from a working live version.
