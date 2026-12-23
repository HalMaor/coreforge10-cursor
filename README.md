# CoreForge 10 — Cursor, Windsurf & VS Code MCP Wrapper (`v0.5.1`)

[![Glama MCP Server](https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor/badge)](https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor) [![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/coreforge10.coreforge-cf10?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=coreforge10.coreforge-cf10) [![Open VSX](https://img.shields.io/open-vsx/v/coreforge10/coreforge-cf10?label=Open%20VSX)](https://open-vsx.org/extension/coreforge10/coreforge-cf10)

> **Companion Local Engine & Free 14-Day Full-GPU Trial (No Payment Card Required)**
> This MIT repository/extension is the lightweight, zero-network local **MCP connector** (`0` bundled engine binaries, `0` automatic downloads on startup). Net tangible multi-core CPU SIMD + hardware GPU acceleration and context-token savings are unlocked by pairing it with the **companion local CoreForge 10 engine (`cf10`)**:
> - **macOS (Apple Silicon) & Linux (`x86_64`):** `curl -fsSL https://codeforge-cf10-hub.albatross-weather-storm-catalog.workers.dev/install.sh | sh && ~/.local/bin/cf10 ui` *(or `brew install --cask HalMaor/tap/cf10 && cf10 ui` on macOS)*
> - **Windows 10 / 11 (`x64`):** `winget install 9N8HXPTDFX46 --source msstore` then run `cf10 ui`
> - **In-Editor Companion Dashboard & Agent Workload Guide (`v0.5.1`):** Click **`⚡ CF-10: Free 14d Setup`** in the editor status bar or run **CoreForge 10: Open Companion Dashboard & Agent Workload Guide** from the Command Palette. Full agent capability guide: **[AGENTS-GUIDE.md](AGENTS-GUIDE.md)**.

## What CoreForge 10 Excels At (Zero-Forensics Guide for Users & AI Agents)

Your AI coding agent never needs to guess when to call `cf10_multicore_batch` vs. native editor tools:

- **Documents, Office & Scanned PDFs (`2+` files or `8+` pages):** Local multi-core extraction & invoice/table reconciliation (`structured_doc_extract`).
- **Screenshots & Vision OCR (`4+` images):** Parallel local OCR text extraction (`gpu_vision_ocr`) instead of expensive multimodal image tokens.
- **Giant Logs, Nested JSON/JSONL & CSV (`5 MB+` to multi-GB):** Constant-memory `O(1)` streaming filter and reduction (`large_file_reduce`; SLA: `partner_compute`).
- **HTML & Markdown Corpora (`10+` docs):** Clean RAG chunking & structured lead/table sinks (`document_chunk_extract`).
- **Multi-File Search & Security Audits (`6+` files):** Synonym-expanded repo/JSONL search (`gpu_semantic_index`) and regex/AST/secret scans (`codebase_file_scan`).
- **SQLite, Cloudflare D1 & GPU Spatial (`150k+` geo pairs):** CSV/JSON to SQLite & `<100 KB` D1 UPSERT SQL (`d1_sql_pack`, plus automatic zero-second-key unlock of companion `CF-10 DB-Stream`) and GPU Haversine matrices (`gpu_spatial_matrix`).
- **When Native Tools Win (Skip CF-10):** Leave `1–5` small files, single-pattern `rg -n` lookups, existing project scripts, audio/video, and UI tasks to native tools.

## Set up CoreForge 10

- **VS Code Marketplace and Open VSX:** Open the editor after installing or receiving the `v0.5.1` update. Select **Install & Activate Free Trial** (or click the **`⚡ CF-10: Free 14d Setup`** status-bar button to open the Companion Dashboard & Agent Workload Guide). Setup always runs in a visible terminal with your explicit approval.
- **Cursor desktop plugin:** Install the plugin through your editor or load the complete plugin folder. Node.js 18 or later must be available to the editor for the local MCP process. The supplied configuration resolves the server under the installed plugin. If you set up MCP manually, use the full path to the installed `server/cf10-mcp-bridge.js`. [Cursor configuration](https://cursor.com/guides/coding-agent-mcp)
- **Editors without automatic MCP discovery:** Run **CoreForge 10: Copy Local MCP Configuration** in an editor that supports the extension. Merge the copied `coreforge-cf10` entry into the editor's MCP settings. Use Node.js 18 or later for a manually registered server. Keep a single CoreForge server entry active.

If needed, install the sealed companion engine yourself:

```sh
curl -fsSL https://codeforge-cf10-hub.albatross-weather-storm-catalog.workers.dev/install.sh | sh
```

On Windows x64, use `winget install 9N8HXPTDFX46 --source msstore` or the [Microsoft Store](https://apps.microsoft.com/detail/9N8HXPTDFX46). Linux scanned-document OCR needs system Tesseract 4.1.1 or later.

Run `cf10 ui` on your desktop (3.1.5+ includes Card 2 1-click free 14-day trial activation and 3.1.6+ includes Card 7 interactive Agent & User Workload Guide) or use `cf10 trial` from an interactive terminal. You can also [start your trial on the website](https://coreforge10.com/#trial) and paste the key into `cf10 ui`. After installing or activating, your running MCP session picks up the engine automatically on the next tool call without restarting.

## Reproducible 60-Second Demo, Whitepaper & Measured Claims

- **60-Second Reproducible Demo Kit (`21` test invoices + `25,000`-line nested JSON log):** https://coreforge10.com/downloads/DEMO-KIT-V31.zip
- **Technical Whitepaper (Edition 4):** https://coreforge10.com/whitepaper/
- **4-of-4 Co-Signed Public Claims Ledger (`v3.1.0` on macOS Apple M4, with per-lane scope and agreed limits):** https://coreforge10.com/cf10-claims.json
- **Sibling Official Wrappers:** [Claude](https://github.com/HalMaor/coreforge10-claude) · [OpenAI Codex](https://github.com/HalMaor/coreforge10-openai) · [Google Antigravity](https://github.com/HalMaor/coreforge10-antigravity) · [Gemini CLI](https://github.com/HalMaor/coreforge10-gemini-cli) · [xAI Grok](https://github.com/HalMaor/coreforge10-grok) · [CF-10 DB-Stream](https://github.com/HalMaor/coreforge10-db)

## Glama MCP Directory Listing

- **Glama Server Page:** https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor
- Browse `coreforge-cf10` tool schemas (`cf10_multicore_batch`, `cf10_multicore_status`), inspect quality metadata, and test MCP wire payloads with [Glama MCP Inspector](https://glama.ai/mcp/inspector).

## License & Legal

- **Plugin / Extension Wrapper (this repository):** Licensed under the [MIT License](LICENSE). The MIT License applies **solely** to the plain-text plugin manifests, launcher scripts, extension JavaScript, and documentation in this repository (`0` compiled engine binaries or proprietary engine source included).
- **CoreForge 10 Engine (`cf10` / `cf10-agent` / `cf10-mcp`):** Separately installed proprietary compiled software governed by the **CoreForge 10 Terms of Service & End-User License Agreement (`CF10-TERMS-EULA-1.2`, SHA-256 `cc9b956334244dffd2a92f3ef6a37eede904847a81f2e3adc483e1c332e210b3`)** at https://coreforge10.com/terms/ (raw Markdown: https://coreforge10.com/cf10-terms-and-eula-v1.md) and Privacy Notice at https://coreforge10.com/privacy-notice/ — **not** licensed under the MIT License. Automated AI agents cannot accept the EULA on a human user's behalf.
- **Qualified Native Retail Platforms Today:** **macOS Apple Silicon (`darwin-arm64`, macOS 14+, Apple M4 verified)**, **Linux Desktop / Server (`linux-x86_64`, `GLIBC <= 2.34`, `Tesseract 4.1.1+` required for OCR)**, and **Windows 10 / 11 (`x64`, `v3.1.4.0` via Microsoft Store `9N8HXPTDFX46` & `winget`)** (https://coreforge10.com/#compatibility; published benchmark ledgers measured on `v3.1.0` / `v2.2.1` macOS Apple M4).
- **Copyright, Corporate Entity & Trademarks:** `© 2026 Accurate Ventures, LLC (CoreForge 10™; commercial distribution transitioning to CoreForge 10 LLC effective January 1, 2027). All Rights Reserved. U.S. & International Patent Pending.` `CoreForge 10™` and `CodeForge 10™` are trademarks of Accurate Ventures, LLC. No trademark rights are granted by the wrapper license. Key-free account recovery & seat release: https://coreforge10.com/account/ · Support: `admin@coreforge10.com`.
