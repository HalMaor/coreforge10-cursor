# CoreForge 10 — Cursor, Windsurf & VS Code MCP Wrapper (`v0.5.0`)

[![Glama MCP Server](https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor/badge)](https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor) [![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/coreforge10.coreforge-cf10?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=coreforge10.coreforge-cf10) [![Open VSX](https://img.shields.io/open-vsx/v/coreforge10/coreforge-cf10?label=Open%20VSX)](https://open-vsx.org/extension/coreforge10/coreforge-cf10)

CoreForge 10 connects your editor to the local CF10 CPU/GPU engine over stdio. The wrapper includes a small offline setup bridge. When the engine is missing, its MCP tools explain how to install it. The engine is distributed separately.

## Set up CoreForge 10

- **VS Code Marketplace and Open VSX:** Open the editor after installing or receiving the update. Select **Install & Activate Free Trial** or **Activate Free Trial** when prompted. You can also run **CoreForge 10: Install Engine & Activate Free 14-Day Trial** from the Command Palette. The action runs in a visible terminal and setup proceeds with your approval.
- **Cursor desktop plugin:** Install the plugin through your editor or load the complete plugin folder. Node.js 18 or later must be available to the editor for the local MCP process. The supplied configuration resolves the server under the installed plugin. If you set up MCP manually, use the full path to the installed `server/cf10-mcp-bridge.js`. [Cursor configuration](https://cursor.com/guides/coding-agent-mcp)
- **Editors without automatic MCP discovery:** Run **CoreForge 10: Copy Local MCP Configuration** in an editor that supports the extension. Merge the copied `coreforge-cf10` entry into the editor's MCP settings. Use Node.js 18 or later for a manually registered server. Keep a single CoreForge server entry active.

If needed, install the sealed engine yourself:

```sh
curl -fsSL https://codeforge-cf10-hub.albatross-weather-storm-catalog.workers.dev/install.sh | sh
```

On Windows x64, use `winget install 9N8HXPTDFX46 --source msstore` or the [Microsoft Store](https://apps.microsoft.com/detail/9N8HXPTDFX46). Linux scanned-document OCR needs system Tesseract 4.1.1 or later.

Run `cf10 ui` on your desktop. On an engine that supports built-in trial activation (3.1.5 or later), enter your email, review and accept the EULA, and activate the free 14-day trial there or use `cf10 trial` from an interactive terminal. On earlier builds, [start your trial on the website](https://coreforge10.com/#trial) and paste the key into `cf10 ui`. An already active lease skips trial setup. After installing or activating, call `cf10_multicore_status` again.

The wrapper does not download an engine or accept the terms on your behalf on startup. Updates depend on your editor and its update settings. A GitHub clone or a previously downloaded MCP bundle can be updated by obtaining the new release from its source.

## Reproducible 60-Second Demo, Whitepaper & Measured Claims

- **60-Second Reproducible Demo Kit (`21` test invoices + `25,000`-line nested JSON log):** https://coreforge10.com/downloads/DEMO-KIT-V31.zip
- **Technical Whitepaper (Edition 4):** https://coreforge10.com/whitepaper/
- **4-of-4 Co-Signed Public Claims Ledger (`v3.1.0` on macOS Apple M4, with per-lane scope and agreed limits):** https://coreforge10.com/cf10-claims.json
- **Sibling Official Wrappers:** [Claude](https://github.com/HalMaor/coreforge10-claude) · [OpenAI Codex](https://github.com/HalMaor/coreforge10-openai) · [Google Antigravity](https://github.com/HalMaor/coreforge10-antigravity) · [Gemini CLI](https://github.com/HalMaor/coreforge10-gemini-cli) · [xAI Grok](https://github.com/HalMaor/coreforge10-grok)

## Glama MCP Directory Listing

- **Glama Server Page:** https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor
- Browse `coreforge-cf10` tool schemas (`cf10_multicore_batch`, `cf10_multicore_status`), inspect quality metadata, and test MCP wire payloads with [Glama MCP Inspector](https://glama.ai/mcp/inspector).

## License & Legal

- **Plugin / Extension Wrapper (this repository):** Licensed under the [MIT License](LICENSE). The MIT License applies **solely** to the plain-text plugin manifests, launcher scripts, extension JavaScript, and documentation in this repository (`0` compiled engine binaries or proprietary engine source included).
- **CoreForge 10 Engine (`cf10` / `cf10-agent` / `cf10-mcp`):** Separately installed proprietary compiled software governed by the **CoreForge 10 Terms of Service & End-User License Agreement (`CF10-TERMS-EULA-1.2`, SHA-256 `cc9b956334244dffd2a92f3ef6a37eede904847a81f2e3adc483e1c332e210b3`)** at https://coreforge10.com/terms/ (raw Markdown: https://coreforge10.com/cf10-terms-and-eula-v1.md) and Privacy Notice at https://coreforge10.com/privacy-notice/ — **not** licensed under the MIT License. Automated AI agents cannot accept the EULA on a human user's behalf.
- **Qualified Native Retail Platforms Today:** **macOS Apple Silicon (`darwin-arm64`, macOS 14+, Apple M4 verified)**, **Linux Desktop / Server (`linux-x86_64`, `GLIBC <= 2.34`, `Tesseract 4.1.1+` required for OCR)**, and **Windows 10 / 11 (`x64`, `v3.1.4.0` via Microsoft Store `9N8HXPTDFX46` & `winget`)** (https://coreforge10.com/#compatibility; published benchmark ledgers measured on `v3.1.0` / `v2.2.1` macOS Apple M4).
- **Copyright, Corporate Entity & Trademarks:** `© 2026 Accurate Ventures, LLC (CoreForge 10™; commercial distribution transitioning to CoreForge 10 LLC effective January 1, 2027). All Rights Reserved. U.S. Patent Pending.` `CoreForge 10™` and `CodeForge 10™` are trademarks of Accurate Ventures, LLC. No trademark rights are granted by the wrapper license. Key-free account recovery & seat release: https://coreforge10.com/account/ · Support: `admin@coreforge10.com`.
