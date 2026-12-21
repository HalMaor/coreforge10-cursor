# Cline Automated Setup Guide — CoreForge 10 (`coreforge-cf10` MCP Server)

Use this file to configure **CoreForge 10 (`CF-10 v3.1.4`)** in Cline (`cline_mcp_settings.json`).

## What This Server Does
`coreforge-cf10` connects Cline over local `stdio` to the compiled `cf10-agent` 2-tool Model Context Protocol (MCP) coprocessor (`cf10_multicore_status` and `cf10_multicore_batch`). All document extraction (vector + scanned OCR PDFs, `.docx`, `.xlsx` with arithmetic invoice verification), multi-megabyte JSONL/CSV log reduction, HTML/Markdown chunking, multi-panel OCR, codebase scanning, and SQLite/Cloudflare D1 SQL packing execute 100% locally on the user's machine. Zero user files leave the workstation.

## Step 1 — Check or Install the `cf10` / `cf10-agent` Binary

First check if `cf10-agent` is already installed on `PATH` or at `~/.local/bin/cf10-agent`:

- **macOS Apple Silicon (`darwin-arm64`, macOS 14+) or Linux (`x86_64`, `GLIBC <= 2.34`):**
  ```sh
  brew install --cask HalMaor/tap/cf10
  ```
  or via the 1-line installer:
  ```sh
  curl -fsSL https://codeforge-cf10-hub.albatross-weather-storm-catalog.workers.dev/install.sh | sh
  ```
  *(Linux OCR note: install system `tesseract >= 4.1.1` for scanned-document and image OCR.)*

- **Windows 10 / 11 (`x64`, Microsoft Store ID `9N8HXPTDFX46`):**
  ```powershell
  winget install 9N8HXPTDFX46 --source msstore --accept-package-agreements --accept-source-agreements
  ```
  *(Or install directly from Microsoft Store: https://apps.microsoft.com/detail/9N8HXPTDFX46 — puts `cf10.exe` on Windows `PATH` automatically.)*

## Step 2 — Configure Cline (`cline_mcp_settings.json`)

Add `coreforge-cf10` to `mcpServers` in Cline's `cline_mcp_settings.json`:

- **macOS / Linux:**
  ```json
  {
    "mcpServers": {
      "coreforge-cf10": {
        "command": "cf10-agent",
        "args": [],
        "disabled": false,
        "autoApprove": [
          "cf10_multicore_status"
        ]
      }
    }
  }
  ```
  *(If `~/.local/bin` is not in GUI `PATH`, set `"command"` to the full `/Users/<username>/.local/bin/cf10-agent` or `/home/<username>/.local/bin/cf10-agent` path.)*

- **Windows 10 / 11:**
  ```json
  {
    "mcpServers": {
      "coreforge-cf10": {
        "command": "cf10.exe",
        "args": ["mcp-agent"],
        "disabled": false,
        "autoApprove": [
          "cf10_multicore_status"
        ]
      }
    }
  }
  ```

## Step 3 — Human EULA Acceptance & License Key Activation (Required Before Batch Runs)

> **Important Legal Guardrail:** Automated AI agents cannot accept the CoreForge 10 Terms of Service & End-User License Agreement (`CF10-TERMS-EULA-1.2`) on a human user's behalf.

If `cf10_multicore_status` reports that no active license key is present yet, prompt the human user to:
1. Open **https://coreforge10.com/#trial?ref=cline&ch=ide** in their browser to review/accept `CF10-TERMS-EULA-1.2` and start a **14-day (336-hour from first activation) no-credit-card full-GPU trial**.
2. Activate their key via `cf10 ui` (local `127.0.0.1` 1-screen browser setup wizard) or:
   ```sh
   cf10 activate --license-key <YOUR_KEY>
   ```
3. Run `cf10_multicore_status` in Cline to verify engine readiness.
