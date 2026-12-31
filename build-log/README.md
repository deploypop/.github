# DeployPop build log

[简体中文](./README.zh-CN.md) · [Architecture](../architecture/README.md)

[Try the CLI](https://github.com/deploypop/cli#quickstart) · [Go server](https://github.com/deploypop/server)

These notes record tests and limitations at the time of each experiment. For the current release flow, see the [architecture walkthrough](../architecture/003-release.en.md).

## 2026-12-31

### Google sign-in without a second code

Google sign-in now skips the extra email code for eligible accounts. An isolated test restored the original app list. Real account sign-in remains unverified.

Yesterday’s release still required an email code after Google authorization for an existing email account. A verified Gmail or Google Workspace address can now link to the matching account and open its workspace if no other Google identity is linked. New users can still register directly. Existing bindings cannot be replaced. Addresses outside Google’s authority still require verification. GitHub sign-in is unchanged.

We created an email account and an app in a temporary database. With simulated Google authorization, the browser showed the existing app immediately and again after refresh. There was no extra code request or duplicate account. The signed release passed platform checks and simulated cancellation callbacks in production. Google remains in external testing. Next we will verify first sign-in and return visits with an approved account.

### My apps waits for session recovery

The fix for the sign-in flash is live. In isolated tests, signed-in visitors never saw the sign-in form during recovery or retry.

My apps used to display the form before restoring the session. It now checks the current device when the panel opens, shows the form only when sign-in is required and offers a retry on connection errors. We delayed the homepage identity check and session responses, then checked each frame during reopening, late replies and retries. The original app remained visible after a refresh with simulated Google authorization.

This was our first website-only production rollout. After signature checks and preview, we replaced the website container. The other seven roles and migration history stayed unchanged. Guest access, keyboard focus return and the deployment guide passed on both public hosts. Restarting the site clears in-memory sessions, so existing users may need to sign in once more. Production rollback remains untested.

### Runtime settings and outbound HTTPS

Skill 0.8.1 is live. Four older versions updated automatically in our tests. Users approve settings at deployment.

Use [CLI 0.6.0](https://github.com/deploypop/cli/releases/tag/v0.6.0) to choose settings for a Node.js or Go app locally. Environment files stay on your computer. Selected values travel separately and reach the app at runtime. Runtime settings and public HTTPS are live. We tested sign-in, credential rotation and rollback in an isolated Swarm.

We verified automatic updates to [Skill 0.8.1](https://github.com/deploypop/skills/releases/tag/v0.8.1) from 0.6.0, 0.7.0, 0.7.1 and 0.8.0. The earlier reinstall prompt for 0.8.0 can be ignored. With updates enabled, the next online use at least 24 hours after the last check picks up the release. Neither updates nor previews send configuration values.

The test dashboard stayed online after a failed update and kept its new credential after a code rollback. The sandbox could not resolve the proxy name, and a dynamic address changed on restart. Pinning an address on each app’s network fixed both issues. A temporary production sandbox reached a public HTTPS site and was denied access to internal names and nonstandard ports. Check sign-in and data access in each real app.

### Recovering an upload receipt

In an isolated test, the CLI recovered a queued release after three lost responses with no extra upload. This change is not live yet.

We dropped the responses after creating the app, registering the release and accepting the ZIP. Running the command again left one app, one release, one upload and one build job. The test stopped at the queue. Separate browser tests covered interrupted progress checks and distinguished cancellation from failure.

## 2026-12-30

### CLI and signed Skill release

CLI 0.5.1 and signed Skill 0.7.1 are available. We checked the new Go build diagnostics against a previous failure.

We first shipped CLI 0.5.0 and Skill 0.7.0. The package downloaded from [npm](https://www.npmjs.com/package/deploypop/v/0.5.0) matched the tested archive byte for byte. [Skill 0.6.0](https://github.com/deploypop/skills/releases/tag/v0.6.0) fetched the [signed update](https://github.com/deploypop/skills/releases/tag/v0.7.0) from GitHub. Both static and Go preflight checks then worked offline. Earlier versions need a one-time reinstall.

We downloaded CLI 0.5.1 from [npm](https://www.npmjs.com/package/deploypop/v/0.5.1), checked the archive and replayed the error code and two zero counters from the failed build using a simulated API. The CLI points to go.sum, the module proxy or preloaded modules and a local compile command. Missing counters alone do not trigger that advice. Skill 0.7.0 automatically upgraded to [signed version 0.7.1](https://github.com/deploypop/skills/releases/tag/v0.7.1) and passed offline preflight.

### Go deployment with the npm CLI

A signed upgrade enabled the official Go proxy for hosted apps. An in-place Gin update reused 30 cached modules and downloaded one.

The first release used only the standard library. After browser approval of three files, the hosted build took about 34 seconds. The homepage and API returned the same release ID and image digest as the CLI. Clicking the button produced a new response ID at browser widths of 1440, 390 and 320 pixels.

The first Gin build lacked dependencies and failed. The original app stayed online. With the proxy enabled, CLI 0.5.0 reported 30 module downloads, zero cache hits and a build time of about 96 seconds. The URL and slot count stayed the same. The API identified Gin, and the button worked at all three widths. We removed the temporary proxy setting after this test.

We then included the proxy choice in the signed builder, keeping the existing configuration checks. Signature verification and deployment passed. The previous signed version remains available for rollback. We tested rejection of a modified binary, upgrade and rollback in isolation. We did not roll back production. Platform builds still use preloaded modules.

Using CLI 0.5.1 from npm, we added a public UUID dependency to the same app. The build took about 91 seconds. The URL and slot count stayed the same. Three requests returned distinct UUIDs, each matching its response header. The homepage and API served the same new image. The button worked at all three widths.

The proxy sees public module paths and versions. Self-hosted builders default to offline operation. Check the [module source](https://github.com/deploypop/server/blob/main/docs/build.md#go-modules) before building. Go and Node.js share a single backend slot. Only Node.js supports managed databases. Next we plan to check the guidance users see during a proxy outage.

### Agent prompts on the homepage

The [homepage](https://deploypop.com/) and the [agent guide](https://deploypop.com/deploy) are live on the apex domain. A prompt copied from the original site led to a verified deployment after browser approval.

We tested the [DeployPop skill](https://github.com/deploypop/skills) installations for Codex and Claude Code and the temporary CLI setup used without a skill. All three listed the same four sample files. Browser tests covered drag and drop and manual copying when clipboard access was blocked.

The desktop and mobile prompts in both languages linked to the same guide. Using the installed skill, we published a pace calculator and opened it as a visitor at 1440 and 390 pixels. Changing the distance from 5 to 10 km for a 30-minute run changed the pace from 6 to 3 minutes per km.

The first rollout stopped when the release tool tried to stop a retired container that had already been removed. We restored the signed site and fixed that step before switching again. In a separate simulation, cancelling, timing out or changing files during review prevented upload. A failed homepage check withheld the share link. Two hosts verified the certificate and the contents of both pages. A first-time sign-in and full deployment in a second client remain untested.

### Reproducible website builds

A clean checkout now builds the homepage, dashboard, website service and design system together. The standalone website archive matched the one produced by the full platform packaging process byte for byte.

The 19 website tests passed, and browser checks covered 79 components and 356 presets. We also [updated the release tool](https://github.com/deploypop/server/commit/05e358a600f7a86aab2a6a61773d9daf6fbdd15b) to handle an already removed website container and verify separately signed ingress changes. This repository change did not trigger a production rollout.

### Website-only releases

We opened the [website code](https://github.com/deploypop/website) under MIT. Website-only releases and rollbacks passed an isolated rehearsal. The production release tool has yet to be upgraded.

We cloned the public repository without signing in, signed a release manifest with a temporary key and checked both hostnames against the packaged Node service on loopback. The homepage and agent guide matched the reviewed hashes. We simulated SSH, image builds and container changes. The [release tool](https://github.com/deploypop/server/blob/main/deploy/platform/managed.md#website-only) requested one website build and kept the other seven roles unchanged. We also simulated a failed check and an interrupted switch. A real container switch still needs a separate maintenance window.

### Google and GitHub sign-in buttons

The main site now offers Google in test mode and GitHub. Both buttons opened the provider’s sign-in page. Signing in with a real account remains untested.

We simulated authorization responses from Google, GitHub and WeChat. In local browser tests, closing My apps or refreshing the page kept the user signed in. A selected site stayed on the device through authorization and still required explicit approval before upload. With a local API and a disposable database, we verified that email sign-in restored the same app list without another code. We also checked that matching email addresses alone could not link an existing account and that a revoked account could not sign back in.

With the Google test client and the GitHub app configured, the website offered both options. We checked the callback address and requested permissions in each sign-in link. The API returned only the site origin and public client IDs. WeChat registration is on hold.

Before switching, we restored backups in isolated databases and verified the upgrade and compatible recovery package. After the migration, the main site retained email codes and the original host offered email only. Both sites initially timed out in our browser test. With a longer timeout, the English and Chinese homepages and deployment guides passed. We checked the sign-in form at four widths, opened each provider’s page and cancelled. Both live callbacks handled simulated denials and rejected repeat requests. Next we will test signing in, linking and returning with approved accounts. Google remains in external testing.

## 2026-12-29

### Preview and publishing prototype

In a local prototype, we verified at 15 viewport widths that people can switch dashboard sections without reopening the menu.

Our earlier test reopened the menu between clicks on narrow screens, masking the problem. The sidebar now keeps its text labels in split view and uses icons with short labels at phone widths. In a separate desktop test, the preview stayed in place across 21 clicks and we saw no empty content area in the sampled frames.

We also simulated loading placeholders in six dashboard sections. At desktop and phone widths, the main panels kept their position and size as content appeared. Revisiting a loaded section showed its content immediately.

The dashboard prototype now includes app search, deployment filters, failure details, renaming, and simulated domain verification. After an update, we restored a saved copy as a new version and confirmed the original page in preview. Entries without saved files cannot be restored.

The local prototype now connects file selection, a one-hour preview, simulated email verification and a final publishing check. We tested ending the preview early, expiry, resending a code and switching between creating an app and updating one. The draft survived verification. The temporary preview stays in the browser and has no public URL.

We tested the journey from selecting a webpage to trying it as a visitor at seven viewport widths. Email verification and publishing were simulated. The next step is to repeat the test with real sign-in and publishing on a test system.

### Upgrading DeployPop with its own CLI

We ran the CLI from source to upgrade DeployPop and verified public access and email sign-in.

We tested backup restoration and database migration before switching versions with an independently reviewed, signed manifest. App publishing permissions stayed the same. We tested rollback across a schema change in isolation. The live upgrade did not require a rollback.

The npm package was still at 0.4.0 that day. The administrator commands shipped in [CLI 0.5.0](https://github.com/deploypop/cli/releases/tag/v0.5.0) the following day.

## 2026-12-28

### Free signup by email

Verify your email to publish up to 10 static sites and one Node.js app with an optional database for free. All app URLs are public.

Upload a static site in the browser. For Vite source or Node.js, use the [CLI](https://github.com/deploypop/cli/releases/tag/v0.4.0) or [Skill](https://github.com/deploypop/skills/releases/tag/v0.4.0). Both are now at 0.4.0.

We checked the live signup screen at desktop and phone widths. In an isolated test, a website upload and a CLI upload shared one account. The second Node.js app was rejected. In separate tests, SQLite, MySQL and PostgreSQL each retained a test record after container recreation. Next we’ll check a fresh signup with a real inbox through to a live database app.

### Daily traffic and device breakdown

Traffic is live in My Apps. Select an app and choose a day in the seven-day chart to see views, estimated visitors and devices. Existing apps need no new upload. Counts start when tracking begins.

A controlled test opened the original and named addresses of one public app. We counted four views from an estimated two visitors, with three desktop views and one simulated phone view. Background requests did not add views. We checked the signed-in dashboard in an isolated environment. A physical phone test is still pending.

Daily estimates may merge people on a shared network or split one person across networks. The analytics store keeps no raw IP addresses, browser identifiers or page paths.

### Delete an app and free its slot

My Apps now lets you delete an app. Both URLs stop serving the app and the slot becomes available immediately. The named address stays reserved. Deletion cannot be undone. Back up any data first. Removing persistent data requires a separate confirmation.

On the live service we created and deleted an unpublished test app, repeated the request and confirmed cleanup. Isolated tests covered both addresses, competing sessions, quota reuse and temporary resources. We did not delete an existing user app or test a live database under load. Next we’ll monitor cleanup retries.

### Pause and resume an app

My Apps now lets you take an app offline and bring it back at the same URLs. Both the original and named links stop serving the app. The verified version, stored data, traffic history and free slot stay with it. Only deletion frees the slot.

Choose **Resume app** to restart the same version. If verification fails, public access stays closed and you can retry. In isolated tests we checked both links in a browser and confirmed that a Node.js app could read its SQLite data after restarting. Live checks covered sign-in requirements, unpublished apps and an existing public example. We did not pause any user apps. Next we’ll check recovery with MySQL and PostgreSQL under load.

### Fix website files before publishing

The website can now match broken links to local assets and add missing mobile viewport settings. A small model runs in your browser to match filenames. Review the proposed changes, undo them or download a corrected ZIP. You can also copy a repair task or save a diagnostic report for a coding agent. Check the filenames before sharing the report.

With the live page loaded and the network disconnected, we tested fixes, undo and downloads at three screen widths. In a separate test with a simulated publishing service, a broken page passed both desktop and mobile checks after an update at the same URL. The website cannot directly edit local source files or launch an agent. Next we want to test a complete handoff on more real projects.

### Local agents fix and retest projects

[DeployPop Skill 0.5.0](https://github.com/deploypop/skills/releases/tag/v0.5.0) is live. Ask your coding agent to fix publishing problems in your project and retest locally. Check-only requests leave files unchanged. You still approve each public upload in the browser.

In isolated tests, an agent corrected asset references and a fixed-width layout, then checked a button at three widths. For a Vite gallery, the agent fixed a broken import and rebuilt the site. The output passed mobile and desktop checks. A Node.js example passed file checks but failed to start. The agent fixed the start command, port and production listener. We checked the local HTTP responses and captured the production listen arguments without deploying the example. The next check is reachability through a real container gateway.

### Connect a custom domain

In My Apps, you can now connect one domain to a published app. Keep the TXT record for ownership checks. Point the domain to the displayed A record or use a CNAME for a subdomain. The original link still works.

Isolated tests covered conflicting claims, expired verification, pause, resume and removal. With a private test CA, the gateway served the right app and returned 404 after disconnection even with a cached certificate. We checked the live site, existing links and rejection of anonymous requests. Next we’ll test public certificate issuance on a domain we control.

### HTML sign-in emails

DeployPop now sends bilingual HTML sign-in emails. The eight digits stay together for copying, with the five-minute expiry just below.

A test message in Gmail on the web preserved a leading zero. We then requested a real code from My Apps, signed in and closed the test session. Browser previews passed at three widths. Mobile mail apps and other providers are next.

### Redesigned website with install steps

The new website is live. It spells out how to install the Skill and the CLI, and adds a 26-second animated walkthrough of a first publish.

The walkthrough is redrawn in code from the real pages. It is not a screen recording, and its files, email, URL and code are made up. It follows a dropped file through one image path fix, email verification, a copied link and a friend opening it on a phone. A new section covers what you can do after publishing: update at the same URL, view traffic, pause or delete, and connect your own domain. If you have no file yet, a built-in pace calculator sample lets you try the flow. Sign in and free signup are in the header.

After the switch we checked both language versions, fonts and images from outside. Unauthenticated management requests were still rejected and existing public examples still opened. Phone widths were checked locally with the same page only. We did not run a real signup and publish on the new version or test on a physical phone. Next we’ll ask someone new to deployment to follow the install steps and note where they get stuck.

### Signed updates for the DeployPop Skill

[Skill 0.6.0](https://github.com/deploypop/skills/releases/tag/v0.6.0) checks for compatible updates on use, at most once every 24 hours. If you have 0.5.0 or earlier, [run the install command](https://github.com/deploypop/skills#install) once more and start a new conversation.

We used a simulated earlier loader to fetch the public signed bundle, switch versions and run local checks offline. Both local Codex and Claude Code entry points passed. An incompatible release prompts a manual install. Failed preparation leaves the working version available. Next we’ll check the first upgrade between two public releases with this loader.

## 2026-12-26

### Waiting for HTTPS during a first publish

The website now gives HTTPS more time to connect. In an isolated replay, delaying the TLS handshake by 10.49 seconds produced a 502 on the old build. The new build verified the release on its first request.

The original incidents lacked error codes, so their cause remains unconfirmed. The website now records timing and failure categories without recording the address. If the upload receipt is lost, the creator can check the existing release. In browser tests, both initial publishing and updates recovered from interrupted progress checks with a single upload per release.

### Homepage checks in the standalone skill

[Skill 0.3.0](https://github.com/deploypop/skills/releases/tag/v0.3.0) now uses CLI 0.3.0. A clean install flagged a missing image and a request to a local API. Offline reuse passed, and an intentionally incorrect integrity value stopped installation.

After publishing, the CLI uses Chrome on the creator’s computer to check the homepage at desktop and mobile widths. An incomplete check calls for a review of the same release. Interactive features still need separate testing.

### First publish on a chosen subdomain

A new site passed its homepage checks in 24.2 seconds. Updating it through My Apps took 16.0 seconds. The original QR card opened the new version.

Both timings start at the queue receipt and end when desktop and mobile checks pass. Each release uploaded once. All seven progress requests returned HTTP 200. The first public HTTPS check took 8.83 seconds, below the previous connection limit.

Signed-out visitors opened the updated page at both its chosen and original addresses. All four files matched the second release. Refreshing an existing tab showed the new travel expense field. Two software decoders confirmed that the QR cards still point to the same address. A physical phone scan remains untested.

### App traffic in My Apps

A local test counted four page views across two addresses and estimated two visitors. Production tracking is still off.

A desktop browser opened the original address, refreshed, then opened the chosen address. A simulated mobile browser opened it once. Image loads and background requests added no views. Separate tests covered automatic checks and confirmed that totals survived an update.

My Apps shows today's views, daily visitor estimates, total views, a seven-day chart and a device breakdown. The day starts at midnight in Hong Kong. Shared networks can merge visitors, and network changes can count someone twice. The next step is to verify the counts on a public site.

## 2026-12-25

### Browser approval for AI publishing

The local beta skill published a new static site. Signed-out visitors could switch palettes and copy a color value.

We first simulated browser approval for static, Vite and Node.js projects. The live test used a color picker with no project-specific publishing script. The skill listed two files before upload. After browser approval, the client verified the public release. Independent browser sessions passed interaction checks at three viewport widths. First-time email sign-in, a physical phone and the other two project types still need separate tests.

### Install the publishing skill with one command

After one installation command, the Codex and Claude Code skill entry points both fetched CLI 0.2.0 and checked a project with Skill 0.2.1.

Copying the old skill lost its CLI. We installed from the [public repository](https://github.com/deploypop/skills) in a clean home directory. The first check downloaded the matching CLI. Both entry points worked offline afterwards and left the project untouched. Publishing still requires an invited email and browser approval.

[Skills.sh](https://www.skills.sh/deploypop/skills/deploypop) now lists the skill. The initial Snyk review flagged the external dependency and the ability to update a hosted app. We added publisher details and a dependency lockfile to the standalone skill. npm rejected a test copy with a mismatched integrity value. Next we plan to check first-time publishing on other desktop systems.

### Drag and drop a website

The [website](https://hello.apps.deploypop.com/) now accepts folders, single HTML files and ZIP archives for local preview. Publishing is invite-only.

We dropped a new four-file focus timer onto the live page. Its artwork and styles loaded from the folder without uploading the site. The downloadable example, video playback and both languages also passed browser checks. We verified the same-origin service and confirmed that the original API still rejects direct browser calls.

After the creator signed in and approved public access, a signed-out browser opened the new site. All four files matched the originals byte for byte. We checked three viewport widths and tested pause, resume and reset. With touch emulation, the one-minute timer counted down to zero and restarted. A physical phone test is still pending.

### Checking the page after publishing

A newly published coffee calculator passed the desktop and mobile homepage checks. One progress request returned HTTP 502. The next check confirmed the same release, and a signed-out visitor tested the ratios and bean weight at three widths. All four files matched the originals.

The website and [CLI 0.3.0](https://github.com/deploypop/cli/releases/tag/v0.3.0) now check file references before upload and open the published homepage in Chrome at desktop and mobile widths.

A sample with a missing image and a local address triggered both warnings before upload. A controlled page caused a script error at both widths and horizontal overflow only on mobile. The website runs each check in a new browser container with no network access. The CLI uses the creator’s installed Chrome.

The website now retries a temporarily interrupted progress check up to three times. In Chrome simulations, a single interruption recovered automatically, repeated interruptions paused for manual resumption, and a version mismatch stopped verification. Each test submitted files once.

External requests are skipped. A homepage check does not cover buttons or business workflows. We plan to make the next steps clearer on the sharing screen.

### Sharing a verified page

The new sharing screen is live. After publishing a new running pace calculator, we tested its QR codes, download and copied message. Three signed-out Chrome sessions reached the same release and changed the distance and time. All four files matched the originals.

One progress request returned HTTP 502. The website recovered automatically 1.62 seconds later without a second upload. The desktop and mobile homepage checks passed. The transient error still needs investigation.

Two independent software scanners decoded the onscreen QR code and the saved image. We also invoked system sharing. Physical camera scanning and delivery through a messaging app remain unverified.

### Choosing a subdomain and finding an app

My Apps and subdomain selection are live on the website. The full public walkthrough is still pending. Creators can accept a suggestion, edit it or keep a random address. An existing site can add one permanent name and keep its original link.

Two accounts competed for the same name in a temporary database. Only one succeeded. After rollout, an existing public example still served the same content. We paused at local preview before uploading a new example. Issuing a certificate for a new name, checking the shared link and updating the site through My Apps remain untested in production.

## 2026-12-24

### Isolated builds and image delivery

In a three-machine test, the CLI reached image delivery for a static site, a Vite project and a Node.js service. A separate test harness pulled each image by digest and checked the running version. At this stage the CLI stopped after image delivery.

The first React build fetched 19 package archives. A one-line edit reused all 19, but total build and push time barely changed. Adding a dependency fetched one more archive. A deliberately broken build produced no deployment job, and the previous test container still returned the same page and script.

We preloaded the base image. The next test below covers publishing at the same address.

### Verified updates and rollback

A private three-machine test took a static site, a Vite app and a Node.js service from the CLI to verified HTTPS responses. We changed one line in the service and saw the new version at the same address. A broken build and a startup failure both left the previous version in place.

Selecting v1 created a new release from its original image in 9.5 seconds, with no rebuild. In a separate test, the candidate passed its first three checks, then returned HTTP 503 on the regular route. The publisher restored the last verified version. Requests can still fail briefly during that switch.

This test had no public endpoint.

### Runtime recovery and logs

In a private three-machine test the same address recovered after a process crash, a worker reboot and a gateway restart. Requests failed briefly in each case. No new release was needed.

Two process exits took about nine seconds each to recover. The worker came back with its cached image in about 23 seconds. The gateway restart took about one second. These are individual observations with one replica. We checked the release ID, image digest and page content after each outage.

The CLI now shows the last check, fault and recovery time. Stale checks show up as unknown. Logs include recent output and errors for the verified version. Common credentials are masked, but applications should keep secrets out of logs. Next we want to test repeated failures and recovery without an image cache.

### Database and file checks before deploy

We tested local detection on 20 open source project directories. The CLI now flags database and file storage needs. This first check ran before automatic storage was available. Run `deploypop deploy` as usual to review the evidence before the existing upload prompt, or use `deploypop preview` for a local check.

Twelve directories had explicit database settings or calls, four had multiple possibilities and four showed no database signals. We initially mistook databases probed by a monitoring app for its own storage. The CLI now lists those drivers separately and points to the SQLite file used by the app.

We ran no project scripts and uploaded no source. With a simulated account, five directories reached confirmation, eleven stopped on possible credentials or connection details and four lacked a supported entry point. Examples can also trigger a warning. Next we want to test database binding and file retention across updates.

### SQLite and attachment retention

In a single-host test, Tendril kept its SQLite records and attachments through an update at the same address and a forced container rebuild. Both interrupted requests briefly, for about 4.5 and 6.2 seconds respectively.

For a Node.js app with a single recognized SQLite file under `data/`, `deploypop deploy` now includes storage in the upload confirmation. The platform creates an empty database and mounts the same volume on each release. The app creates its tables. We checked the records, downloaded each attachment, compared the bytes and wrote more data after each change.

A candidate returning HTTP 503 failed verification. The previous version recovered. Rolling the code back to the first image still showed all four records and four attachments. A rollback cannot undo database writes. This test covered one local volume, with no import or automatic backup. Next we want to test restoring that data on another host.

### Automatic MySQL and PostgreSQL setup

On one private host, we deployed two open source Node.js APIs. Both kept their records through an update at the same address and separate rebuilds of the app and database containers. Requests failed briefly during rebuilds.

The existing deploy command now offers an empty database when it recognizes the engine and connection variables in code. Each service gets a separate database instance, volume, internal network and application login. The app creates its own tables. We checked the results through the APIs and directly in the databases. A second copy of each app started empty. When we stopped a database instance, the next deployment failed without replacing the binding.

One project expected a separate table name setting and created a table named undefined when it was missing. Connection settings alone cannot cover every application option. Next we want to surface these gaps and test recovery from backups. Importing existing data and storing application uploads are outside this path.

### Moving existing data on first deploy

In a private single-host test, three open-source Node apps imported SQLite, MySQL and PostgreSQL data. All nine linked attachments matched their original bytes after an update, container recreation and a code rollback. New writes on the destination survived too.

The first PostgreSQL comparison stopped deployment because equivalent timestamps used different offsets. We now export in UTC. We kept the failed target isolated and verified a fresh import. The fixtures used synthetic data. One blog needed a root route and another needed a production configuration.

The CLI asks before exporting or uploading. This path requires paused writes and a fresh target. Remote sources, merging and large imports still need work.

### Sharing a verified HTTPS link

In an invite-only pilot we deployed Microsoft's open-source Virtual Terrarium with one CLI command and updated it at the same public URL. The CLI checked the served release and image digest over HTTPS before showing the link. A deliberately broken build left the previous version available.

An upload timed out and the first browser check stalled on images. We optimized this example's assets and verified all 14 plants and drag interactions in desktop and mobile Chrome layouts. Two hosts independently matched all 18 deployed files. The pilot still uses an operator-assisted login and a source checkout. Next we need email delivery, CLI distribution and better handling of slow connections.

### Email sign-in during deployment

An invited creator ran the deploy command, received a sign-in code in a real Gmail inbox and continued to a public HTTPS link. The next release reused the session and the URL. Both deployments together used one email. An uninvited address triggered no delivery.

Operators grant access by email address. The platform reserves a send before contacting the provider and stops at a cumulative limit. In isolated tests, revocation blocked existing sessions and outstanding codes, even after access was granted again. This was one inbox. Other mail providers and CLI distribution are next.

### Deploying with npx

We published [deploypop 0.1.0](https://www.npmjs.com/package/deploypop/v/0.1.0) and ran `npx deploypop deploy` from a static project on macOS with an empty npm cache, a new Keychain and no local CLI. The hosted pilot still requires an invitation. The first deployment asked for an email code and upload confirmation. The second reused the session and the same HTTPS link.

We checked all 18 files after each release without signing in. All 14 plants loaded and dragging worked in desktop and mobile-sized Chrome windows. We also tested `npm install -g deploypop` in a separate environment.

The registry briefly showed a placeholder. A cached 404 outlasted the version change, so we waited for the default download URL to work and compared the archive with the tested package. Next we want to check installation on Windows and Linux.

### Garden images on a CDN

We ran six rounds with the same garden image on two home networks in Shenzhen. Compared with automatic CDN routing, using one Hong Kong address cut median fetch time from 1.86 to 1.38 seconds on China Unicom, but raised it from 1.28 to 1.92 seconds on China Mobile. All 24 CDN requests were cache hits. We will keep automatic routing for further tests.

We preloaded one public garden image in 27 seconds. All four home network probes saw a cache hit on their first request. The two Hong Kong probes took 36 and 23 ms, down from direct medians of 140 and 156 ms. One Shenzhen connection still took 4.62 seconds and then 3.23 seconds. These measurements cover one image.

We checked the edge addresses from a separate HTML test. The Shenzhen probe reached Japan four times and Hong Kong once. For the same Hong Kong address, TCP and TLS setup took 959 ms from Shenzhen and 14 ms from Hong Kong. These probes differ from the home networks above, so the slow image request remains unexplained.

A separate browser test covered 14 images in ten sets of visits from one location. Median page load was 113.5 ms with direct delivery, 135 ms on a cache miss and 101 ms on a hit. The HTML, CSS and JavaScript stayed on the original server.

A warm cache won seven of ten comparisons. One visit still took 419 ms with all 14 images cached, bringing the warm average to 133 ms versus 120 ms direct. Image bytes matched and dragging worked throughout. We kept direct delivery as the default. Full page loads on phones in both cities still need testing.

### Versioned static assets

In the garden pilot, replacing one image under the same filename left 15 other asset URLs unchanged. Rolling back restored the original image.

We checked all 16 assets on each of three live releases. After the old container stopped, its image URL still returned the original bytes. After rollback, the page and all 16 assets matched the first release in the test. All 14 plants loaded in the browser and dragging still worked.

Only the garden has this feature enabled. Next we’ll test CDN prewarming for new and changed assets after a release passes verification.

### Prewarming changed assets

In a garden pilot, a separate worker automatically submitted 16 URLs on the first release, one after an image change, none for an identical redeploy and one on rollback. The worker ran locally with temporary access. The public link still goes directly to the origin.

The first batch finished in 31 seconds. Three of four household probes reported a cache hit on their first request. For one small image, both Hong Kong probes saw lower median times than direct access. Results varied by network in Shenzhen. These were individual requests, not page loads.

Next we’ll test full page loads and connection reuse before routing visitor traffic through the CDN.

### Full page load times

On one Hong Kong network exit, the garden loaded more slowly with a separate CDN hostname. Using a single CDN hostname gave no consistent advantage over direct access in Chrome.

In 12 controlled rounds, median first loads took 443 ms direct, 537 ms with a separate asset hostname and 416 ms with one CDN hostname. The separate hostname needed another HTTPS connection. The HTML stayed uncached.

In a second test, Chrome opened the two public pages directly. Each route won five of ten first loads. We kept the original link and will check more networks before changing routing.

### Public and private apps

The first release supports public apps only. Publishing still requires an invitation. We checked that visitors could open the existing demo link without signing in.

We set aside the local prototype that kept apps private through updates and rollbacks. Changing access cannot recall files already cached or downloaded. Visitor verification, invitations and revocation are on hold.

### App limits across devices

In local tests, two sessions on the same invited account competed for the last slot. Only one succeeded. Static sites and Vite builds share one allowance. Node.js apps share another, with or without a database.

An update within the same category used no extra slot. Switching categories and restoring an older version both checked the target allowance.

The hosted service now allows ten static or Vite apps and one Node.js app per invited account. With an empty npm cache, we ran `npx deploypop deploy` with CLI 0.1.1 and verified the usage shown for an invited account. We stopped before uploading. We tested over-limit requests in isolation. An existing public link still served the same page, and all 16 versioned assets matched their digests. App counts do not cap bandwidth or spending.

### Mobile headings in two languages

At a simulated width of 320 pixels in Chrome, our first English headline took four lines and the Chinese one took two. We shortened the English copy and kept the font size unchanged.

Both drafts then fit on two lines at all five widths we checked, from 320 to 1440 pixels. This was a local layout test. We still need to check the final typeface on real phones.

### Same link demo

We tested three bilingual homepage prototypes locally. Visitors can open a sample page, change an event time or drag a divider to compare two versions. The sample URLs are fictional.

In the earlier 18-second demo, we tested pause, replay and chapter navigation offline in Chrome.

The first draft switched between two views of a garden. The 18-second demo shows the terminal and a sample website together. The cover changes from sunset to night while the public URL stays the same. The three chapters cover publishing, sharing and updating.

For that demo we checked 11 viewport widths between 320 and 1440 pixels. The demo never uploads files. The invitation form is a local preview and sends no requests. The homepage is still offline. Next we’ll test on real phones.

### First run from the README

We tested the [quickstart](https://github.com/deploypop/cli#quickstart) with an empty npm cache. The CLI installed version 0.1.1 and listed a single HTML file without signing in, building or uploading the project.

The local Go API passed both health checks. Its default setup stops at the build queue. We updated [diagram 003](../architecture/003-release.en.md) to show how the hosted service verifies the original URL. This documentation check did not publish a new app.

The [English](https://github.com/deploypop/cli#whats-new) and [Chinese](https://github.com/deploypop/cli/blob/main/docs/README.zh-CN.md#功能更新) READMEs now explain how to check site limits and when to retry a publish. We checked the light header at desktop width and the dark header at mobile width on GitHub while signed out.

Next we want to see how first-time users tell a successful preview from a live deployment.

### Rebuilding CLI 0.1.1 from the Git tag

We downloaded the source from the [v0.1.1 tag](https://github.com/deploypop/cli/tree/v0.1.1) and ran `npm pack`. The archive matched the SHA-512 integrity value for [deploypop@0.1.1](https://www.npmjs.com/package/deploypop/v/0.1.1) on npm.

The [server source](https://github.com/deploypop/server/commit/8ab00de3def0658f4fc73b1f8427c8e186468b8f) now includes app limits, static asset versioning and the optional CDN prewarmer. The CDN pilot remains off. We plan to repeat the package check for the next CLI release.

### Sharing a first web page

In a preconfigured Codex project, one request and one approval republished our picnic page. Codex returned a dedicated, readable URL.

We used a signed-in beta account and a project-specific publishing script. A signed-out visitor opened the link from a local test inbox and viewed the meeting point. The page and image matched our local files. We had also checked the directions in both languages on the first release.

The local homepage now pairs an illustrated walkthrough with a 26-second edit of the Codex conversation and visitor session. The recording uses close-ups, bilingual captions and shortened waits. It covers neither initial setup nor self-service URL naming. Next we want to watch a first-time creator publish their own page and share it across devices.

### Publishing our homepage with DeployPop

We used the DeployPop CLI to publish our [Chinese and English homepage](https://hello.apps.deploypop.com/) as a separate static app. The page loads recordings on demand. The original picnic invitation still works independently.

We verified both players, chapter navigation, and the downloaded sample against the original files. Our static host returned the whole video for a range request. The homepage now downloads each recording once when requested and seeks locally. This is a player workaround. Native byte-range support and self-service subdomains remain open.

## 2026-12-23

### Can several apps share a runtime host?

We ran 20 small Node.js test services on one host. Each had a gVisor sandbox and its own network. In a separate experiment, a temporary gateway received 21 concurrent requests for a sleeping app. One instance started, all requests succeeded, and the single POST reached the app once. The gateway is still a prototype.

We also ran an offline npm build without third-party dependencies. The next question is how to connect that isolated build to a real release. Our [release sketch](../architecture/003-release.en.md) shows a proposed handoff. A trusted process packages the build output, then Dokploy deploys the image.

**End-to-end test** — Publish v1 over HTTPS, update the same URL to v2, then break the v3 build and check that visitors still get v2.

### Does a creator need a Git repository to deploy?

We drew [a closer look at the build and image handoff](../architecture/README.md#003-1-build-sandbox-and-image-delivery). The proposed CLI uploads a snapshot from the project folder. Each app gets its own image repository inside one shared registry.

### Can object storage hold our images?

We tested Zot with local disk and then with object storage. We manually pushed two versions of a small static site from the build host. Before each pull, we removed the test image from the runtime host. We then pulled by digest, started the site in gVisor and requested the page. We saw v1, then v2, then v1 again.

A one-line page change took the bucket from 873,622 to 875,816 bytes. The releases shared a base layer, so keeping the second version added just 2,194 bytes in this example. A dependency change could add much more.

We also restarted Zot with an empty local data directory, retrieved both versions from object storage and verified the checksum of a 32 MiB test file. We’ve switched the MVP registry to private object storage so we can avoid moving the images later.

### Is the first response from the new version enough?

We used a temporary Dokploy instance to deploy v1 and v2 at the same internal HTTPS address. All 61 requests during the update returned 200. After we first saw v2, some requests still reached v1. We need to wait for the rollout to settle and check the version repeatedly.

We then made v3 fail at startup. Swarm rolled back automatically, and all 81 samples returned v2. Dokploy still had v3 saved as the image source. We corrected it to v2 without triggering another deployment, then deliberately restored v1 by digest. We still need to integrate those checks into the release service.

### What happens when someone visits a sleeping app?

We tested a small app on a temporary domain with a publicly trusted HTTPS certificate. While the app had zero running instances, the gateway stayed available. We ran two bursts of 21 concurrent requests. Each burst started one instance, all requests succeeded, and the app recorded the single POST once per burst.

In the laptop test, the median response time was about 2.45 seconds. We also set the idle timer to eight seconds. An eleven-second request finished before the app went back to sleep. The image was already on the worker. Next we want to measure a wake-up that requires an image pull. We’ve removed the temporary public endpoint.

### Do two apps stay isolated after an update?

We tested two sample apps with separate data. Each could reach its own service, and neither could reach the other over the private network. When we placed a test client on the other network, the database still rejected the wrong identity.

We compared the settings actually in effect after launch, an update, a rollback and a wake-up. Checking only the first deployment would miss changes. Next we’ll make these checks part of every release and test access with two separate user accounts before opening registration.

### What does “previous version” mean after an app wakes up?

We compared three ways to manage releases today. Suppose an app moves from v1 to v2, goes to sleep and wakes up. Undoing the last service change could put the app back to sleep with v2 still selected.

We want creators to pick a release from their history. Next we’ll test an update, sleep, wake-up and rollback in sequence, then check which version actually serves the original URL.

### Can we restore a specific release after an app wakes up?

We ran the test above with a sample Node.js app. When v3 failed to start, the original URL kept serving v2. After the app went to sleep, 12 concurrent requests triggered one wake-up and all received v2. The previous service configuration still pointed to v2 with zero replicas. We selected the v1 image from release history and verified that the same HTTPS URL served v1 again.

In a separate test, we stopped the only running instance. The system replaced it on the same host, and 2 of 70 requests returned HTTP 502. Next we’ll work on handling requests during recovery and retrying interrupted releases safely. These tests used a private endpoint.

### If an update fails, does the original link still work?

We sketched the first server design and worked out what the CLI should report. For example, v3 might fail to start while the original URL keeps serving v2. We plan to report the failed update and show both the last verified release and the version currently running. We still need to test whether retrying an interrupted upload can trigger a duplicate release.

### Can I update the same site from a new computer?

We sketched the sign-in flow. After verifying their email on a new computer, creators would pick an existing app from their list and keep publishing to the same URL. Sharing a project folder with a friend wouldn’t grant access to manage the live app. We plan to test both cases with two separate accounts.

### What happens if the connection drops during upload?

We tested two disconnects in the prototype. Each produced one build job, claimed once.

We cut the connection about 60% into an upload. The client checked the release ID and sent the same archive again from the beginning. In a second test, the server queued the build and closed the connection before sending its response. The client checked the release ID, found the queued job and skipped the upload.

### A one-line edit with cached dependencies

In our Linux prototype, we changed one line in each of five sample projects. None of the rebuilds contacted the public npm registry.

We started with a local Vite project without a lockfile. Installation failed with an empty offline cache. After we verified 14 packages and copied them into fresh task caches, all three builds passed.

On Linux, the first React + Vite build downloaded 18 packages and took 17.67 seconds from project detection to image packaging. The one-line update took 8.10 seconds. Adding clsx fetched just one new archive of 3,936 bytes, plus its metadata. Two small projects saved traffic but took slightly longer to rebuild. Each version was measured once.

We simulated uploads and tested six examples, including a plain HTML site. All 17 versions passed private HTTP checks after the runtime pulled each image by digest. Two test apps could reuse a public package without seeing each other’s private markers. We removed the test resources. Next we need to handle install scripts that fetch extra files and connect the real upload path.

### From a project folder to private HTTPS

We uploaded a small React + Vite project from a Mac and checked each release at the same private HTTPS address. The first attempt lost its connection while checking the image registry. After reconnecting and adding retry logic, we ran the same upload again with an empty dependency cache. It took 25.34 seconds from packaging to verifying the page and its script. A one-line update took 21.24 seconds. We timed each case once.

A build error left the last working version online. A separate startup failure triggered an automatic rollback. After deleting the uploaded archives and build directories, we restored an earlier image by digest without rebuilding. We removed the test resources. Next we need to distinguish registry failures from build errors in the client.

### A working page with a broken form

We tried nine public examples in our deployment prototype. All nine homepages returned HTTP 200. With the browser limited to each site’s own resources, eight passed the action we checked. The ninth showed a form but could not save a record until the browser could load an external script.

Four examples came from the same to-do app repository. We could add and complete tasks, yet each app was missing its help panel. Including one shared file from the repository root restored all four panels without rebuilding. We removed the test resources.

Next we want the upload preview to name missing files and ask before including anything outside the chosen folder.

### Files after a Kanboard upgrade

In a private prototype, one command deployed an unmodified Kanboard project with a new PostgreSQL database and file storage in 40.82 seconds. This run used a prepared platform and rules specific to Kanboard. The timer stopped when the HTTPS health check reached the database.

In a separate run, we upgraded from 1.2.59 to 1.2.60, then recreated both containers on the same host with their original volumes. After each step, the owner signed in again, opened the task and downloaded an identical CSV. A second user received 403 for both the task and the file. Signed-out visitors were redirected to sign in.

The upgrade produced two 502 responses and one timeout. Both versions used the same database schema. We cleaned up the test resources. Next we want to test a schema change and restore the database and attachments together.

### The first Go server checks

We published the [Go server](https://github.com/deploypop/server) and tested the first 12 platform tables on PostgreSQL 16. The checks passed locally and on [Linux CI](https://github.com/deploypop/server/actions/runs/51321004503).

With the database stopped, the API still answered its liveness check, while readiness returned 503. A failed second release left the first verified version in place. A different workspace could not read the app.

These tests cover the server and database model. Sign-in and deployments are still to come. Next we will connect email verification and device sessions.

### One workspace across two devices

We made the [CLI repository](https://github.com/deploypop/cli) public and connected email sign-in to the Go server. We tested the flow with a local inbox and a TLS test mail server. We have yet to verify delivery to external inboxes.

Two concurrent sign-ins for the same email created one personal workspace and two independent sessions. Reusing a code failed. Signing out of one session left the other active. In a terminal on macOS, we also verified that the CLI stored the token in Keychain and removed it on logout.

The next checks are external mail delivery and linking a local project to the right workspace.

### Source uploads from a project folder

Local tests took static, Vite and Node.js projects from a folder to the build queue. The CLI now shows the files and destination before upload. Builds and live deployment are still pending.

We changed one line in the static site and submitted it again. The same app received a second version. We inspected all four ZIPs and found none of the test environment files, logs or local databases. The filters can still miss credentials embedded in code. In a separate retry test, sending the same archive twice created one build job.

Next we will connect an isolated builder and check that a failed build leaves the verified version in place.

## 2026-12-22

### What will leave my laptop?

We added a local preview for plain HTML, Vite and Node.js projects. It lists candidate files and their total size without running scripts or uploading anything. The filters use filenames, so a secret pasted inside a source file can still slip through.

We also decided that updating an app should reuse its existing deployment target. Each release gets its own record, so we can distinguish a failed update from a working live version.
