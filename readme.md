# POSO Desktop

English | [简体中文](readme.zh-CN.md)

POSO is a desktop AI content creation and publishing app built with a Tauri 2 shell, a Next.js 15 frontend, and a Rust backend. AI sessions are powered by the built-in Codex engine by default, supporting topic planning, drafting, rewriting, image creation, and multi-platform publishing in a single conversation.

## Features

- AI Creation Center: agent conversations, streaming output, draft cards, and asset panel
- Content creation workflows: bundled atomic skills and editable custom workflows
- Asset library, inspiration library, and template library
- Publishing center and scheduling: API publishing / browser publishing / ADB mobile publishing
- Traffic monitoring, account management, and mobile account warming
- Local SQLite, encrypted vault, MCP tool bridge, Skills, and workflow resources

## Screenshots

| Creation Center | Inspiration Library |
| --- | --- |
| ![Creation Center](screenshots/01-creation.png) | ![Inspiration Library](screenshots/02-inspiration.png) |

| Asset Library | Template Library |
| --- | --- |
| ![Asset Library](screenshots/03-materials.png) | ![Template Library](screenshots/04-templates.png) |

| Workflows | Publishing Center |
| --- | --- |
| ![Workflows](screenshots/05-workflows.png) | ![Publishing Center](screenshots/06-publish.png) |

| Scheduler | Account Management |
| --- | --- |
| ![Scheduler](screenshots/07-scheduler.png) | ![Account Management](screenshots/08-accounts.png) |

![Local Agent](screenshots/09-local-agent.png)

## Download

See [Releases](https://github.com/massifor/poso-desktop-app-release/releases) for the latest version.

| Platform | Architecture | Version | Installer |
| --- | --- | --- | --- |
| macOS | Apple Silicon (arm64) | 0.1.17 | [POSO_aarch64.dmg](https://github.com/massifor/poso-desktop-app-release/releases/latest/download/POSO_aarch64.dmg) |

> This repository currently provides only the macOS Apple Silicon installer. Windows, Linux, and Intel Mac installers will be added once the corresponding platform builds are available.

### Installation (macOS)

1. Open `POSO_aarch64.dmg` and drag `POSO.app` into Applications.
2. If macOS reports that the developer cannot be verified on first launch, allow it under System Settings → Privacy & Security.

## Verification

Platform, version, filename, and hash for every installer are recorded in [version.json](version.json). Verify the SHA-256 after downloading:

```bash
shasum -a 256 POSO_aarch64.dmg
```

`version.json` fields:

| Field | Description |
| --- | --- |
| `version` | Release version |
| `platforms[].platform` | Platform identifier, such as `macos` / `windows` / `linux` |
| `platforms[].arch` | Architecture identifier, such as `arm64` / `x64` |
| `platforms[].version` | Version of the installer |
| `platforms[].filename` | Stable installer filename without version, matching the file under `release/`; `/releases/latest/download/<filename>` never changes across releases |
| `platforms[].hash` | File hash in `algorithm:hex` format (currently `sha256`) |
| `platforms[].size` | File size in bytes |

## Repository Layout

```text
github/
├── readme.md           # English README and download guide (default)
├── readme.zh-CN.md     # Chinese README and download guide
├── version.json        # Installer metadata and hashes
├── release/            # Installers to publish
└── screenshots/        # Desktop app screenshots
```
