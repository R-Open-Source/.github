<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/R-Open-Source/.github/main/profile/assets/wordmark-on-dark.png">
  <img alt="R Open Source" width="254" src="https://raw.githubusercontent.com/R-Open-Source/.github/main/profile/assets/wordmark-on-light.png">
</picture>

一组原生应用和可自托管的服务，由 [AyasukaRan](https://github.com/AyasukaRan) 维护。

## 应用 · Apps

| 项目 | 用途 | 进展 |
| --- | --- | --- |
| [**Rift**](https://github.com/R-Open-Source/Rift) | 终端与文件传输 · Terminal and file transfers | [源码](https://github.com/R-Open-Source/Rift) |
| [**Rime**](https://github.com/R-Open-Source/Rime) | 小说与漫画阅读器 · Reader | [源码](https://github.com/R-Open-Source/Rime) |
| [**Remote**](https://github.com/R-Open-Source/Remote) | 跨平台远程协助 · Remote assistance | [源码](https://github.com/R-Open-Source/Remote) |
| **Rune** | 文本编辑器 · Text editor | 规划中 |
| **Rite** | 办公套件 · Office suite | 规划中 |
| **Raven** | 邮件客户端 · Email | 规划中 |
| **Rove** | Post | 规划中 |

## 自托管与开发 · Hosting and development

| 项目 | 用途 | 进展 |
| --- | --- | --- |
| [**Reign**](https://github.com/R-Open-Source/Reign) | 统一账号、OAuth 授权与服务管理 · Account and service host | [预发布](https://github.com/R-Open-Source/Reign/releases) |
| [**Route-SDK**](https://github.com/R-Open-Source/Route-SDK) | 加密通信静态库、C 接口与 Rust 绑定 · Encrypted transport SDK | [预发布](https://github.com/R-Open-Source/Route-SDK/releases) |

在 Linux amd64 或 arm64 上部署一个 [Reign](https://github.com/R-Open-Source/Reign#readme) 容器，就能在服务中心安装、更新和回滚已接入的软件服务。添加服务时无需修改 Docker Compose。

从源码构建 Reign 时，构建工具会自动下载并校验对应平台的 [Route 静态库](https://github.com/R-Open-Source/Route-SDK/releases)。Route 核心实现保持私有，构建 Reign 无需私有仓库权限。

Reign 和 SDK 的公开代码采用 AGPLv3，附 [Route 链接许可](https://github.com/R-Open-Source/Route-SDK/blob/main/ROUTE-EXCEPTION)。预编译运行库适用[二进制许可](https://github.com/R-Open-Source/Route-SDK/blob/main/BINARY-LICENSE)。

[部署 Reign](https://github.com/R-Open-Source/Reign/blob/main/docs/deployment.md) · [服务接入](https://github.com/R-Open-Source/Reign/blob/main/docs/services.md) · [SDK 示例](https://github.com/R-Open-Source/Route-SDK/tree/main/examples) · [C ABI](https://github.com/R-Open-Source/Route-SDK/blob/main/docs/abi.md)

## [Rift](https://github.com/R-Open-Source/Rift)

在同一窗口使用本地终端和 SSH，管理端口转发，在本机、SFTP、SMB 与 S3 之间传输文件。

A native desktop terminal with local shells, SSH sessions, port forwarding and file transfers. Built with Rust and GPUI.

[使用说明](https://github.com/R-Open-Source/Rift#readme) · [Releases](https://github.com/R-Open-Source/Rift/releases) · [Issues](https://github.com/R-Open-Source/Rift/issues)

## [Rime](https://github.com/R-Open-Source/Rime)

导入自己的小说和漫画，离线阅读。可通过自托管服务在设备之间同步原书、书签和阅读进度。

A local-first reader for novels and comics. Read offline and pick up on another device with a self-hosted sync server.

[使用说明](https://github.com/R-Open-Source/Rime#readme) · [Roadmap](https://github.com/R-Open-Source/Rime/blob/main/ROADMAP.md) · [Issues](https://github.com/R-Open-Source/Rime/issues)

## [Remote](https://github.com/R-Open-Source/Remote)

在同一 Reign 账号的设备之间共享屏幕。双方核对设备指纹后，由被协助的一方逐次确认是否允许远程操作或打开 Rift 终端。

Share a screen between your devices. The person sharing chooses whether to allow remote control or terminal access for each session.

[使用说明](https://github.com/R-Open-Source/Remote#readme) · [服务端安装](https://github.com/R-Open-Source/Remote/blob/main/server/PACKAGING.md) · [Issues](https://github.com/R-Open-Source/Remote/issues)

欢迎在对应仓库提交问题和建议。请先移除日志或截图中的密钥、地址和私人文件。
