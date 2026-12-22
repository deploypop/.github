# DeployPop

English · [简体中文](#简体中文)

**You build with AI. We make it live.**

Your web app works on your laptop. Then a friend asks, “Can you send me the link?”

We’re building a command-line tool to publish AI-built web apps straight from your project folder. The goal is to let you review what gets uploaded and keep one link through every update.

## The build said `done`. The browser said `502`.

In one local test, our page took a little longer to come online. Even when a link works, it can still show yesterday’s version.

So here’s our test. **Can your friend open the same link and see the change you just made?**

## Where we are

- **Local preview.** Our CLI lists files for review without uploading anything. It recognizes static sites, Vite apps, and Node.js projects with a start script.
- **Same link, new version.** In a separate local test with Dokploy, we updated a static page from `rev1` to `rev2` at the same URL.
- **Next up.** We’ll try to publish our own homepage with DeployPop, change the headline, and check the original link on a phone.

The CLI is still in development. There’s no public release yet.

[Follow the build on YouTube](https://www.youtube.com/@deploypop)

## 简体中文

**你用 AI 创作，我们帮你上线。**

你做的 Web 应用在自己的电脑上跑起来了。朋友问了一句：“能把链接发给我吗？”

我们正在开发一款命令行工具，让你能直接从现有项目文件夹发布用 AI 做的 Web 应用。我们的目标是让你在发布前看清哪些文件会被上传，更新后也不用给朋友发新链接。

### 构建显示 `done`，浏览器却返回 `502`

有一次做本地测试时，构建完成了，页面却过了一会儿才能打开。即使链接能打开，看到的也可能还是昨天的版本。

怎样才算发布成功？我们只问一句，**朋友打开原来的链接，能看到你刚刚做的改动吗？**

### 我们做到了哪一步

- **本地预览。** 目前，命令行工具能识别静态网站、Vite 应用和配置了启动脚本的 Node.js 项目。预览时只列出待核对的文件，不会上传。
- **链接不变，版本更新。** 在另一次本地测试中，我们用 Dokploy 把一个静态页面从 `rev1` 更新到了 `rev2`，访问地址保持不变。
- **下一步。** 我们打算用 DeployPop 发布自己的官网，改一次首页标题，再用手机打开原来的链接，看看标题变了没有。

命令行工具仍在开发中，暂未公开发布。

[在 YouTube 上看我们怎么做 DeployPop](https://www.youtube.com/@deploypop)
