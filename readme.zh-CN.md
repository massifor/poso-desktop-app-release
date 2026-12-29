# POSO Desktop

[English](readme.md) | 简体中文

POSO 是一款桌面端 AI 内容创作与发布应用：Tauri 2 外壳、Next.js 15 前端与 Rust 后端，默认由内置 Codex 引擎驱动 AI 会话，支持在对话中完成选题、创作、改写、配图与多平台发布。

## 核心功能

- AI 创作中心：智能体会话、流式输出、草稿卡片与素材面板
- 内容创作工作流：随包原子技能与可编辑自定义工作流
- 素材库、灵感库、模板库
- 发布中心与定时调度：API 发布 / 浏览器发布 / ADB 手机发布
- 流量监控、帐号管理与手机养号
- 本地 SQLite、加密保险库、MCP 工具桥、Skills 与工作流资源

## 应用截图

| 创作中心 | 灵感库 |
| --- | --- |
| ![创作中心](screenshots/01-creation.png) | ![灵感库](screenshots/02-inspiration.png) |

| 素材库 | 模板库 |
| --- | --- |
| ![素材库](screenshots/03-materials.png) | ![模板库](screenshots/04-templates.png) |

| 工作流 | 发布中心 |
| --- | --- |
| ![工作流](screenshots/05-workflows.png) | ![发布中心](screenshots/06-publish.png) |

| 定时调度 | 帐号管理 |
| --- | --- |
| ![定时调度](screenshots/07-scheduler.png) | ![帐号管理](screenshots/08-accounts.png) |

![本地智能体](screenshots/09-local-agent.png)

## 下载

最新版本请查看 [Releases](https://github.com/massifor/poso-desktop-app-release/releases)。

| 平台 | 架构 | 版本 | 安装包 |
| --- | --- | --- | --- |
| macOS | Apple Silicon（arm64） | 0.1.17 | [POSO_aarch64.dmg](https://github.com/massifor/poso-desktop-app-release/releases/latest/download/POSO_aarch64.dmg) |

> 当前仓库仅包含 macOS Apple Silicon 安装包；Windows、Linux 与 Intel Mac 安装包待对应平台构建完成后补充。

### 安装说明（macOS）

1. 打开 `POSO_aarch64.dmg`，将 `POSO.app` 拖入「应用程序」。
2. 首次启动如提示无法验证开发者，请在「系统设置 → 隐私与安全性」中放行。

## 校验

全部安装包的平台、版本、文件名与哈希统一记录在 [version.json](version.json) 中。下载后可校验 SHA-256：

```bash
shasum -a 256 POSO_aarch64.dmg
```

`version.json` 字段说明：

| 字段 | 说明 |
| --- | --- |
| `version` | 本次发布的版本号 |
| `platforms[].platform` | 平台标识，如 `macos` / `windows` / `linux` |
| `platforms[].arch` | 架构标识，如 `arm64` / `x64` |
| `platforms[].version` | 安装包对应的版本号 |
| `platforms[].filename` | 不含版本号的稳定安装包文件名，对应 `release/` 下的文件；`/releases/latest/download/<文件名>` 跨版本保持不变 |
| `platforms[].hash` | 文件哈希，格式为 `算法:十六进制值`（当前为 `sha256`） |
| `platforms[].size` | 文件字节数 |

## 目录结构

```text
github/
├── readme.md           # 英文说明与下载指引（默认）
├── readme.zh-CN.md     # 中文说明与下载指引
├── version.json        # 各平台安装包元数据与哈希
├── release/            # 待发布的安装包
└── screenshots/        # 桌面端应用截图
```
