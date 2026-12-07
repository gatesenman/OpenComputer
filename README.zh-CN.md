# OpenComputer（公开 fork）

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

> 本仓库是公开 fork。下文依据本 fork 中的说明撰写，不应把未在本 fork 中写明的内容理解为上游项目的承诺。

OpenComputer 的公开 fork：面向计算机使用智能体的可验证软件环境。

**最新发行版:** [v4.0](https://github.com/gatesenman/OpenComputer/releases/tag/v4.0)

本公开仓库是 OpenComputer 的 fork。默认分支中的既有 README 为上游文档（保持原样），并注明安全报告请遵循本仓库的 SECURITY.md。上游说明将 OpenComputer 描述为面向计算机使用智能体的可验证软件环境，涵盖环境供给、任务生成与校验器等。本文只概括本 fork，并不替换上游 README 的结构，也不添加本 fork 未写明的主张。本 fork 上存在名为 “v4.0 — OpenComputer Desktop” 的 GitHub Release；具体内容请查看该 Release 和仓库目录。

## 界面截图

本 fork 约定不替换上游 README，也不在此拉起完整合成/评估栈（E2B 沙箱等）。因此目前仍无法采集桌面端真实界面截图。仓库 `docs/` 提供项目站点页（`index.html` / `demo.html`）与官方 SVG 图标；Release `v4.0` 含桌面端安装包，但截图需在可运行环境下另行补齐。请不要把图标、徽章或生成的模拟界面当作产品截图。

## 功能特性

- 环境供给、任务生成与应用校验器，说明见上游 README 以及仓库中的 `computer_env/`、`task_generator/`、`verifiers/` 目录。
- 默认分支 README 保持为上游文档。完整项目说明、论文链接和快速开始入口以该文件为准。

## 安装

请遵循仓库根目录上游 README 中的安装与快速开始部分，以及 `computer_env/` 等子目录 README 中的补充说明。除非某个 Release 产物明确提供，否则不要假定源码树中包含桌面安装包。

## 相关文档

- [上游 README（保留在默认分支）](README.md)
- [安全说明](SECURITY.md)
- [许可证文件](LICENSE)

## 贡献

欢迎通过 Issue 和 Pull Request 参与，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全

请通过 [GitHub Security Advisories](https://github.com/gatesenman/OpenComputer/security/advisories/new) 私下报告安全漏洞，不要在公开 Issue 中报告。详见 [SECURITY.md](SECURITY.md)。

## 许可证

本项目使用 Apache-2.0 许可证。详见 [LICENSE](LICENSE) 文件。
