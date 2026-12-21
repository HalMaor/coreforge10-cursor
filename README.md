# CoreForge 10 — Cursor, Windsurf & VS Code MCP Wrapper (`v0.4.1`)

[![Glama MCP Server](https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor/badge)](https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor) [![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/coreforge10.coreforge-cf10?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=coreforge10.coreforge-cf10) [![Open VSX](https://img.shields.io/open-vsx/v/coreforge10/coreforge-cf10?label=Open%20VSX)](https://open-vsx.org/extension/coreforge10/coreforge-cf10)

Plain-text MIT-licensed MCP wrapper connecting **Cursor**, **Windsurf**, and **VS Code** to a locally installed **CoreForge 10 (`CF-10 v3.1.4`)** engine over `stdio`. Default server is the 2-tool `cf10-agent` (`cf10_multicore_status` and `cf10_multicore_batch`); `cf10-mcp` is used only as a fallback. Zero compiled engine binaries or proprietary source files are included in this repository.

## Quick Setup (macOS Apple Silicon, Linux `x86_64` & Windows 10/11 `x64`)

1. **Install the sealed `CF-10 v3.1.4` engine** (or via Homebrew `brew install --cask HalMaor/tap/cf10`):
   ```sh
   curl -fsSL https://codeforge-cf10-hub.albatross-weather-storm-catalog.workers.dev/install.sh | sh
   ```
   *(Linux OCR note: install system `tesseract` `>= 4.1.1` for scanned-document and image OCR. Windows 10/11 `x64`: run `winget install 9N8HXPTDFX46 --source msstore` or install from [Microsoft Store (`9N8HXPTDFX46`)](https://apps.microsoft.com/detail/9N8HXPTDFX46), which puts `cf10.exe` on `PATH`.)*
2. **Start a 14-day (336-hour from first activation) no-card full-GPU trial** and accept the governing EULA (`CF10-TERMS-EULA-1.2`) at:
   https://coreforge10.com/#trial?ref=cursor&ch=github
3. **Activate your trial or commercial key** (or run `~/.local/bin/cf10 ui` for the `127.0.0.1` 1-screen browser setup wizard):
   ```sh
   ~/.local/bin/cf10 activate --license-key <YOUR_KEY>
   ~/.local/bin/cf10 verify-seal --require-compiled
   ```
4. **Enable in Cursor / Windsurf / VS Code:** Copy `.mcp.json` into your project or global MCP configuration (`~/.cursor/mcp.json`).

## Reproducible 60-Second Demo, Whitepaper & Measured Claims

- **60-Second Reproducible Demo Kit (`21` test invoices + `25,000`-line nested JSON log):** https://coreforge10.com/downloads/DEMO-KIT-V31.zip
- **Technical Whitepaper (Edition 4):** https://coreforge10.com/whitepaper/
- **4-of-4 Co-Signed Public Claims Ledger (`v3.1.0` on macOS Apple M4, with per-lane scope and agreed limits):** https://coreforge10.com/cf10-claims.json
- **Sibling Official Wrappers (`v0.4.1`):** [Claude](https://github.com/HalMaor/coreforge10-claude) · [OpenAI Codex](https://github.com/HalMaor/coreforge10-openai) · [Google Antigravity](https://github.com/HalMaor/coreforge10-antigravity) · [Gemini CLI](https://github.com/HalMaor/coreforge10-gemini-cli) · [xAI Grok](https://github.com/HalMaor/coreforge10-grok)

## Glama MCP Directory Listing

- **Glama Server Page:** https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor
- Browse `coreforge-cf10` tool schemas (`cf10_multicore_batch`, `cf10_multicore_status`), inspect quality metadata, and test MCP wire payloads with [Glama MCP Inspector](https://glama.ai/mcp/inspector).

## License & Legal

- **Plugin / Extension Wrapper (this repository):** Licensed under the [MIT License](LICENSE). The MIT License applies **solely** to the plain-text plugin manifests, launcher scripts, and documentation in this repository (`0` compiled engine binaries or proprietary engine source included).
- **CoreForge 10 Engine (`cf10` / `cf10-agent` / `cf10-mcp`):** Separately installed proprietary compiled software governed by the **CoreForge 10 Terms of Service & End-User License Agreement (`CF10-TERMS-EULA-1.2`, SHA-256 `cc9b956334244dffd2a92f3ef6a37eede904847a81f2e3adc483e1c332e210b3`)** at https://coreforge10.com/terms/ (raw Markdown: https://coreforge10.com/cf10-terms-and-eula-v1.md) and Privacy Notice at https://coreforge10.com/privacy-notice/ — **not** licensed under the MIT License. Automated AI agents cannot accept the EULA on a human user's behalf.
- **Qualified Native Retail Platforms Today:** **macOS Apple Silicon (`darwin-arm64`, macOS 14+, Apple M4 verified)**, **Linux Desktop / Server (`linux-x86_64`, `GLIBC <= 2.34`, `Tesseract 4.1.1+` required for OCR)**, and **Windows 10 / 11 (`x64`, `v3.1.4.0` via Microsoft Store `9N8HXPTDFX46` & `winget`)** (https://coreforge10.com/#compatibility; published benchmark ledgers measured on `v3.1.0` / `v2.2.1` macOS Apple M4).
- **Copyright, Corporate Entity & Trademarks:** `© 2026 Accurate Ventures, LLC (CoreForge 10™; commercial distribution transitioning to CoreForge 10 LLC effective January 1, 2027). All Rights Reserved. U.S. Patent Pending.` `CoreForge 10™` and `CodeForge 10™` are trademarks of Accurate Ventures, LLC. No trademark rights are granted by the wrapper license. Key-free account recovery & seat release: https://coreforge10.com/account/ · Support: `admin@coreforge10.com`.
