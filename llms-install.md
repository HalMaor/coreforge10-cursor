# Connect Cline to CoreForge 10

Use an installed Node.js 18 or later and merge this entry into Cline's local MCP settings. Replace the path with the absolute path in your wrapper checkout. Let the user approve setup.

```json
{
  "mcpServers": {
    "coreforge-cf10": {
      "command": "node",
      "args": ["/absolute/path/to/coreforge10-cursor/server/cf10-mcp-bridge.js"],
      "env": { "CF10_AGENT_CLIENT": "cline" }
    }
  }
}
```

Call `cf10_multicore_status` first. If the engine is missing, relay the setup instructions from the tool result. Ask the user to approve the engine installation before running any command that downloads it. The user completes trial activation and accepts the EULA in CoreForge 10. Then retry status. See [Setup](README.md#set-up-coreforge-10) for earlier engine versions.
