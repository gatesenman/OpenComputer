# OpenComputer（公開 fork）

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

> 本儲存庫是公開 fork。下文依據本 fork 中的說明撰寫，不應把未在本 fork 中寫明的內容理解為上游專案的承諾。

OpenComputer 的公開 fork：面向計算機使用智能體的可驗證軟體環境。

**最新發行版:** [v4.0](https://github.com/gatesenman/OpenComputer/releases/tag/v4.0)

本公開倉庫是 OpenComputer 的 fork。預設分支中的既有 README 爲上遊文檔（保持原樣），並註明安全報告請遵循本倉庫的 SECURITY.md。上遊說明將 OpenComputer 描述爲面向計算機使用智能體的可驗證軟體環境，涵蓋環境供給、任務生成與校驗器等。本文只概括本 fork，並不替換上遊 README 的結構，也不添加本 fork 未寫明的主張。本 fork 上存在名爲 「v4.0 — OpenComputer Desktop」 的 GitHub Release；具體內容請查看該 Release 和倉庫目錄。

## 介面截圖

本 fork 約定不替換上游 README，也不在此拉起完整合成／評估棧（E2B 沙箱等）。因此目前仍無法採集桌面端真實介面截圖。倉庫 `docs/` 提供專案站點頁（`index.html` / `demo.html`）與官方 SVG 圖示；Release `v4.0` 含桌面端安裝包，但截圖需在可執行環境下另行補齊。請不要把圖示、徽章或產生的模擬介面當作產品截圖。

## 功能特色

- 環境供給、任務生成與應用校驗器，說明見上遊 README 以及倉庫中的 `computer_env/`、`task_generator/`、`verifiers/` 目錄。
- 預設分支 README 保持爲上遊文檔。完整項目說明、論文連結和快速開始入口以該文件為準。

## 安裝

請遵循倉庫根目錄上遊 README 中的安裝與快速開始部分，以及 `computer_env/` 等子目錄 README 中的補充說明。除非某個 Release 產物明確提供，否則不要假定源碼樹中包含桌面安裝包。

## 相關文件

- [上遊 README（保留在預設分支）](README.md)
- [安全說明](SECURITY.md)
- [許可證文件](LICENSE)

## 貢獻

歡迎透過 Issue 和 Pull Request 參與，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。安全問題請按 [SECURITY.md](SECURITY.md) 私下回報。參與時請遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全性

請透過 [GitHub Security Advisories](https://github.com/gatesenman/OpenComputer/security/advisories/new) 私下回報安全漏洞，不要在公開 Issue 中回報。詳見 [SECURITY.md](SECURITY.md)。

## 授權條款

本專案使用 Apache-2.0 授權條款。詳見 [LICENSE](LICENSE) 檔案。
