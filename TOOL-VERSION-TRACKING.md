# AI Coding 工具版本追蹤表

## 2026-12-25 官方資料增量複查

> 查證日期採 Asia/Taipei。Stable 依官方 GitHub Releases API 最新非 draft、非 prerelease release 判定；公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.358 stable | 2026-12-25 Asia/Taipei | [v2.1.358 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.358) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=100) | API 最新非 draft、非 prerelease；2026-12-24 03:55 UTC 發布。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.74.1 stable；v0.76.0-nightly.20261218.gd2cc59adf 為 prerelease | 2026-12-25 Asia/Taipei | [v0.74.1 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=100) | API 最新非 draft、非 prerelease 為 v0.74.1；nightly 不納入 stable 教學主線。未安裝或實測。 |
| Codex CLI | rust-v0.180.0 stable；rust-v0.181.0-alpha.20 為 alpha | 2026-12-25 Asia/Taipei | [rust-v0.180.0 release](https://github.com/openai/codex/releases/tag/rust-v0.180.0) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=100) | API 最新非 draft、非 prerelease；alpha 僅列觀察，不納入 stable。未安裝或回歸測試。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-25 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=100) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | API 最新非 draft、非 prerelease 標籤仍為 2026-07-28；已確認官方規格頁可讀，未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.4.1；TypeScript SDK v2.6.0 | 2026-12-25 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=100) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=100) | 依各 repository 官方 API 最新非 draft、非 prerelease；各 SDK 版本不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新條目：2026-12-24「Automations cron trigger and more in Copilot for JetBrains」 | 2026-12-25 Asia/Taipei | [官方 Changelog 條目](https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/) · [官方 Changelog RSS](https://blog.github.com/changelog/feed/) | RSS 最新項目發布於 2026-12-24 19:35 UTC；屬 GitHub Copilot／JetBrains 平台公告，不推論三個 CLI 能力或本專案設定。 |

本次直接查詢 Claude Code、Gemini CLI、Codex、MCP protocol 與兩個 MCP SDK 官方 Releases API，以及 GitHub Changelog RSS；並確認 MCP 官方 2026-07-28 規格頁回應正常。未執行產品安裝、安全測試、protocol conformance 或 benchmark；產品行為仍為「待實測」，不填寫 PASS。

## 2026-12-24 官方資料增量複查

> 查證日期採 Asia/Taipei。Stable 依官方 GitHub Releases API 最新非 draft、非 prerelease release 判定；公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.357 stable | 2026-12-24 Asia/Taipei | [v2.1.357 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.357) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=100) | API 最新非 draft、非 prerelease；2026-12-23 03:05 UTC 發布。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.74.1 stable；v0.75.0-preview.1 與 v0.76.0-nightly.20261218 為 prerelease | 2026-12-24 Asia/Taipei | [v0.74.1 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=100) | API 最新非 draft、非 prerelease 為 v0.74.1；preview/nightly 不納入 stable 教學主線。未安裝或實測。 |
| Codex CLI | rust-v0.180.0 stable；rust-v0.181.0-alpha.9 為 alpha | 2026-12-24 Asia/Taipei | [rust-v0.180.0 release](https://github.com/openai/codex/releases/tag/rust-v0.180.0) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=100) | API 最新非 draft、非 prerelease；alpha 僅列觀察，不納入 stable。未安裝或回歸測試。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-24 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=100) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | API 最新非 draft、非 prerelease 標籤仍為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.4.1；TypeScript SDK v2.6.0（另見 v1.32.3） | 2026-12-24 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=100) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=100) | 依各 repository 官方 API 最新非 draft、非 prerelease；各 SDK 版本不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新條目：2026-12-23「Secret scanning adds CrowdStrike and GoDaddy detectors」 | 2026-12-24 Asia/Taipei | [官方 Changelog 條目](https://blog.github.com/changelog/2026-12-23-secret-scanning-adds-crowdstrike-and-godaddy-detectors/) · [官方 Changelog RSS](https://blog.github.com/changelog/feed/) | RSS 最新項目發布於 2026-12-23 18:35 UTC；屬 GitHub 平台公告，不推論三個 CLI 能力或本專案設定。 |

本次直接查詢 Claude Code、Gemini CLI、Codex、MCP protocol 與兩個 MCP SDK 官方 Releases API，以及 GitHub Changelog RSS；並查閱 MCP 官方 2026-07-28 規格資料。未執行產品安裝、安全測試、protocol conformance 或 benchmark；產品行為仍為「待實測」，不填寫 PASS。

## 2026-12-22 官方資料增量複查

> 查證日期採 Asia/Taipei。Stable 依官方 GitHub Releases API 最新非 draft、非 prerelease release 判定；公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.354 stable | 2026-12-22 Asia/Taipei | [v2.1.354 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.354) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=20) | API 最新非 draft、非 prerelease；2026-12-21 19:35 UTC 發布。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.74.1 stable | 2026-12-22 Asia/Taipei | [v0.74.1 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=20) | API 最新非 draft、非 prerelease。未安裝或實測；preview/nightly 不納入 stable 教學主線。 |
| Codex CLI | rust-v0.179.0 stable | 2026-12-22 Asia/Taipei | [rust-v0.179.0 release](https://github.com/openai/codex/releases/tag/rust-v0.179.0) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=20) | API 最新非 draft、非 prerelease；alpha 僅列觀察，不納入 stable。未安裝或回歸測試。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-22 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=20) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | API 最新正式標籤仍為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.4.1；TypeScript SDK v2.6.0（另見 v1.32.3） | 2026-12-22 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=20) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=20) | Python v2.4.1 為最新非 draft、非 prerelease；另有 v1.30.1。各 SDK 版本不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新條目：2026-12-21「Email notification fixes on github.com」 | 2026-12-22 Asia/Taipei | [官方 Changelog 條目](https://blog.github.com/changelog/2026-12-21-email-notification-fixes-on-github-com/) · [官方 Changelog RSS](https://blog.github.com/changelog/feed/) | RSS 最新項目發布於 2026-12-21 22:29 UTC；屬 GitHub 平台公告，不推論三個 CLI 能力或本專案設定。 |

本次直接查詢 Claude Code、Gemini CLI、Codex、MCP protocol 與兩個 MCP SDK 官方 Releases API，以及 GitHub Changelog RSS。MCP 官方規格 release 仍為 2026-07-28；本次未執行 protocol conformance、產品安裝、安全測試或 benchmark。產品行為仍為「待實測」，不填寫 PASS。

## 2026-12-19 官方資料增量複查

> 查證日期採 Asia/Taipei。Stable 依官方 GitHub Releases API 最新非 draft、非 prerelease release 判定；公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.353 stable | 2026-12-19 Asia/Taipei | [v2.1.353 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.353) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=20) | API 最新非 draft、非 prerelease；2026-12-18 20:34 UTC 發布。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.74.1 stable；v0.75.0-preview.1 與 v0.76.0-nightly.20261217 為 prerelease | 2026-12-19 Asia/Taipei | [v0.74.1 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.1) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=20) | 依 API 最新非 draft、非 prerelease 分層；preview/nightly 不納入 stable 教學主線。未安裝或實測。 |
| Codex CLI | rust-v0.179.0 stable；rust-v0.180.0-alpha.8 為 alpha | 2026-12-19 Asia/Taipei | [rust-v0.179.0 release](https://github.com/openai/codex/releases/tag/rust-v0.179.0) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=20) | Alpha 僅列觀察，不納入 stable。未安裝或回歸測試。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-18 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=10) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | API 最新正式標籤仍為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.4.0；TypeScript SDK v2.6.0（另見 v1.32.3） | 2026-12-19 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=20) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=20) | Python v2.4.0 於 12/18 23:33 UTC 發布；各 SDK 版本不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新條目：2026-12-18「GitHub Copilot models deprecated on December 18, 2026」 | 2026-12-19 Asia/Taipei | [官方 Changelog 條目](https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/) · [官方 Changelog RSS](https://blog.github.com/changelog/feed/) | RSS 最新項目發布於 2026-12-18 19:18 UTC；屬 GitHub 平台公告，不推論三個 CLI 能力或本專案設定。 |

本次直接查詢 Claude Code、Gemini CLI、Codex、MCP protocol 與兩個 MCP SDK 官方 Releases API，以及 GitHub Changelog RSS；並開啟 MCP 官方規格頁。未執行產品安裝、安全測試或 benchmark；產品行為仍為「待實測」，不填寫 PASS。

## 2026-12-16 官方資料增量複查

> 查證日期採 Asia/Taipei。stable 依官方 GitHub Releases API 最新非 draft、非 prerelease release 判定；發布公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.348 stable | 2026-12-16 Asia/Taipei | [v2.1.348 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.348) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=100) | API 最新非 draft、非 prerelease；發布於 2026-12-15 20:07 UTC。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.74.0 stable；v0.75.0-preview.0 為 prerelease | 2026-12-16 Asia/Taipei | [v0.74.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.74.0) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=100) | API 最新非 draft、非 prerelease 為 v0.74.0；preview 不納入 stable 教學主線。未安裝或實測。 |
| Codex CLI | rust-v0.178.0 stable；rust-v0.179.0-alpha.4 為 prerelease | 2026-12-16 Asia/Taipei | [rust-v0.178.0 release](https://github.com/openai/codex/releases/tag/rust-v0.178.0) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=100) | API 最新非 draft、非 prerelease；發布於 2026-12-15 22:13 UTC。alpha 僅列觀察，不納入 stable。未安裝或回歸測試。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-16 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=100) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | API 最新非 draft、非 prerelease 標籤仍為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.3.0；TypeScript v2.5.0，各自最新 stable | 2026-12-16 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=100) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=100) | 依各 repository 官方 API 最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新可見 2026-12-15 UTC：GitHub Copilot models deprecated 公告；另有 Kimi K3.1 Pro available、Copilot cloud sessions computer use 公告 | 2026-12-16 Asia/Taipei | [官方 Changelog RSS](https://blog.github.com/changelog/feed/) | RSS 最新項目依本次讀取結果；平台公告不推論三個 CLI 能力或本專案設定。 |

本次直接查詢六個官方 GitHub Releases API 與 GitHub Changelog RSS。未執行產品安裝、安全測試或 benchmark；產品行為仍為「待實測」，不填寫 PASS。

## 2026-12-15 官方資料增量複查

> 查證日期採 Asia/Taipei。stable 依官方 GitHub Releases API 最新非 draft、非 prerelease release 判定；公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.347 stable | 2026-12-15 Asia/Taipei | [v2.1.347 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.347) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=50) | API 最新非 draft、非 prerelease；發布於 2026-12-14 19:55 UTC。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.73.0 stable；v0.74.0-preview.1 與 v0.75.0-nightly 為 prerelease | 2026-12-15 Asia/Taipei | [v0.73.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=50) | API 最新非 draft、非 prerelease 為 v0.73.0；preview/nightly 不納入 stable 教學主線。未安裝或實測。 |
| Codex CLI | rust-v0.177.4 stable；rust-v0.179.0-alpha.2 為 alpha | 2026-12-15 Asia/Taipei | [rust-v0.177.4 release](https://github.com/openai/codex/releases/tag/rust-v0.177.4) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=50) | API 最新非 draft、非 prerelease；alpha 僅列觀察，不納入 stable。未安裝或回歸測試。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-15 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=50) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | API 最新非 draft、非 prerelease 標籤仍為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.3.0；TypeScript v2.5.0，各自最新 stable | 2026-12-15 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=50) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=50) | 依各 repository 官方 API 最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新可見 2026-12-14 UTC：npm 停止以 bypass-2FA token 直接發布的公告；另有 PyPI 套件防火牆支援 | 2026-12-15 Asia/Taipei | [官方 Changelog RSS](https://blog.github.com/changelog/feed/) · [npm 公告](https://blog.github.com/changelog/2026-12-14-npm-ending-bypass-2fa-direct-publishing-feb-28-2027-whats-next-ga/) · [PyPI firewall](https://blog.github.com/changelog/2026-12-14-package-firewall-now-supports-pypi-packages/) | 以本次官方 RSS 最新項目為準；平台公告不推論三個 CLI 能力或本專案設定。 |

本次直接查詢五個官方 GitHub Releases API 與 GitHub Changelog RSS。未執行產品安裝、安全測試或 benchmark；產品行為仍為「待實測」，不填寫 PASS。

## 2026-12-13 官方資料增量複查

> 查證日期採 Asia/Taipei。stable 依官方 GitHub Releases API 最新非 draft、非 prerelease release 判定；公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.346 stable | 2026-12-13 Asia/Taipei | [v2.1.346 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=100) | API 最新非 draft、非 prerelease；發布於 2026-12-11 19:54 UTC。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.73.0 stable | 2026-12-13 Asia/Taipei | [v0.73.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=100) | API 最新非 draft、非 prerelease；發布於 2026-12-08 22:45 UTC。未安裝或實測，preview/nightly 不納入 stable 主線。 |
| Codex CLI | rust-v0.177.4 stable | 2026-12-13 Asia/Taipei | [rust-v0.177.4 release](https://github.com/openai/codex/releases/tag/rust-v0.177.4) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=100) | API 最新非 draft、非 prerelease；發布於 2026-12-12 21:59 UTC。未安裝或回歸測試，alpha 不納入 stable。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-13 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=100) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | API 最新非 draft、非 prerelease 標籤仍為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.3.0；TypeScript v2.5.0，各自最新 stable | 2026-12-13 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=100) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=100) | 依各 repository 官方 API 最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新可見 2026-12-12 UTC：Decision models in GitHub Copilot（public preview）；另有 12/11 GPT-6.3 Astra GA 公告 | 2026-12-13 Asia/Taipei | [官方 Changelog RSS](https://blog.github.com/changelog/feed/) · [Decision models](https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk/) · [GPT-6.3 Astra](https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/) | Decision models 為 Copilot SDK／clients 的 public preview；Copilot 公告不推論 Claude Code、Gemini CLI、Codex CLI 能力或本專案設定。 |

本次直接查詢六個官方 GitHub Releases API 與 GitHub Changelog RSS。未執行產品安裝、安全測試或 benchmark；產品行為仍為「待實測」，不填寫 PASS。

## 2026-12-12 官方資料增量複查

> 查證日期採 Asia/Taipei。stable 依官方 GitHub Releases API 最新非 draft、非 prerelease release 判定；公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.346 stable | 2026-12-12 Asia/Taipei | [v2.1.346 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=100) | 官方 API 最新非 draft、非 prerelease；發布於 2026-12-11 19:54 UTC。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.73.0 stable | 2026-12-12 Asia/Taipei | [v0.73.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=100) | 官方 API 最新非 draft、非 prerelease；發布於 2026-12-08 22:45 UTC。未安裝或實測，preview/nightly 不納入 stable 主線。 |
| Codex CLI | rust-v0.177.3 stable | 2026-12-12 Asia/Taipei | [rust-v0.177.3 release](https://github.com/openai/codex/releases/tag/rust-v0.177.3) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=100) | 官方 API 最新非 draft、非 prerelease；發布於 2026-12-11 23:26 UTC。未安裝或回歸測試，alpha 不納入 stable。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-12 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=100) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | 官方 API 最新非 draft、非 prerelease 標籤仍為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.3.0；TypeScript v2.5.0，各自最新 stable | 2026-12-12 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=100) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=100) | 依各 repository 官方 API 最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新可見 2026-12-12 UTC 條目：GPT-6.3 Astra in GitHub Copilot、Copilot usage reporting 改善；12/10 另有 programmatic tool calling、issue artifacts GA 等 | 2026-12-12 Asia/Taipei | [官方 Changelog RSS](https://blog.github.com/changelog/feed/) · [GPT-6.3 Astra](https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/) · [Usage reporting](https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga/) · [Programmatic tool calling](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/) | 依 RSS 發布時間；GitHub Copilot 平台公告不推論三個 CLI 能力或本專案設定。 |

本次直接查詢六個官方 GitHub Releases API 與 GitHub Changelog RSS。未執行產品安裝、安全測試或 benchmark；產品行為一律仍為「待實測」，不填寫 PASS。

## 2026-12-11 官方資料增量複查

> 查證日期採 Asia/Taipei。以下 stable 依官方 GitHub Releases API 中最新非 draft、非 prerelease release 判定；公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.345 stable | 2026-12-11 Asia/Taipei | [v2.1.345 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=30) | API 最新非 draft、非 prerelease；發布於 2026-12-10 22:04 UTC。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.73.0 stable | 2026-12-11 Asia/Taipei | [v0.73.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=30) | API 最新非 draft、非 prerelease；發布於 2026-12-08 22:45 UTC。未安裝或實測，preview/nightly 不納入 stable 主線。 |
| Codex CLI | rust-v0.177.0 stable | 2026-12-11 Asia/Taipei | [rust-v0.177.0 release](https://github.com/openai/codex/releases/tag/rust-v0.177.0) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=30) | API 最新非 draft、非 prerelease；發布於 2026-12-11 00:32 UTC。未安裝或回歸測試，alpha 不納入 stable。 |
| MCP protocol | 2026-07-28 最新正式版 | 2026-12-11 Asia/Taipei | [Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=30) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | 官方 API 最新非 draft、非 prerelease 標籤仍為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.3.0；TypeScript v2.5.0，各自最新 stable | 2026-12-11 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=30) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=30) | 依各 repo 官方 API 最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新可見 2026-12-10 條目，含 Copilot programmatic tool calling、issue artifacts GA、GitHub Desktop 4.0 與 Copilot image generation GA | 2026-12-11 Asia/Taipei | [官方 Changelog RSS](https://blog.github.com/changelog/feed/) · [Programmatic tool calling](https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot/) · [Issue artifacts GA](https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/) | 以官方 RSS 發布時間為準；issue statuses/repository boards 為 preview。平台公告不推論三個 CLI 能力或本專案設定。 |

本次直接查詢六個官方 GitHub Releases API 與 GitHub Changelog RSS。未執行產品安裝、安全測試或 benchmark；產品行為一律仍為「待實測」，不填寫 PASS。

## 2026-12-10 官方資料增量複查

> 查證日期採 Asia/Taipei。以下版本依官方 GitHub Releases 頁面當日可見標籤分層；release 公告不代表本專案已安裝、相容性已確認或產品行為測試通過。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.341 stable | 2026-12-10 Asia/Taipei | [v2.1.341 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.341) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=30) | 官方 API 最新非 draft、非 prerelease；發布於 2026-12-09 20:25 UTC。未安裝或回歸測試，產品行為仍待實測。 |
| Gemini CLI | v0.73.0 stable；v0.74.0-preview.0 與 v0.73.0-nightly.20261209 為 prerelease | 2026-12-10 Asia/Taipei | [v0.73.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=30) | API 最新非 draft、非 prerelease 為 v0.73.0；preview/nightly 不納入 stable 教學主線。未安裝或實測。 |
| Codex CLI | rust-v0.175.0 stable | 2026-12-10 Asia/Taipei | [rust-v0.175.0 release](https://github.com/openai/codex/releases/tag/rust-v0.175.0) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=30) | API 最新非 draft、非 prerelease；發布於 2026-12-09 01:53 UTC；alpha 不納入 stable。未安裝或回歸測試。 |
| MCP protocol | 2026-07-28 為目前最新正式版 | 2026-12-10 Asia/Taipei | [MCP Releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=30) · [2026-07-28 規格](https://modelcontextprotocol.io/specification/2026-07-28) | 官方 API 最新非 draft、非 prerelease 標籤為 2026-07-28；未執行 protocol conformance 測試。 |
| MCP SDK | Python v2.3.0；TypeScript v2.5.0，各自最新 stable | 2026-12-10 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=30) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=30) | 依各 repo 官方 API 最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| GitHub Changelog | RSS 最新條目為 2026-12-09「Severity filters for GitHub Copilot code review」；此前亦有 12/08 條目 | 2026-12-10 Asia/Taipei | [官方 Changelog RSS](https://blog.github.com/changelog/feed/) · [12/09 條目](https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/) | 以 RSS 發布時間為準；屬 GitHub 平台公告，不推論三個 CLI 能力或本專案設定。 |

本次以官方 GitHub Releases API、GitHub Changelog RSS 查核版本與公告日期。未執行產品安裝、安全測試或 benchmark；產品行為一律仍為「待實測」，不填寫 PASS。

## 2026-12-07 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依 GitHub 官方 Releases API（stable = 非 draft、非 prerelease）；公告不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.337 stable（未見較新 stable） | 2026-12-06 Asia/Taipei | [v2.1.337 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) · [Releases API](https://api.github.com/repos/anthropics/claude-code/releases?per_page=30) | API 最新非 draft、非 prerelease；發布於 2026-12-04 19:25 UTC。未安裝／回歸測試。 |
| Gemini CLI | v0.72.0 stable（未見較新 stable） | 2026-12-06 Asia/Taipei | [v0.72.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0) · [Releases API](https://api.github.com/repos/google-gemini/gemini-cli/releases?per_page=30) | API 最新非 draft、非 prerelease；preview／nightly 不納入 stable。未安裝／實測。 |
| Codex CLI | rust-v0.174.0 stable（未見較新 stable） | 2026-12-06 Asia/Taipei | [rust-v0.174.0 release](https://github.com/openai/codex/releases/tag/rust-v0.174.0) · [Releases API](https://api.github.com/repos/openai/codex/releases?per_page=30) | API 最新非 draft、非 prerelease；發布於 2026-12-04 02:05 UTC。未安裝／回歸測試；alpha 不納入 stable。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 各自最新 stable | 2026-12-06 Asia/Taipei | [Python SDK Releases API](https://api.github.com/repos/modelcontextprotocol/python-sdk/releases?per_page=30) · [TypeScript SDK Releases API](https://api.github.com/repos/modelcontextprotocol/typescript-sdk/releases?per_page=30) | 官方 API 各自最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| MCP protocol | 2026-07-28 最新正式 revision | 2026-12-06 Asia/Taipei | [MCP releases API](https://api.github.com/repos/modelcontextprotocol/modelcontextprotocol/releases?per_page=30) · [2026-07-28 specification](https://modelcontextprotocol.io/specification/2026-07-28) | API 最新非 draft、非 prerelease 標籤仍為 2026-07-28；本次可開啟該版官方規格頁。未執行 protocol conformance 測試。 |
| GitHub Changelog | RSS 最新條目於 2026-12-04 UTC；含 billing contact email verification、new GitHub Apps/OAuth apps expiring user tokens GA、Copilot usage metrics PR activity、VS Code November releases、repository code coverage public preview 等 | 2026-12-07 Asia/Taipei | [官方 Changelog RSS](https://blog.github.com/changelog/feed/) · [Expiring tokens GA](https://blog.github.com/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/) · [Code coverage preview](https://blog.github.com/changelog/2026-12-04-repository-code-coverage-view-is-now-in-public-preview/) | 以 RSS 實際最新項目為準；coverage view 為 public preview。平台公告不推論三個 CLI 能力或本專案設定。 |

本次直接讀取六個官方 GitHub Releases API、GitHub Changelog RSS 與 MCP 官方規格頁。未執行產品安裝、安全測試或 benchmark；所有產品行為結果仍為「待實測」，不填寫 PASS。

## 2026-12-05 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依官方 GitHub Releases API（stable = 非 draft、非 prerelease）；公告不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.337 stable | 2026-12-05 Asia/Taipei | [v2.1.337 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.337) · [Releases](https://github.com/anthropics/claude-code/releases) | 官方 API 最新非 draft、非 prerelease；2026-12-04 19:25 UTC 發布。Release notes 含 plugin git address 安裝、部分 Desktop/cloud/Remote Control 背景 skill、MCP server detail `built_in` 欄位及多項修正；未安裝／回歸測試，不視為產品驗收。 |
| Gemini CLI | v0.72.0 stable | 2026-12-05 Asia/Taipei | [v0.72.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0) · [Releases](https://github.com/google-gemini/gemini-cli/releases) | API 頂端另有 v0.73.0-preview.2 與 nightly，均為 prerelease；不納入 stable。未安裝／實測。 |
| Codex CLI | rust-v0.174.0 stable | 2026-12-05 Asia/Taipei | [rust-v0.174.0 release](https://github.com/openai/codex/releases/tag/rust-v0.174.0) · [Releases](https://github.com/openai/codex/releases) | 官方 API 最新非 draft、非 prerelease；2026-12-04 02:05 UTC 發布。Release notes 提及 Cloud TUI、usage/status、read-only restriction 與 Linux/Windows symlink sandbox 修正等；未安裝／回歸測試。Alpha 不納入 stable。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 各自最新 stable | 2026-12-05 Asia/Taipei | [Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 依官方 API 各自最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| MCP protocol | 2026-07-28 最新正式 revision | 2026-12-05 Asia/Taipei | [MCP releases](https://github.com/modelcontextprotocol/modelcontextprotocol/releases) · [2026-07-28 specification](https://modelcontextprotocol.io/specification/2026-07-28) · [官方 Security Best Practices](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices.md) | Releases API 最新正式標籤仍為 2026-07-28；官方 llms.txt 確認現行版文件路徑。Security Best Practices 明示 DCR 自此版本 deprecated，並記載 proxy confused-deputy、token passthrough 等風險；尚未在本專案安全矩陣實測，不代表 PASS。 |
| GitHub Changelog | 12/04 feed 最新條目涵蓋 GitHub Apps/OAuth apps expiring user tokens GA、Copilot usage metrics PR activity、code coverage view public preview 等 | 2026-12-05 Asia/Taipei | [官方 Changelog feed](https://blog.github.com/changelog/feed/) | feed 查得 12/04 條目；coverage view 為 preview。這些是 GitHub 平台公告，不推論三個 CLI 能力或本專案設定。 |

本次直接查官方 Releases API、GitHub Changelog feed 與 MCP 官方文件；未執行產品安裝、安全測試或 benchmark。所有產品行為結果仍為「待實測」，不填寫 PASS。

## 2026-12-04 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依官方 GitHub Releases（stable = 非 draft、非 prerelease）；公告不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.336 stable | 2026-12-04 Asia/Taipei | [v2.1.336 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.336) · [Releases](https://github.com/anthropics/claude-code/releases) | 2026-12-03 20:16 UTC 發布；以官方 Releases API 確認最新非 draft、非 prerelease。未安裝／回歸測試；功能可用性依方案與環境驗證。 |
| Gemini CLI | v0.72.0 stable | 2026-12-04 Asia/Taipei | [v0.72.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0) · [Releases](https://github.com/google-gemini/gemini-cli/releases) | 最新 stable 仍為 v0.72.0；preview／nightly 不納入 stable 主線。未安裝或實測。 |
| Codex CLI | rust-v0.173.0 stable | 2026-12-04 Asia/Taipei | [rust-v0.173.0 release](https://github.com/openai/codex/releases/tag/rust-v0.173.0) · [Releases](https://github.com/openai/codex/releases) | GitHub release 頁確認發布於 2026-12-02 02:16 UTC；官方 API 本次回應 502，未能用 API 複核是否有更新版本，故版本狀態需下次重查。未安裝或回歸測試。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 各自仍為最新 stable | 2026-12-04 Asia/Taipei | [Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 官方 Releases API 最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| MCP protocol | 2026-07-28 仍為最新正式 revision | 2026-12-04 Asia/Taipei | [MCP releases](https://github.com/modelcontextprotocol/modelcontextprotocol/releases) · [Specification](https://modelcontextprotocol.io/specification/) | 官方 Releases API 最新正式標籤仍為 2026-07-28。文件維護不等於新 protocol release。 |
| GitHub Changelog | 最新 feed 條目日期至 12/03；包含 PR Overview、Copilot code review 掃描、issue timeline preview、Azure DevOps／Trello／Cypress connector、SHA-256 Git repos preview，以及 12/02 用量與 `pull_request_target` 公告 | 2026-12-04 Asia/Taipei | [GitHub Changelog feed](https://blog.github.com/changelog/feed/) · [2026 年 Changelog](https://blog.github.com/changelog/2026/) | 12/04 查核時官方 feed 最新條目為 12/03。預覽功能維持 preview 標示；平台公告不推論三個 CLI 能力或本專案設定。 |

本次以官方 Releases API、Codex 官方 release 頁、MCP 官方 releases 與 GitHub Changelog feed 查核；Codex Releases API 回應 502，已明確保留此限制。未執行產品安全矩陣或 benchmark，仍標為「待實測」，不填寫 PASS。

## 2026-12-03 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依官方 GitHub Releases API（stable = 非 draft、非 prerelease）；公告不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.335 stable | 2026-12-03 Asia/Taipei | [v2.1.335 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.335) · [Releases](https://github.com/anthropics/claude-code/releases) | 2026-12-03 00:17 UTC 發布；公告含遠端 MCP connector、Linux desktop 與 harness audit 等變更。未安裝／回歸測試；方案限定與功能實際可用性須依官方說明及環境驗證。 |
| Gemini CLI | v0.72.0 stable | 2026-12-03 Asia/Taipei | [v0.72.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.0) · [Releases](https://github.com/google-gemini/gemini-cli/releases) | 2026-12-02 05:40 UTC 發布；官方 API 最新非 draft、非 prerelease。v0.73.0-preview.2 與 nightly 維持 preview／nightly，不納入 stable 主線；未安裝或實測。 |
| Codex CLI | rust-v0.173.0 stable | 2026-12-03 Asia/Taipei | [rust-v0.173.0 release](https://github.com/openai/codex/releases/tag/rust-v0.173.0) · [Releases](https://github.com/openai/codex/releases) | 2026-12-02 02:16 UTC 發布；官方 API 最新非 draft、非 prerelease。包含 hooks failure blocking 等公告，未安裝或回歸測試。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 各自仍為最新 stable | 2026-12-03 Asia/Taipei | [Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 依官方 Releases API 各自最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| MCP protocol | 2026-07-28 仍為最新正式 revision | 2026-12-03 Asia/Taipei | [MCP releases](https://github.com/modelcontextprotocol/modelcontextprotocol/releases) · [Specification](https://modelcontextprotocol.io/specification/) | Releases API 最新正式標籤仍為 2026-07-28。協議主分支近期有 client support matrix 文件更新，文件維護不等於新 protocol release。 |
| GitHub Changelog | 12/2 可見四項，含 Actions `pull_request_target` 預設封鎖公告 | 2026-12-03 Asia/Taipei | [2026 年 Changelog](https://github.blog/changelog/month/12-2026/) · [Actions 公告](https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/) | 另有 AI usage API 每模型 token 明細、billing report 24 個月限制、usage report user ID 欄位。Actions 公告需依 repo 是否受影響核對，不推論三個 CLI 能力或本專案設定。 |

本次以官方 GitHub Releases API、官方 release notes、MCP releases 與 GitHub Changelog 查核；未執行產品安全矩陣或 benchmark，仍標為「待實測」，不填寫 PASS。

## 2026-12-02 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依官方 GitHub Releases API（stable = 非 draft、非 prerelease）；公告不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.334 stable | 2026-12-02 Asia/Taipei | [v2.1.334 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.334) · [Releases](https://github.com/anthropics/claude-code/releases) | 2026-12-01 22:12 UTC 發布。包含 Windows ARM `/desktop`、模型列表搜尋、gateway config check 與 worktree 修正等；未安裝／回歸測試，功能公告不代表安全測試通過。 |
| Gemini CLI | v0.71.1 stable | 2026-12-02 Asia/Taipei | [v0.71.1 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.71.1) · [Releases](https://github.com/google-gemini/gemini-cli/releases) | 官方 API 最新非 draft、非 prerelease；未安裝或實測。 |
| Codex CLI | rust-v0.172.0 stable | 2026-12-02 Asia/Taipei | [rust-v0.172.0 release](https://github.com/openai/codex/releases/tag/rust-v0.172.0) · [Releases](https://github.com/openai/codex/releases) | 官方 API 最新非 draft、非 prerelease；未安裝或實測。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 各自仍為最新 stable | 2026-12-02 Asia/Taipei | [Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 依官方 Releases API 各自最新非 draft、非 prerelease；不代表 client/server 相容性已測。 |
| MCP protocol | 2026-07-28 仍為最新正式 revision | 2026-12-02 Asia/Taipei | [MCP releases](https://github.com/modelcontextprotocol/modelcontextprotocol/releases) · [Specification](https://modelcontextprotocol.io/specification/) | 官方 API 最新正式標籤仍為 2026-07-28；文件變更／提案不等同正式 protocol release。 |
| GitHub Changelog | 12/1 可見三項：Targeted organization model rules 退役公告、平台限制預告、command palette 更新 | 2026-12-02 Asia/Taipei | [2026 年 Changelog](https://github.blog/changelog/month/12-2026/) · [平台限制公告](https://github.blog/changelog/2026-12-01-upcoming-github-platform-updates-to-protect-the-customer-experience/) · [模型規則公告](https://github.blog/changelog/2026-12-01-deprecation-of-org-model-targeting-rules-preview/) | 平台限制自 2027-01-05 起推出；組織模型 targeting rules 為 preview 並將退役。屬 GitHub 平台資訊，不推論三個 CLI 能力或本專案設定。 |

本次以官方 Releases API 與 GitHub Changelog 頁面查核版本／公告；未執行產品安全矩陣或 benchmark，仍標為「待實測」，不填寫 PASS。

## 2026-11-30 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依 GitHub 官方 Releases API（stable = 非 draft、非 prerelease）；公告不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.332 stable，未見較新 stable | 2026-11-30 Asia/Taipei | [v2.1.332 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.332) · [Releases](https://github.com/anthropics/claude-code/releases) | 官方 Releases API 最新非 draft、非 prerelease；未安裝或回歸測試。 |
| Gemini CLI | v0.71.1 stable，未見較新 stable | 2026-11-30 Asia/Taipei | [v0.71.1 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.71.1) · [Releases](https://github.com/google-gemini/gemini-cli/releases) | 官方 Releases API 最新非 draft、非 prerelease；未安裝或實測。 |
| Codex CLI | rust-v0.172.0 stable，未見較新 stable | 2026-11-30 Asia/Taipei | [rust-v0.172.0 release](https://github.com/openai/codex/releases/tag/rust-v0.172.0) · [Releases](https://github.com/openai/codex/releases) | 官方 Releases API 最新非 draft、非 prerelease；未安裝或實測。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 各自仍為最新 stable | 2026-11-30 Asia/Taipei | [Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 以官方 Releases API 最新非 draft、非 prerelease 判定；不代表 client/server 相容性已測。 |
| MCP protocol | 2026-07-28 仍為最新正式 revision | 2026-11-30 Asia/Taipei | [Specification releases](https://github.com/modelcontextprotocol/modelcontextprotocol/releases) · [specification](https://modelcontextprotocol.io/specification/) | 以官方 repository releases 查核；文件變更或提案不等同正式 protocol release。 |
| GitHub Changelog | 本月頁面最新可見項目仍為 11/25；11/23 另有 issue/repository boards public preview、Slack secret scanning 誤報改善與 coverage 格式錯誤提示 | 2026-11-30 Asia/Taipei | [2026 年 11 月 Changelog](https://github.blog/changelog/month/11-2026/) · [11/25 billing 公告](https://github.blog/changelog/2026-11-25-copilot-code-review-billing-will-default-to-the-organization) | 頁面查核未見 11/26–11/30 新條目；平台公告不推論三個 CLI 能力，亦非本專案實測。 |

本次以官方 GitHub Releases API 核對三個正式比較對象與兩個 MCP SDK／protocol；版本均未較 11/28 記錄前進。未執行產品安全矩陣或 benchmark，仍為「待實測」，不填寫 PASS。

## 2026-11-28 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依 GitHub 官方 Releases API（stable = 非 draft、非 prerelease）；公告不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.332 stable | 2026-11-28 Asia/Taipei | [v2.1.332 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.332) · [changelog](https://code.claude.com/docs/en/changelog) | 官方 Releases API 最新非 prerelease；release note 包含 MCP skills beta。未安裝或回歸測試，beta 能力不納入 stable 教學主線。 |
| Gemini CLI | v0.71.1 stable | 2026-11-28 Asia/Taipei | [v0.71.1 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.71.1) · [release channels](https://github.com/google-gemini/gemini-cli/blob/main/docs/changelogs/index.md) | 官方 Releases API 最新非 prerelease；標示為 patch release。未安裝或實測。 |
| Codex CLI | rust-v0.172.0 stable | 2026-11-28 Asia/Taipei | [rust-v0.172.0 release](https://github.com/openai/codex/releases/tag/rust-v0.172.0) · [Releases](https://github.com/openai/codex/releases) | 官方 Releases API 最新非 prerelease；release notes 涉及 TUI、MCP 等功能。未安裝或實測。 |
| MCP Python／TypeScript SDK | 本次未重查最新 SDK tag | 2026-11-28 Asia/Taipei | [Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 本次執行時間有限，沒有以官方 API 驗證 SDK 最新 tag；沿用舊版本結論不安全，標記待查。SDK 版本不代表 client/server 相容性測試。 |
| MCP protocol | 2026-07-28 仍為最新正式 revision | 2026-11-28 Asia/Taipei | [Specification releases](https://github.com/modelcontextprotocol/modelcontextprotocol/releases) · [specification](https://modelcontextprotocol.io/specification/) | 官方 Releases 頁最新正式標籤仍為 2026-07-28；文件變更不直接等同 protocol release。 |
| GitHub Changelog | 本月頁面最新可見更新至 11/25：Copilot code review billing 預設計入 organization；11/24 通知改善；11/23 issue statuses/repository boards public preview、Slack secret scanning false-positive 改善、coverage upload 格式錯誤提示 | 2026-11-28 Asia/Taipei | [2026 年 11 月 Changelog](https://github.blog/changelog/month/11-2026/) | 頁面目前最新項目為 11/25；屬 GitHub 平台公告，不推論三個 CLI 能力，亦非本專案實測。 |

本次完成三個正式比較對象版本與 MCP protocol／GitHub Changelog 查核；MCP SDK 最新 tag 未取得，明確留待下次確認。未執行產品安全矩陣或 benchmark，仍為「待實測」，不填寫 PASS。


> 這份表只記錄需要綁定版本的短期資訊；長期概念請放在主題文章。每次更新工具特定內容時，附官方來源與查證日期。

## 2026-11-21 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依 GitHub 官方 Releases API（stable = 非 draft、非 prerelease）；公告與規格提案不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.330 stable | 2026-11-21 Asia/Taipei | [v2.1.330 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.330) · [changelog](https://code.claude.com/docs/en/changelog) | 官方 Releases API 發布時間 2026-11-20 22:32 UTC；本次確認版本號，未取得並逐項摘要 release body；未安裝或回歸測試。 |
| Gemini CLI | v0.70.0 stable | 2026-11-21 Asia/Taipei | [v0.70.0 release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.70.0) · [release channels](https://github.com/google-gemini/gemini-cli/blob/main/docs/changelogs/index.md) | 官方 Releases API 最新非 prerelease，發布時間 2026-11-19 21:08 UTC；未實測。 |
| Codex CLI | rust-v0.171.0 stable | 2026-11-21 Asia/Taipei | [rust-v0.171.0 release](https://github.com/openai/codex/releases/tag/rust-v0.171.0) · [Releases](https://github.com/openai/codex/releases) | 官方 Releases API 最新非 prerelease，發布時間 2026-11-20 00:44 UTC；未實測。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 仍為各自最新 stable | 2026-11-21 Asia/Taipei | [Python SDK](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 官方 Releases API 最新非 prerelease；SDK 版本不代表 client/server 相容性測試。 |
| MCP protocol | 2026-07-28 仍為最新正式 schema revision | 2026-11-21 Asia/Taipei | [Specification releases](https://github.com/modelcontextprotocol/specification/releases) · [schema history](https://github.com/modelcontextprotocol/modelcontextprotocol/commits/main/schema/) | Releases API 最新正式 revision 仍為 2026-07-28；schema 路徑最近 commit 為 2026-11-18，文件維護活動不可直接等同 protocol release。 |
| GitHub Changelog | 11/20 公告 security advisory permissions GA、可將 advisories 權限授予 custom repository roles；另有 dashboard 收藏 repository、GHES 3.23 RC | 2026-11-21 Asia/Taipei | [2026 年 11 月 Changelog](https://github.blog/changelog/month/11-2026/) · [Security advisory permissions](https://github.blog/changelog/2026-11-20-security-advisory-permissions-are-now-generally-available) | 權限需 custom repository roles 支援的方案；屬 GitHub 平台變更，不推論三個 CLI 能力，也非本專案權限設定或產品實測。 |

本次版本查核以官方 API 與 changelog 來源完成；產品安全矩陣與 benchmark 未執行，維持「待實測」，不填寫 PASS。

## 2026-11-20 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依 GitHub 官方 Releases API（stable = 非 draft、非 prerelease）；公告與規格提案不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.329 stable | 2026-11-20 Asia/Taipei | [v2.1.329 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.329) · [changelog](https://code.claude.com/docs/en/changelog) | Releases API 發布時間 2026-11-19 22:14 UTC。新增 hooks 信任提示、`/tasks` 顯示排程工作、MCP 遠端錯誤訊息等；本專案未安裝或回歸測試。 |
| Gemini CLI | v0.70.0 stable；v0.71.0-preview.0 為 preview | 2026-11-20 Asia/Taipei | [Releases](https://github.com/google-gemini/gemini-cli/releases) · [release channels](https://github.com/google-gemini/gemini-cli/blob/main/docs/changelogs/index.md) | Releases API 最新非 prerelease 為 v0.70.0（2026-11-19 21:08 UTC）；preview 不納入 stable 基準。v0.70.0 包含 Unicode prompt／session preview、worktree resume 與 interrupted placeholder 等變更；未實測。 |
| Codex CLI | rust-v0.171.0 stable；rust-v0.172.0-alpha.2 為 alpha | 2026-11-20 Asia/Taipei | [rust-v0.171.0 release](https://github.com/openai/codex/releases/tag/rust-v0.171.0) · [Releases](https://github.com/openai/codex/releases) | stable 發布時間 2026-11-20 00:44 UTC；新增 GPT-6.2 Sol／Astra model catalog、TUI workspace 預設啟用、remote app-server session 與 MCP status line 等；alpha 僅觀察，未實測。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 仍為各自最新 stable | 2026-11-20 Asia/Taipei | [Python SDK](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 官方 Releases API 最新非 prerelease；SDK 版本不代表 client/server 相容性測試。 |
| MCP protocol | 2026-07-28 仍為最新正式 schema revision；SEP-3415 Events Extension 為 Final extension proposal | 2026-11-20 Asia/Taipei | [Specification releases](https://github.com/modelcontextprotocol/specification/releases) · [SEP-3415 Events Extension](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/seps/3415-events-extension.md) · [schema history](https://github.com/modelcontextprotocol/modelcontextprotocol/commits/main/schema/) | Releases API 仍以 2026-07-28 為最新正式 revision。SEP-3415 定義 poll、stream、webhook 等事件交付模式，但它是 extension-track SEP，不是新的 stable core protocol revision，也不代表任一 client/server 已支援；官方 schema 仍有修正活動，整體文件 repo 最新 commits 不可直接當成 protocol release。 |
| GitHub Changelog | 11/19 更新包含 Pull Request Overview public preview 改進、Azure DevOps Enterprise Live Migrations GA、RHEL 9/10 hosted runner images GA，以及 S3 audit-log OIDC 擴展至 GHE.com | 2026-11-20 Asia/Taipei | [2026 年 11 月 Changelog](https://github.blog/changelog/month/11-2026/) · [PR Overview preview](https://github.blog/changelog/2026-11-19-improvements-on-the-pull-request-overview-in-public-preview) · [Azure DevOps migrations](https://github.blog/changelog/2026-11-19-enterprise-live-migrations-from-azure-devops-generally-available) · [RHEL runners](https://github.blog/changelog/2026-11-19-red-hat-enterprise-linux-runner-images-now-generally-available) · [S3 audit logs](https://github.blog/changelog/2026-11-19-s3-audit-log-streaming-with-openid-connect-expands-to-ghe-com) | 皆為 GitHub 平台公告，不推論 Claude Code、Gemini CLI、Codex CLI 能力，也非本專案實測。 |

本次只更新官方發布與提案狀態；未執行指定版本產品測試。安全矩陣與 benchmark 結果維持「待實測」，不填寫 PASS。

## 2026-11-18 官方資料增量複查

> 查證日期採 Asia/Taipei。版本狀態依 GitHub 官方 Releases API（stable = 非 draft、非 prerelease）；公告只記錄發布資訊，不代表本專案已安裝或完成產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.327 stable | 2026-11-18 Asia/Taipei | [v2.1.327 release](https://github.com/anthropics/claude-code/releases/tag/v2.1.327) · [changelog](https://code.claude.com/docs/en/changelog) | Releases API 發布時間 2026-11-17 23:17 UTC；未在本專案安裝或回歸測試。 |
| Gemini CLI | v0.68.0 stable；v0.69.0-preview.0 為 preview | 2026-11-18 Asia/Taipei | [Releases](https://github.com/google-gemini/gemini-cli/releases) · [release channels](https://github.com/google-gemini/gemini-cli/blob/main/docs/changelogs/index.md) | 依官方 Releases API 判定；preview 不納入 stable 基準，未實測。 |
| Codex CLI | rust-v0.169.1 stable；rust-v0.171.0-alpha.12 為 alpha | 2026-11-18 Asia/Taipei | [Releases](https://github.com/openai/codex/releases) | Releases API 發布時間 2026-11-17 22:21 UTC；alpha 僅觀察，未實測。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 stable | 2026-11-18 Asia/Taipei | [Python SDK](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 官方 API 最新 stable；SDK 版本不代表 client/server 相容性測試。 |
| MCP protocol | 2026-07-28 stable revision | 2026-11-18 Asia/Taipei | [Specification releases](https://github.com/modelcontextprotocol/specification/releases) · [release cycle](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/) | 官方下一版目標為 2027-03-30；這是預定日期，非已發布規格。 |
| GitHub Changelog | 11/17 發布 GPT-6.2 Astra／Sol GA、Copilot Fusion 更新與 Copilot app 支援更新 | 2026-11-18 Asia/Taipei | [2026 年 11 月 Changelog](https://github.blog/changelog/month/11-2026/) | GitHub/Copilot 生態公告，不推論 Claude Code、Gemini CLI、Codex CLI 的能力，也非本專案實測。 |

本次官方資料未提供上述工具在本專案固定任務集上的測試證據；安全矩陣與 benchmark 結果仍維持「待實測」，不填寫 PASS。

## 2026-11-17 官方資料增量複查

> 以官方 GitHub Releases API、GitHub Changelog 與 MCP 官方網站重新核對。以下只記發布狀態與官方公告，不代表本專案已安裝、重現或通過產品行為測試。

| 項目 | 本次查核 | 查證日期 | 官方來源 | 待驗證／解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.326 stable（取代 11/15 記錄的 v2.1.325） | 2026-11-17 Asia/Taipei | [v2.1.326 release notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.326) · [Claude Code changelog](https://code.claude.com/docs/en/changelog) | 官方 release 發布時間 2026-11-16 22:11 UTC。此版涵蓋 Bash／sandbox 權限檢查、MCP、worktree 與背景任務等多項修正；需在指定版本重做對應安全與功能測試，不能把 release note 當測試 PASS。 |
| Gemini CLI | v0.68.0 仍是最新 stable；v0.69.0-preview.0 仍為 preview | 2026-11-17 Asia/Taipei | [Gemini CLI releases](https://github.com/google-gemini/gemini-cli/releases) · [release channels](https://github.com/google-gemini/gemini-cli/blob/main/docs/changelogs/index.md) | 依官方 Releases API 最新非 prerelease 判定；preview 不納入 stable 基準，未安裝／實測。 |
| Codex CLI | rust-v0.169.0 仍是最新 stable | 2026-11-17 Asia/Taipei | [Codex releases](https://github.com/openai/codex/releases) | 依官方 Releases API 最新非 prerelease 判定；未在本專案安裝／實測。 |
| MCP Python／TypeScript SDK | v2.3.0／v2.4.0 仍是各自最新 stable | 2026-11-17 Asia/Taipei | [Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases) · [TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases) | SDK 發布版本不等於 client／server 相容性測試。 |
| MCP protocol | 2026-07-28 仍是最新正式規格；官方 11/11 release-cycle 公告將下一版目標訂為 2027-03-30 | 2026-11-17 Asia/Taipei | [Specification releases](https://github.com/modelcontextprotocol/specification/releases) · [MCP blog：predictable release cycle](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/) | 下一版日期是官方目標，不是已發布 stable；release planning 改為每年 3 月與 9 月最後一個星期二。 |
| GitHub Changelog | 11/16 更新：Copilot weekly release、Copilot model retirement、AI Scan bulk start、Enterprise Cloud budget 上限提高至 40,000、iPhone Duo 支援 | 2026-11-17 Asia/Taipei | [2026 年 11 月 Changelog](https://github.blog/changelog/month/11-2026/) · [Copilot weekly releases — Nov 9](https://github.blog/changelog/2026-11-16-github-copilot-weekly-releases-november-9/) · [模型下架公告](https://github.blog/changelog/2026-11-16-github-copilot-models-deprecated-on-november-16-2026/) | Weekly release：Copilot app GHES repository 支援為 GA、MCP re-auth 可在對話中續接；VS Code Compare Models／Inbox／extension management 為 experimental，chat windows 為 preview。這些是 GitHub／Copilot 生態更新，不推論第一批三個 CLI 的能力或本專案已啟用。 |

### Claude Code v2.1.326 回歸測試關注點

官方 release notes 特別列出 Bash 刪除／覆寫命令辨識、macOS／Linux／WSL sandbox protections、PreToolUse hook denial telemetry、MCP tool／task 行為，以及 worktree 下 git 命令限制等變更。`AI-CODING-SECURITY.md` 的安全矩陣與相關案例仍為「待實測」；尚未對 v2.1.326 執行產品測試，不得填寫 PASS。

## 2026-11-15 官方資料複查

> 以下為官方發布與版本狀態複查；不代表本專案已安裝或完成產品行為實測。GitHub Releases API 顯示時間為 UTC；查證日期採 Asia/Taipei。Preview／alpha 僅列觀察，不納入 stable 基準。

| 項目 | 官方狀態 | 查證日期 | 官方來源 | 解讀邊界 |
|---|---|---|---|---|
| Claude Code | v2.1.325 stable | 2026-11-15 Asia/Taipei | [Claude Code releases](https://github.com/anthropics/claude-code/releases) · [Claude Code changelog](https://code.claude.com/docs/en/changelog) | GitHub 官方 Releases API 最新非 prerelease：v2.1.325，發布於 2026-11-13 20:40 UTC。未在本專案實測。 |
| Gemini CLI | v0.68.0 stable；v0.69.0-preview.0 觀察 | 2026-11-13 Asia/Taipei | [Releases](https://github.com/google-gemini/gemini-cli/releases) · [Release channels](https://github.com/google-gemini/gemini-cli/blob/main/docs/changelogs/index.md) | v0.68.0 為官方 Releases API 最新非 prerelease（2026-11-10）；preview 不納入 stable 基準。未安裝或重測。 |
| Codex CLI | rust-v0.169.0 stable | 2026-11-15 Asia/Taipei | [Codex releases](https://github.com/openai/codex/releases) | GitHub 官方 Releases API 最新非 prerelease：rust-v0.169.0，發布於 2026-11-13 08:37 UTC。未在本專案安裝／實測。 |
| MCP Python SDK | v2.3.0 latest stable | 2026-11-13 Asia/Taipei | [Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases) | 官方 Releases API 最新非 prerelease 仍為 v2.3.0（2026-10-02）；SDK 版本不等於相容性測試。 |
| MCP TypeScript SDK | v2.4.0 latest stable | 2026-11-13 Asia/Taipei | [TypeScript SDK releases](https://github.com/modelcontextprotocol/typescript-sdk/releases) | 官方 Releases API 最新非 prerelease 仍為 v2.4.0（2026-10-23）；未在本專案執行 SDK 測試。 |
| MCP protocol | 2026-07-28 stable revision | 2026-11-13 Asia/Taipei | [Specification releases](https://github.com/modelcontextprotocol/specification/releases) · [Specification repository](https://github.com/modelcontextprotocol/specification) · [MCP blog](https://blog.modelcontextprotocol.io/) | 官方 Releases API 最新正式 revision 仍為 2026-07-28。官方 11/10 檔案上下載擴充仍屬早期探索，11/11 公告更新下一輪規格發布治理；兩者均非新 stable protocol。 |
| GitHub Changelog | 最新核查可見 2026-11-11 更新 | 2026-11-15 Asia/Taipei | [Issue types and fields for personal accounts](https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts/) · [Enterprise Copilot seat management](https://github.blog/changelog/2026-11-10-github-app-support-for-enterprise-copilot-seat-management/) · [Gemini 4 Carbon](https://github.blog/changelog/2026-11-10-gemini-4-carbon-in-github-copilot/) | Issue types/fields 可供個人帳戶使用；GitHub App 可支援 Enterprise Copilot seat 管理；Gemini 4 Carbon 為 Copilot GA。這些是 GitHub 平台／Copilot 產品更新，不推論三個正式比較 CLI 的能力，亦未在本專案實測。 |

## 第一批正式比較對象

| 工具 | Stable／版本 | 查證日期 | 官方來源 | 穩定度與限制 |
|---|---|---|---|---|
| Claude Code | v2.1.325 stable | 2026-11-15 Asia/Taipei | [Anthropic releases](https://github.com/anthropics/claude-code/releases) · [Claude Code changelog](https://code.claude.com/docs/en/changelog) | GitHub 官方 Releases API 最新非 prerelease，發布於 2026-11-13 20:40 UTC；未在本專案實測 |
| Gemini CLI | v0.68.0 stable；v0.69.0-preview.0 另列觀察 | 2026-11-13 Asia/Taipei | [Gemini v0.68.0](https://github.com/google-gemini/gemini-cli/releases/tag/v0.68.0) · [release channels](https://github.com/google-gemini/gemini-cli/blob/main/docs/changelogs/index.md) | v0.68.0 為官方 Releases API 最新非 prerelease（2026-11-10）；preview／nightly 不納入穩定教學基準；未重做 workflow 實測 |
| Codex CLI | rust-v0.169.0 stable | 2026-11-15 Asia/Taipei | [Codex releases](https://github.com/openai/codex/releases) | GitHub 官方 Releases API 最新非 prerelease，發布於 2026-11-13 08:37 UTC；未重做 workflow 實測 |

## 每次更新必記錄

- 查證日期與時區
- 工具版本、模型名稱與 provider
- 作業系統、sandbox／permission 設定
- 官方 release URL 或原始 commit
- 影響的 workflow、flag、API 或安全行為
- 是否 stable、preview、nightly 或 alpha
- 重新執行哪些 benchmark 與測試
- 下一次檢查條件

## 編輯規則

1. Release note 只能證明該版本的變更，不代表所有工具的共通能力。
2. preview／nightly／alpha 必須明確標示，不得放進穩定安裝主線。
3. 價格、方案、額度與 CLI 使用資格需另外記錄地區與方案前提。
4. 版本變更若影響權限、sandbox、背景任務或 MCP，必須同步檢查 Security、Validation 與 Agent Workflow 文件。

## 外部生態觀察（不納入第一批穩定比較基準）

| 項目 | 狀態 | 查證日期 | 官方來源 | 解讀邊界 |
|---|---|---|---|---|
| GitHub Copilot Business／Enterprise GA features 預設政策 | 2026-10-22 至 2026-10-26 漸進 rollout | 2026-10-24 Asia/Taipei | [GitHub Changelog 2026-10-22](https://github.blog/changelog/2026-10-22-global-default-for-copilot-features-generally-available/) · [2026-09-24 原始公告](https://github.blog/changelog/2026-09-24-default-enablement-of-copilot-features-for-copilot-business-and-enterprise/) | Copilot Business／Enterprise 的 global default policy 正漸進套用至未設定的 eligible GA features／client capabilities，包含「MCP servers in Copilot」；官方 rollout 預計 10/26 前完成，實際生效時間因組織而異。明確設定保留、preview 仍 opt-in。這是企業管理政策，不代表本 repository 或任何 CLI 已啟用、相容或完成實測 |
| GitHub Agent Plugins 1.0 | generally available | 2026-08-29 Asia/Taipei | [GitHub Changelog 2026-08-12](https://github.blog/changelog/2026-08-12-agent-plugins-1-0-in-vs-code-copilot-cli-and-the-copilot-app/) | 開放標準可將 skills 與 MCP server 打包，並由相容 client 共用；本專案尚未對 VS Code、Copilot CLI 或 Copilot app 做安裝／相容性實測，不列入 Claude Code、Gemini CLI、Codex CLI 的正式比較結論 |
| GitHub Copilot code review 的 Agent skills／MCP | generally available | 2026-10-02 Asia/Taipei | [GitHub Changelog 2026-07-29](https://github.blog/changelog/2026-07-29-copilot-code-review-agent-skills-and-mcp-now-generally-available/) | 官方說明包含唯讀 MCP tool calls、repository／organization skills 與 attribution；這是 GitHub Copilot code review 的產品能力，不可直接推論其他 client 具備相同行為；本次以官方 Changelog 重查，未在本專案實測 |
| GitHub Copilot in Slack | public preview | 2026-08-29 Asia/Taipei | [GitHub Changelog 2026-08-21](https://github.blog/changelog/2026-08-21-the-new-github-copilot-experience-in-slack/) | 可從 Slack 對話啟動、導向與接續 Copilot agent session；限 Copilot Business／Enterprise 且需管理員啟用 cloud agent policy，未納入第一批 CLI 正式比較，也未在本專案實測 |
| GitHub Copilot app Customize tab | generally available | 2026-08-31 Asia/Taipei | [GitHub Changelog 2026-08-25](https://github.blog/changelog/2026-08-25-github-copilot-app-customize-tab-is-generally-available) | Copilot app 可集中探索 MCP servers、plugins、skills 與 canvases；這是 Copilot app 的產品能力，未納入第一批 CLI 正式比較，也未在本專案實測 |
| GitHub Copilot content exclusions in app／CLI | generally available | 2026-09-08 Asia/Taipei | [GitHub Changelog 2026-09-02](https://github.blog/changelog/2026-09-02-content-exclusions-generally-available-in-copilot-app-and-cli) | 官方公告為 Copilot app 與 CLI 的 content exclusions GA；未在本專案對方案、組織政策或實際排除效果做測試，不納入第一批 CLI 正式比較結論 |
| GitHub Copilot selected model deprecations | deprecated 2026-10-02 | 2026-10-03 Asia/Taipei | [GitHub Changelog 2026-10-02](https://github.blog/changelog/2026-10-02-selected-models-in-github-copilot-deprecated) | 官方已確認 Gemini 3.5 Flash、Gemini 3.6 Flash、Kimi K2.7 Code、Claude Opus 4.7 在 GitHub Copilot 全部體驗淘汰，並提供替代模型；這是 GitHub Copilot 產品生命週期資訊，不推論 Claude Code、Gemini CLI 或 Codex CLI 的模型可用性 |
| GitHub Copilot computer use | public preview；macOS／Windows | 2026-10-03 Asia/Taipei | [GitHub Changelog 2026-10-01](https://github.blog/changelog/2026-10-01-github-copilot-can-now-interact-with-desktop-apps) | Copilot CLI 與 Copilot app 可操作桌面應用程式；需使用者核准，macOS 需 Accessibility／Screen Recording 權限，組織政策可停用；未在本專案實測，不納入第一批 CLI 正式比較結論 |
| GitHub App installation tokens | generally available | 2026-10-05 Asia/Taipei | [GitHub Changelog 2026-10-02](https://github.blog/changelog/2026-10-02-stateless-github-app-installation-tokens-rolled-out) | GitHub App installation token API 已推出 stateless token；這是 GitHub API／App authentication 的平台能力，未在本專案實測，不推論其他 agent client 的 credential 行為 |
| GitHub Copilot code review API／effort | generally available | 2026-10-05 Asia/Taipei | [GitHub Changelog 2026-10-02](https://github.blog/changelog/2026-10-02-copilot-code-review-api-support-and-new-default-effort-level) | 可透過 REST／GraphQL API 請求 Copilot code review，並為每次請求設定 effort；Balanced 成為預設 effort。這是 GitHub Copilot code review 的產品能力，未在本專案實測，不納入第一批 CLI 正式比較結論 |
| GitHub Enterprise Server 3.22 | generally available；Copilot CLI with GHES 為 technical preview | 2026-09-14 Asia/Taipei | [GitHub Changelog 2026-09-08](https://github.blog/changelog/2026-09-08-github-enterprise-server-3-22-is-now-generally-available) · [GHES 3.22 release notes](https://docs.github.com/enterprise-server@3.22/admin/release-notes) | GHES 3.22 已 GA；離線／air-gapped 環境的 Copilot CLI 整合仍是 technical preview，不納入穩定 CLI 比較結論 |
| GitHub Copilot managed agent permissions | generally available | 2026-09-15 Asia/Taipei | [GitHub Changelog 2026-09-09](https://github.blog/changelog/2026-09-09-enterprise-managed-permissions-for-github-copilot-agent-operations) | Enterprise／Business 管理員可集中控制 agent 的 shell、檔案讀寫與 network domain 操作為阻擋、需核准或免提示；官方公告涵蓋 Copilot app、Copilot CLI 與 VS Code Agent Host，未在本專案實測，不推論其他 client 的 permission 行為 |
| GitHub Copilot auto model selection cost／quality controls | generally available | 2026-09-15 Asia/Taipei | [GitHub Changelog 2026-09-14](https://github.blog/changelog/2026-09-14-configure-cost-and-quality-in-copilot-auto-model-selection) | 可調整 Copilot auto model selection 的 cost／quality 偏好；這是 GitHub Copilot 產品能力，未在本專案實測，不推論其他 client 的模型路由或品質行為 |
| GitHub Copilot weekly releases — September 14 | release；2026-09-18 公告 | 2026-09-19 Asia/Taipei | [GitHub Changelog 2026-09-18](https://github.blog/changelog/2026-09-18-github-copilot-weekly-releases-september-14) | 官方週報涵蓋 auto model selection 的 cost／quality／response-time tiers、code review 更新、Sentry canvas、VS Code Agent Host／Dev Containers 與 PR workflow；未在本專案實測，不納入第一批 CLI 正式比較結論 |
| GitHub Copilot agentic CLI customization metrics | generally available | 2026-09-19 Asia/Taipei | [GitHub Changelog 2026-09-17](https://github.blog/changelog/2026-09-17-agentic-cli-customizations-now-in-the-usage-metrics-api) | Enterprise／organization usage metrics 新增 skills、custom agents、MCP、slash commands 與 plugins 的 top-five activity 及 distinct-use 欄位；customer-defined 名稱會聚合為 `other`，未在本專案實測，不推論其他 CLI 的 telemetry 行為 |
| GitHub Actions workflow execution protections | generally available | 2026-09-19 Asia/Taipei | [GitHub Changelog 2026-09-17](https://github.blog/changelog/2026-09-17-workflow-execution-protections-in-github-actions-generally-available) | 可按 actor、event 與 workflow file 設定 allowlist，並以 evaluate mode／Insights／REST API 先觀察；公開 repository 的 `pull_request_target` 預設保護預計 2026-11-02 強制執行，需檢查現有 workflow，不把公告當成已完成本專案安全驗證 |
| GitHub MCP Server secret scanning | public preview | 2026-09-19 Asia/Taipei | [GitHub Changelog 2026-03-17](https://github.blog/changelog/2026-03-17-secret-scanning-in-ai-coding-agents-via-the-github-mcp-server) | GitHub MCP Server 可在 commit／PR 前由相容 agent 觸發 secret scanning；需啟用 Secret Protection。這是 GitHub MCP Server 的 preview 能力，未在本專案實測，不能推論其他 MCP client 或 repository 都可用 |
| GitHub Copilot weekly releases — September 21 | release；2026-09-25 公告 | 2026-09-26 Asia/Taipei | [GitHub Changelog 2026-09-25](https://github.blog/changelog/2026-09-25-github-copilot-weekly-releases-september-21) | 官方週報列出 Copilot 新模型、Copilot app local sandboxing（public preview）、OpenTelemetry、Slack／Teams 工作流與 JetBrains／VS Code 更新；未在本專案實測，不納入第一批 CLI 正式比較結論 |
| GPT-6.1 Sol in GitHub Copilot | generally available；逐步 rollout | 2026-09-30 Asia/Taipei | [GitHub Changelog 2026-09-29](https://github.blog/changelog/2026-09-29-gpt-6-1-sol-in-github-copilot) | GitHub Copilot 的產品／模型可用性資訊；官方列出 Pro+、Max、Business、Enterprise 與多個 client surface，但 rollout 可能尚未完成，且採 provider list pricing usage-based billing；未在本專案實測，不納入第一批 CLI 正式比較結論 |
| Claude Sonnet 5.5 in GitHub Copilot | generally available；逐步 rollout | 2026-09-30 Asia/Taipei | [GitHub Changelog 2026-09-28](https://github.blog/changelog/2026-09-28-claude-sonnet-5-5-in-github-copilot) | GitHub Copilot 的產品／模型可用性資訊；官方列出 Pro、Pro+、Max、Business、Enterprise 與多個 client surface，但 rollout 可能尚未完成；未在本專案實測，不納入第一批 CLI 正式比較結論 |
| GitHub Copilot in Slack／Microsoft Teams updates | public preview；Business／Enterprise | 2026-09-26 Asia/Taipei | [GitHub Changelog 2026-09-25](https://github.blog/changelog/2026-09-25-updates-to-github-copilot-for-slack-and-microsoft-teams) | 支援更多 Slack／Teams conversation context、切換模型、相似 issue 檢查與長任務可靠性改善；部分能力逐步 rollout，需管理員政策與既有 entitlement，未在本專案實測 |
| GitHub Copilot usage metrics IDE attribution fix | rollout；VS Code 1.139.0+ 已可用 | 2026-10-07 Asia/Taipei | [GitHub Changelog 2026-10-06](https://github.blog/changelog/2026-10-06-update-your-ide-to-restore-agent-activity-in-copilot-usage-metrics/) | Copilot SDK agent session 的 IDE attribution 修正已在 VS Code 1.139.0+ 可用，其餘 IDE 預計後續 rollout；舊資料不會回填，受影響版本的 metrics 可能低估 agent activity；這是 telemetry／報表行為，未在本專案實測 |
| GitHub Copilot weekly releases — October 5 | release；2026-10-09 公告 | 2026-10-11 Asia/Taipei | [GitHub Changelog 2026-10-09](https://github.blog/changelog/2026-10-09-github-copilot-weekly-releases-october-5) | 官方週報涵蓋 Claude Haiku 5.5、Copilot CLI `/model` 發現本機 Ollama 模型、Copilot CLI／app／VS Code Agent Host 的 local sandboxing GA，以及 VS Code 1.141 agent sessions／worktree cleanup；未在本專案實測，不納入第一批 CLI 正式比較結論 |
| GitHub Copilot in Teams | generally available／逐步 rollout | 2026-10-26 Asia/Taipei | [GitHub Changelog 2026-10-23](https://github.blog/changelog/2026-10-23-turn-notifications-into-code-with-github-copilot-in-teams/) | GitHub app for Teams 將 repository 通知與 Copilot 結合，可由 Teams 對話處理 issue 並啟動工作流程；屬 GitHub Copilot／Teams 整合，不代表三個正式比較 CLI 有相同能力。本專案未實測 |
| Copilot usage metrics API 擴充工具來源 | rollout／功能更新 | 2026-10-26 Asia/Taipei | [GitHub Changelog 2026-10-23](https://github.blog/changelog/2026-10-23-usage-metrics-api-adds-usage-from-tools-like-opencode/) | Usage metrics API 納入 OpenCode 等更多使用 Copilot 的工具模型用量；這是企業遙測涵蓋面變更，不表示所有工具皆已計入或適用所有方案。本專案未實測 |

| GitHub Copilot local sandboxing | generally available | 2026-10-08 Asia/Taipei | [GitHub Changelog 2026-10-07](https://github.blog/changelog/2026-10-07-local-sandboxing-for-github-copilot-now-generally-available) | GitHub Copilot CLI、Copilot app 與 VS Code Agent Host 的 local sandboxing 已 GA；這是 GitHub Copilot 特定 surface 的能力，未在本專案實測，不推論第一批三個 CLI 的 sandbox 行為 |
| GitHub Copilot local model discovery | public preview；Copilot CLI 1.0.94-0 起 | 2026-10-08 Asia/Taipei | [GitHub Changelog 2026-10-07](https://github.blog/changelog/2026-10-07-discover-local-models-in-github-copilot-cli) | `/model` 可發現執行中的 Ollama 模型，但不會自動安裝 runtime／下載模型；local model 不等於 offline mode，remote provider 仍可能接收 prompt 與 code context；未在本專案實測 |
| Claude Haiku 5.5 in GitHub Copilot | generally available；逐步 rollout | 2026-10-08 Asia/Taipei | [GitHub Changelog 2026-10-07](https://github.blog/changelog/2026-10-07-claude-haiku-5-5-in-github-copilot) | GitHub Copilot 的模型可用性資訊；未在本專案實測，不推論 Claude Code 或其他 client 的模型可用性 |
| GitHub stacked pull requests | generally available | 2026-10-07 Asia/Taipei | [GitHub Changelog 2026-10-06](https://github.blog/changelog/2026-10-06-stacked-pull-requests-generally-available/) | GitHub.com 全方案 GA；`gh stack` extension 支援 Git worktree，且 stack 進 merge queue 時維持為單一 merge group；Enterprise Server 尚待後續版本；未在本專案實測 |
| GitHub AI Scan enablement status | generally available | 2026-10-07 Asia/Taipei | [GitHub Changelog 2026-10-06](https://github.blog/changelog/2026-10-06-code-scanning-ai-scan-enablement-status-in-security-overview/) | 組織／企業 security overview 可查看 AI Scan for pull requests 的 enabled／not enabled 覆蓋狀態並匯出 CSV；這是 GitHub 安全治理可見性，不等於本專案已啟用或完成掃描實測 |
| MCP Protocol | 2026-07-28 stable revision；Python SDK v2.3.0、TypeScript SDK v2.4.0 | 2026-10-24 Asia/Taipei | [MCP 2026-07-28 specification](https://modelcontextprotocol.io/specification/2026-07-28) · [specification changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog) · [Python SDK v2.3.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.3.0) · [TypeScript SDK v2.4.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.4.0) | 官方規格 revision 與 SDK 發布分開追蹤。TypeScript SDK v2.4.0 release note 標示 skills-over-MCP 為 experimental，並含 2026-07-28 `x-mcp-header` 數值參數驗證及 `outputSchema` structuredContent 讀取行為變更；本專案未執行 SDK 相容性測試，不將 release 當成 client／server 採用證明 |
