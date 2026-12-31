# DeployPop 架构图

[English](README.md) · [CLI 上手指南](https://github.com/deploypop/cli/blob/main/docs/README.zh-CN.md) · [Go 服务端](https://github.com/deploypop/server/blob/main/README.zh-CN.md) · [开发日志](../build-log/README.zh-CN.md)

## 001 · 系统总图

从左上角看创作者如何通过官网、CLI 或 Skill 发布，从左下角看访客如何打开链接。访客请求经网关到达应用，不经过构建机。

[SVG](001-overview.zh-CN.svg) · [PNG](001-overview.zh-CN.png) · [资源模型](https://github.com/deploypop/server/blob/main/docs/architecture.md)

![管理机、构建机和运行机分别在发布和访问时做什么。](001-overview.zh-CN.png)

- [应用配置与公网接口](../build-log/README.zh-CN.md#应用配置导入和公网接口)已对 Node.js 和 Go 应用开放。登录和数据权限由应用校验。
- **官网独立发布**　[首次切换通过](../build-log/README.zh-CN.md#打开我的应用时不再闪现登录页)，其余七个角色和迁移历史保持不变。生产回退尚未实测。
- [第三方登录](../build-log/README.zh-CN.md#google-和-github-登录入口上线)已在主站显示 Google（外部测试）和 GitHub 入口。[Google 免重复收码](../build-log/README.zh-CN.md#google-登录直接进入原工作区)已上线，原工作区恢复已在隔离环境验证，真实账号登录待验证，微信暂缓。
- **已上线**　首次验证邮箱即可免费注册，每个账号可发布 10 个静态网页和 1 个后端应用（Node.js 或 Go），只有 Node.js 可绑定托管数据库。应用公开访问，访客无需登录。[我的应用](../build-log/README.zh-CN.md#按天查看访问量和设备分布)可按天查看近七天的浏览、访客估算和设备分布。
- **独立域名**　每个已发布应用可[绑定一个域名](../build-log/README.zh-CN.md#绑定独立域名)。HTTPS 已通过隔离验证，第三方域名公网证书待实测。
- **平台升级**　[管理员签名升级](../build-log/README.zh-CN.md#用自己的-cli-升级平台)已通过线上验收。跨数据库迁移的回退仅在隔离环境验证。
- **Go 部署**　托管应用从官方代理获取公开模块，平台自构建沿用预置依赖。代理可见模块名和版本。参见 [Gin 原址更新实测](../build-log/README.zh-CN.md#用-npm-cli-发布-go-应用)。
- **技能更新**　[Skill 0.6.0](../build-log/README.zh-CN.md#deploypop-skill-自动更新)使用时检查签名更新，更早版本需手动升级一次。
- **本地 Agent**　[Skill 0.5.0](../build-log/README.zh-CN.md#本地-agent-自动修复与复检)支持按授权修改项目源码并复检，公开上传前仍需用户确认。
- **本机修复**　[发布前修复网页文件](../build-log/README.zh-CN.md#发布前修复网页文件)，也可复制诊断给本地 AI。
- **手动下线**　[暂时下线与恢复应用](../build-log/README.zh-CN.md#暂时下线与恢复应用)保留原网址、数据和名额。恢复检查通过后重新开放访问。
- **应用删除**　[删除应用](../build-log/README.zh-CN.md#删除应用并释放名额)立即停用所有网址并释放名额，自选子域名继续保留。
- **仅原型验证**　[休眠与唤醒](../build-log/README.zh-CN.md#访问一个已休眠的应用会怎样)和[私有访问](../build-log/README.zh-CN.md#公开与私有应用)尚未接入托管首版。

## 003 · 应用构建与发布

[跟着一次改动，从项目目录走到原网址](003-release.zh-CN.md) · [SVG](003-release.zh-CN.svg) · [PNG](003-release.zh-CN.png)

![发布器先检查候选版本和原网址，CLI 再从公网核对本次版本。](003-release.zh-CN.png)

## 003-1 构建沙箱与镜像交付

[历史草图 SVG](003-1-delivery.zh-CN.svg) · [PNG](003-1-delivery.zh-CN.png) · [早期方案](https://github.com/deploypop/.github/blob/fec70e7bcc068ffdc6c660fa75eed92c8aa190e9/architecture/003-release.zh-CN.md)

早期方案曾考虑由 Dokploy 更新应用。当前由[发布器](https://github.com/deploypop/server/blob/main/docs/publisher.md)直接通过 Swarm 调度候选版本。实际流程见上方 003。
