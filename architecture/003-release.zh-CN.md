# 003 · 应用构建与发布

[English](./003-release.en.md) · [中文矢量图](./003-release.zh-CN.svg) · [PNG](./003-release.zh-CN.png) · [003-1 · 构建沙箱与镜像交付](./README.zh-CN.md#003-1-构建沙箱与镜像交付)

假设你有一个 Node.js 询价工具，想把页面上的「提交」改成「发送询价」。这张图从你在项目目录执行 `deploypop` 开始，一直画到同事在原来的网址看到新按钮。

**这是设计草图。** CLI 已支持本地预览。我们单独测试了隔离构建、跨机调度和版本更新，尚未从 CLI 完成一次公网 HTTPS 发布。

![四列时序图，从左到右是本地电脑、管理机、构建机和运行机。按编号从上往下读。](./003-release.zh-CN.svg)

## 怎样读这张图

从上往下读。实线只表示管理机曾通过 Swarm 把测试服务调度到运行机。虚线表示正式产品还需要接入的环节。构建代理和私有镜像仓库属于拟议方案，003-1 建议先在管理机试用仓库。图中的 HTTPS 响应经应用入口返回，运行机无需为每个应用开放公网端口。

| 步骤 | 接下来会发生什么 | 由谁负责 |
| --- | --- | --- |
| 01 本地预览 | CLI 识别项目类型，展示将上传的文件、启动方式、缺失的变量名和目标应用。登录后确认才上传。当前预览按文件名过滤，仍需检查源码内嵌的敏感值 | DeployPop CLI |
| 02 登记发布 | 管理机在接收源码前检查身份、工作区成员权限和配额。首次创建应用绑定，更新时复用。为这次请求登记 Release，按应用串行处理。重复请求返回同一发布号 | DeployPop 服务端负责授权和记录。Dokploy 提供 Project、Environment、Application |
| 03 隔离构建 | 构建机领取一次性任务。示例项目有 npm 锁文件，在临时 gVisor 沙箱内运行 `npm ci` 和项目的构建脚本。限制资源、出网和时长。清理工作目录 | DeployPop 构建代理控制沙箱。当前只验证过无第三方依赖的离线示例 |
| 04 交付镜像 | 构建成功后，由平台程序检查输出并用受控基础镜像封装应用。仓库写入凭据留在沙箱之外。管理机记录发布号对应的镜像摘要，用它指定这次构建的精确内容 | 复用镜像仓库，DeployPop 负责受控封装与版本关联 |
| 05 提交部署 | 管理机将同一 Application 指向已构建的镜像，提交部署并关联本次 Deployment。遇到超时先核对任务，避免重复提交 | Dokploy 提供镜像来源、部署队列和历史。DeployPop 维护 Release 与 Deployment 的对应关系 |
| 06 运行新版 | Swarm 将任务限制在运行节点。节点拉取对应镜像，在应用专属网络启动 gVisor 沙箱。先确认实际节点、隔离策略、资源限制和健康状态 | Dokploy 配置服务，Swarm 调度，gVisor 隔离。DeployPop 负责强制策略并验证实际结果 |
| 07 返回链接 | 管理机经应用域名请求 HTTPS，核对目标服务、镜像摘要和平台掌握的版本证据。通过后才让 CLI 显示发布成功及原链接 | Dokploy 和 Traefik 可提供路由与证书配置。DeployPop 管理域名归属和外部验证 |

## 为什么在构建和上线之间传镜像

Dokploy v0.31.13 有两种值得区分的路径。

- **直接交 ZIP。** `application.dropDeployment` 接收压缩包并排队。配置了独立构建机时，Dokploy 在管理端解析 ZIP，优先把文件写入构建机，再在那里执行构建命令。没有指定构建机时会选择部署服务器，两者都未配置时可以落在本机。返回 `true` 表示受理。仅选择远程机器无法证明每个用户脚本都经过所需的沙箱。
- **先隔离构建，再交镜像。** 这是图中建议优先验证的路径。DeployPop 控制不受信任代码在哪里运行。Dokploy 使用 Docker 镜像来源更新已有服务。两条路径二选一，同一份用户源码只构建一次。

首轮集成要验证镜像摘要和私有拉取权限能否传到工作节点，更新后网络和资源限制是否仍满足策略。若当前版本无法强制所需限制，停止对外开放这条路径。运行机默认启用 gVisor 不能替代对每个实际任务的检查。

## 用三个版本验收

1. **v1** 从手机打开新网址，看到「提交」。
2. **v2** 原网址显示「发送询价」。若仍返回旧页面，即使 HTTP 状态是 200，也不能宣布新版成功。
3. **v3** 故意让构建失败。构建机报告失败，管理机不提交新部署。CLI 应能说明本次失败，同时原链接仍提供 v2。

如果镜像已经部署但入口验证失败，标记为未验证，检查实际流量与回退结果。只有再次验证旧版后，才能告诉用户服务已恢复。

## 实现依据

[下文为 Dokploy 官方资料与固定版本源码](https://github.com/Dokploy/dokploy/tree/v0.31.13)

- [Build Server](https://docs.dokploy.com/docs/core/remote-servers/build-server) · [ZIP API](https://github.com/Dokploy/dokploy/blob/v0.31.13/apps/dokploy/server/api/routers/application.ts#L1114-L1172) · [ZIP → SFTP](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/utils/builders/drop.ts#L15-L104) · [Build dispatch](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/services/application.ts#L179-L245)
- [Docker provider](https://github.com/Dokploy/dokploy/blob/v0.31.13/apps/dokploy/server/api/routers/application.ts#L714-L735) · [Image selection](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/utils/builders/index.ts#L344-L362) · [Deploy](https://github.com/Dokploy/dokploy/blob/v0.31.13/apps/dokploy/server/api/routers/application.ts#L938-L980) · [Deployment history](https://github.com/Dokploy/dokploy/blob/v0.31.13/apps/dokploy/server/api/routers/deployment.ts#L47-L54)
- [Swarm settings](https://docs.dokploy.com/docs/core/applications/advanced) · [Service specification](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/utils/builders/index.ts#L178-L285) · [Network selection](https://github.com/Dokploy/dokploy/blob/v0.31.13/packages/server/src/services/network.ts#L364-L388) · [Domains](https://docs.dokploy.com/docs/core/domains)
