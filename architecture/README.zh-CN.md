# DeployPop 架构图

[English](./README.md) · [开发日志](../build-log/README.zh-CN.md)

## 001 · 系统总图

[SVG](./001-overview.zh-CN.svg) · [PNG](./001-overview.zh-CN.png) · [003 · 跟着一次发布走完流程](./003-release.zh-CN.md)

![创作者通过管理机、构建机和运行机发布项目，访客通过应用入口访问。](./001-overview.zh-CN.png)

从左上角看创作者如何发布，从左下角看访客如何打开链接。图中的三台服务器分别负责管理、构建和运行。应用访问入口是一个逻辑组件。

实心圆代表已有能力，半实心圆代表原型实测，空心圆代表待接通。只有实线箭头对应的跨机调度已按图验证。CLI、构建流水线和公网 HTTPS 入口还需联调。

## 003 · 应用构建与发布

[阅读分步骤讲解与源码依据](./003-release.zh-CN.md) · [SVG](./003-release.zh-CN.svg) · [PNG](./003-release.zh-CN.png)

![从本地项目到已验证网址的发布流程草图。](./003-release.zh-CN.png)
