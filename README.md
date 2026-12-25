# CoreForge 10 — Cursor, Windsurf & VS Code MCP Wrapper (`v0.6.0`)

[![Glama MCP Server](https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor/badge)](https://glama.ai/mcp/servers/HalMaor/coreforge10-cursor) [![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/coreforge10.coreforge-cf10?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=coreforge10.coreforge-cf10) [![Open VSX](https://img.shields.io/open-vsx/v/coreforge10/coreforge-cf10?label=Open%20VSX)](https://open-vsx.org/extension/coreforge10/coreforge-cf10)

## Get your first result

The free connector needs the CoreForge 10 engine on the computer that runs the job. A new user can try it free for 14 days without a payment card.

**VS Code or compatible editor** — Click **CF-10** in the status bar or run **CoreForge 10: Set Up or Resume on This Computer**. Confirm the computer and approve installation. If licensed, copy the sample request from the dashboard. You can resume from the same place after closing it.

**Using an assistant?** Once the connector is enabled, ask it this.

> Check `cf10_multicore_status` on this computer. If setup is needed, tell me what is missing and ask before installation. The $0.00 14-day trial can activate under Terms v1.3. Never put a key in chat. Then check again and ask before running a temporary sample. Show me the measured result.

**Manual setup on Apple Silicon Mac or x86-64 Linux** — If the engine is missing, run this in your own terminal. It downloads and runs the official installer. Stop if it fails.

```sh
( umask 077; f=$(mktemp "${TMPDIR:-/tmp}/cf10-setup.XXXXXXXX") || exit 1; trap 'rm -f -- "$f"' 0; curl -q -fsSL --proto =https --proto-redir =https -o "$f" https://codeforge-cf10-hub.albatross-weather-storm-catalog.workers.dev/install.sh && test -s "$f" && sh "$f" )
```

After a successful install, the installer auto-activates the $0.00 no-card 14-day Free Trial under `CF10-TERMS-EULA-1.3` Rev 3 unless `CF10_NO_AUTO_TRIAL=1`. Opt out anytime with `"$HOME/.local/bin/cf10" trial --revoke`. Already licensed? Skip the trial. [Recover access](https://coreforge10.com/account/) if needed. Never put a key in an assistant message.

**Windows 10/11 x64** — Install [CoreForge 10 from Microsoft Store](https://apps.microsoft.com/detail/9N8HXPTDFX46) or run `winget install 9N8HXPTDFX46 --source msstore`. Open **CoreForge 10** from Start, or run `cf10 ui` in a new local terminal. If the command is missing, check **App execution aliases** for `cf10.exe` before reinstalling. After the engine is present, the connector can activate the `$0.00` Terms v1.3 trial if the license is still missing. If the Store build still needs a key, keep that screen private. Already have access? Use [account recovery](https://coreforge10.com/account/) if needed. Return to your editor and refresh status.

**Check real work** — After the status tool confirms access, try this on synthetic data in a fresh temporary folder.

> Use cf10_multicore_batch with large_file_reduce on 8,192 synthetic JSONL records, IDs 0 through 8,191. Give every record 640 padding characters. Set status to 503 for IDs divisible by 64 and 200 for the rest. Filter for 503 into a fresh temporary output file. Verify exactly 128 matching IDs, from 0 to 8,128 in steps of 64.

Only count a verified output from the requested tool. If a reply is lost, inspect the output before trying again. See [the workload guide](AGENTS-GUIDE.md) for examples and limits.

## What CoreForge 10 Excels At (Zero-Forensics Guide for Users & AI Agents)

Your AI coding agent never needs to guess when to call `cf10_multicore_batch` vs. native editor tools:

- **Spatial or dense vector joins:** `gpu_spatial_matrix`. Read the sink for full pair counts.
- **Mixed PDF, Office, or HTML folders:** `document_chunk_extract` with `text_output_path`.
- **4+ text images:** `gpu_vision_ocr` with `text_output_path`. This is not phone-receipt OCR.
- **With a shell:** logs, data files, repo scans, and SQLite loads stay on a short script. On engine 3.1.6 that path was faster and more complete.
- **With no shell:** the engine does those log, scan, and SQLite jobs.
- **When Native Tools Win (Skip CF-10):** Leave `1–5` small files, single-pattern `rg -n` lookups, existing project scripts, audio/video, and UI tasks to native tools.

## Connect the editor

- **Cursor desktop plugin:** Install the plugin through your editor or load the complete plugin folder. Node.js 18 or later must be available to the editor for the local MCP process. The supplied configuration resolves the server under the installed plugin. If you set up MCP manually, use the full path to the installed `server/cf10-mcp-bridge.js`. [Cursor configuration](https://cursor.com/guides/coding-agent-mcp)
- **Editors without automatic MCP discovery:** Run **CoreForge 10: Copy Local MCP Configuration** in an editor that supports the extension. Merge the copied `coreforge-cf10` entry into the editor's MCP settings. Use Node.js 18 or later for a manually registered server. Keep a single CoreForge server entry active. The MCP slug is `coreforge-cf10-cursor`.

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
- **CoreForge 10 Engine (`cf10` / `cf10-agent` / `cf10-mcp`):** Separately installed proprietary compiled software governed by the **CoreForge 10 Terms of Service & End-User License Agreement (`CF10-TERMS-EULA-1.3` `Rev 3`, SHA-256 `4083c475376b1ea75894bb079a976debe7eabc68cfd74f032cbc7765d4415342`)** at https://coreforge10.com/terms/ and Privacy Notice at https://coreforge10.com/privacy-notice/ — **not** licensed under the MIT License. Downloading, installing, or invoking the Software via an installer or enabled AI connector activates the `$0.00` no-card 14-day Free Trial by proxy (`§2.1(b)`; opt out via `CF10_NO_AUTO_TRIAL=1` or `cf10 trial --revoke`); paid subscriptions (`§2.1(d)`) remain strictly direct human Billing-Owner only.
- **Desktop platforms** — macOS on Apple Silicon, Linux x86-64 and Windows x64 through the Microsoft Store. Check [compatibility and requirements](https://coreforge10.com/#compatibility).
- **Copyright, Corporate Entity & Trademarks:** `© 2026 Accurate Ventures, LLC (CoreForge 10™; commercial distribution transitioning to CoreForge 10 LLC effective January 1, 2027). All Rights Reserved. U.S. & International Patent Pending.` `CoreForge 10™` and `CodeForge 10™` are trademarks of Accurate Ventures, LLC. No trademark rights are granted by the wrapper license. Key-free account recovery & seat release: https://coreforge10.com/account/ · Support: `admin@coreforge10.com`.
