# 🦀 Awesome Rust Apps CN

> 精选优秀的 Rust 开源软件与应用，帮助中文用户发现、理解和使用 Rust 生态中的好工具。

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![License: CC0](https://img.shields.io/badge/内容许可-CC0%201.0-lightgrey.svg)](LICENSE)

**Awesome Rust Apps CN** 是一个面向中文用户的 Rust 软件导航项目。我们关注真正能解决问题的软件，而不只是 Rust 库或代码示例。

- 中文介绍：用尽量直白的语言说明软件能做什么。
- 方便发现：按用途、平台和软件形态分类。
- 信息透明：标注 Rust 使用程度、许可证和核验状态。
- 社区共建：欢迎提交项目、纠错和补充使用体验。

## 收录原则

1. **开源优先**：必须有公开源码仓库和明确许可证；许可证不明的项目仅进入待审核区。
2. **Rust 是核心技术**：主要应用逻辑或核心组件应由 Rust 实现。仅少量依赖 Rust 的项目不进入精选主列表。
3. **可实际使用**：优先收录有可用版本、清晰文档或可复现构建方式的项目。
4. **持续维护**：检查最近提交、Issue/PR 响应和 Release 情况；停止维护项目会标注状态。
5. **信息可追溯**：软件功能与平台支持以项目官方仓库/文档为准，不凭印象填写。
6. **不代表安全审计**：收录不等于代码审计、下载安全背书或商业推荐。

## 快速导航

| 分类 | 内容 |
|---|---|
| [桌面应用](categories/desktop.md) | 文件管理、效率工具、桌面应用 |
| [系统工具](categories/system-tools.md) | 系统监控、磁盘分析、清理工具 |
| [开发者工具](categories/developer-tools.md) | 编辑器、框架、搜索与开发基础设施 |
| [AI 工具](categories/ai-tools.md) | AI 应用、模型推理与开发辅助 |
| [网络工具](categories/networking.md) | 远程桌面、云存储与网络应用 |
| [多媒体](categories/multimedia.md) | 图片、音频、视频与创作工具 |
| [效率工具](categories/productivity.md) | 笔记、任务、自动化与个人效率 |
| [终端与 CLI](categories/terminal-cli.md) | Shell、终端、命令行工具 |
| [独立开发者作品](categories/indie-developers.md) | 中文独立开发者及个人开发者作品专题（与功能分类交叉） |

## 本期精选

| 项目 | 简介 | 平台 | Rust 使用情况 |
|---|---|---|---|
| [Arke](https://github.com/Koimsurai/Arke) | 基于 Rust/GPUI 的 Windows 文件管理器 | Windows；Linux 预览 | Rust 主体 |
| [Argus](https://github.com/Ray-lea/Argus) | 基于 Rust/GPUI Kit 的 Windows 任务管理器 | Windows | Rust 主体 |
| [RustyFiles](https://github.com/gelenmedya/rustyfiles) | 支持标签页、双面板和压缩包浏览的文件管理器 | Windows、macOS | Rust 主体 |
| [RustDesk](https://github.com/rustdesk/rustdesk) | 开源远程桌面软件 | 多平台 | Rust 主体 |
| [Zed](https://github.com/zed-industries/zed) | 高性能代码编辑器 | macOS、Linux、Windows | Rust 主体 |
| [PhotoCraft](https://github.com/storytold/photocraft) | 纯 Rust 图像编辑器 | 多平台 | Rust 主体 |
| [uv](https://github.com/astral-sh/uv) | 高速 Python 包与项目管理器 | 多平台 | Rust 主体 |
| [SolidCraft](https://github.com/tangency-labs/solidcraft) | 参数化 3D CAD，支持 MCP 自动化 | 多平台 | Rust 主体 |
| [RustFS](https://github.com/rustfs/rustfs) | S3 兼容分布式对象存储 | Linux/服务端 | Rust 主体 |
| [Plinth](https://github.com/DEEIX-AI/plinth) | 本地优先的 Markdown 编辑器 | 多平台 | Rust 主体 |
| [RustPin](https://github.com/just4pepsi/RustPin) | Windows 截图与桌面贴图工具 | Windows | Rust 主体（细节待复核） |

## 独立开发者作品

除了按软件用途分类，本项目也设有[独立开发者作品专题](categories/indie-developers.md)，用于发现个人开发者和小团队制作的优秀 Rust 软件。专题与功能分类交叉，不代表项目一定由个人独立完成。

## 分类范围说明

本项目不仅收录面向普通用户的桌面应用，也收录开发者工具、数据引擎、基础设施、嵌入式框架和专业创作软件。为了避免把不同受众的项目混在一起，各项目按主要用途分类。项目的 Rust 使用程度会明确标注；混合实现项目不会被描述为“纯 Rust”。

## 如何使用这份清单

- 普通用户：从分类页找到软件，进入官方仓库查看截图、安装包和文档。
- 开发者：查看项目技术栈、许可证和构建说明。
- 贡献者：阅读 [贡献指南](CONTRIBUTING.md)，通过 Issue 或 Pull Request 提交项目。

## 项目数据

结构化数据位于 [`data/projects.json`](data/projects.json)，后续可用于生成搜索网站、排行榜和自动更新流程。项目 Star 数不写死在仓库中，建议通过 GitHub API 或项目主页实时查看。

## 免责声明

本仓库是社区整理的导航目录，不托管第三方软件安装包，也不代表对第三方项目作出安全、质量或商业保证。下载前请核对仓库所有者、Release 页面、校验和及许可证。第三方项目的名称、商标、代码、截图和图标均归其权利人所有。

## 参与共建

欢迎提交项目、补充中文说明、修正平台信息和报告失效链接。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

---

如果这份清单对你有帮助，欢迎点亮 ⭐ Star，并分享给需要的朋友。
