# 003 · 应用构建与发布

[English](003-release.en.md) · [系统总图](README.zh-CN.md) · [SVG](003-release.zh-CN.svg) · [PNG](003-release.zh-CN.png)

假设你把按钮上的「提交」改成「发送询价」，在原目录再次执行 `npx deploypop deploy`。旧页面同样能返回 HTTP 200，怎么知道原网址已经切到了新版？

![从本地预览到公网验证的七个步骤。](003-release.zh-CN.png)

## 跟着一次改动走完七步

1. **预览。** [CLI](https://github.com/deploypop/cli/blob/main/docs/README.zh-CN.md) 列出项目类型、文件和数据计划。创作者核对发布目标，确认后才会上传。
2. **登记。** API 检查工作区成员权限和限额，复用原应用绑定，记录一次新发布。
3. **构建。** [构建代理](https://github.com/deploypop/server/blob/main/docs/build.md)在沙箱内执行项目脚本。构建失败时流程在这里停止。
4. **封装。** 平台检查产物，把镜像推送到私有仓库。API 记录镜像摘要。此时的 `built` 表示镜像已经就绪。
5. **准备候选版本。** [发布器](https://github.com/deploypop/server/blob/main/docs/publisher.md)为同一个应用创建独立的候选服务。
6. **启动。** Swarm 调度服务，运行机按摘要拉取镜像。发布器通过网关先检查候选版本，再试切到原网址。
7. **验收。** 发布器在原网址核对发布号和镜像摘要，通过后记录为 `verified`。CLI 从公网 HTTPS 再次核对这两项，才会提示「可分享」。

## 下一次构建出错怎么办？

构建失败时，原网址继续提供上次验收通过的版本。若已进入路由切换阶段，请求可能短暂失败。公网核对失败时，用 `npx deploypop status` 查看实际运行版本，仅凭一次检查失败无法判断是否已经回退。

[公网实测](https://github.com/deploypop/.github/blob/main/build-log/README.zh-CN.md#核验后分享公网链接)使用静态网站，[私有环境实测](https://github.com/deploypop/.github/blob/main/build-log/README.zh-CN.md#原址更新与指定版本回滚)还覆盖了 Vite 和 Node.js。版本核对通过后，仍应另行检查表单提交和数据读写。
