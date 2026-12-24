# 003 · Build and release

[简体中文](003-release.zh-CN.md) · [Overview](README.md) · [SVG](003-release.en.svg) · [PNG](003-release.en.png)

Suppose you change “Submit” to “Send inquiry” and run `npx deploypop deploy` again. The old page could still return HTTP 200. How does DeployPop know which version is live?

![Seven steps from local preview to a verified HTTPS response.](003-release.en.png)

## Follow one change through the system

1. **Preview.** The [CLI](https://github.com/deploypop/cli) shows the project type, files and data plan. The creator reviews the destination before confirming the upload.
2. **Record.** The API checks workspace membership and limits, reuses the app binding and records a release.
3. **Build.** The [Build Agent](https://github.com/deploypop/server/blob/main/docs/build.md) runs project scripts in a sandbox. A failed build stops here.
4. **Package.** The platform checks the output and pushes an image to a private registry. The API records its digest. The `built` state means the image is ready.
5. **Stage.** The [Publisher](https://github.com/deploypop/server/blob/main/docs/publisher.md) creates a separate candidate for the same app.
6. **Run.** Swarm schedules the service. The runtime pulls the image by digest. The publisher checks the candidate and then the original URL through the gateway.
7. **Verify.** The publisher matches the release and image before marking the release `verified`. The CLI independently checks both values over public HTTPS before offering the link.

## What happens if the next build fails?

The previous verified version keeps serving the URL when a build fails. During a routing change, requests can briefly fail. If the public check fails, use `npx deploypop status` to check the live version. A failed check alone cannot establish that the app rolled back.

The [public test](https://github.com/deploypop/.github/blob/main/build-log/README.md#sharing-a-verified-https-link) used a static site. [Private tests](https://github.com/deploypop/.github/blob/main/build-log/README.md#verified-updates-and-rollback) also covered Vite and Node.js. Check the actual form and its data separately.
