# UE 5.8 MCP Installation Guide

> Built-in since UE 5.8. No downloads, no third-party repos, no C++ compilation.

---

## 0. For AI Agents

This guide is designed for you (an AI agent) to follow autonomously.
Read the full document before acting. All operations happen inside the Unreal Editor UI or its console.

If you are unsure which MCP client you are running under, ask the user:
> "What AI tool are you using? Claude Code / Cursor / VS Code Copilot / Claude Desktop / other?"

---

## 1. Prerequisites

- **Unreal Engine 5.8** installed and a project that opens successfully.
- The project must be a **C++ project** or a **Blueprint project** (either works — no code target required for this plugin).

---

## 2. Enable Plugins in UE Editor

This is a manual step the user must perform in the UE Editor GUI.

1. Open the project in Unreal Editor.
2. **Edit → Plugins**, search for `Unreal MCP`.
3. Check **Enabled**. This auto-enables `Toolset Registry` dependency.
4. Also search for and enable **AllToolsets** (Tools will not appear without it).
5. Click **Restart Now** when prompted.

| Plugin | Required | Why |
|--------|----------|-----|
| `Unreal MCP` | Yes | Embedded MCP server |
| `Toolset Registry` | Auto | Tool discovery subsystem |
| `AllToolsets` | Yes | Actual MCP tools (scene, actor, material, etc.) |

---

## 3. Configure Auto-Start

After restart:

1. **Edit → Editor Preferences** → **General** → **Model Context Protocol**.
2. Set **Auto Start Server** to `true`.
3. Default port is `8000` (change here if port conflicts).
4. Default URL path is `/mcp`.

**Alternative:** If you prefer to start manually, leave Auto Start off and enter in the editor console:

```
ModelContextProtocol.StartServer
```

---

## 4. Generate Client Config

Open the editor console (backtick key **`**) and run:

```
ModelContextProtocol.GenerateClientConfig All
```

Supported client names: `ClaudeCode`, `Cursor`, `VSCode`, `Gemini`, `Codex`, `All`.

This writes the appropriate config file (`.mcp.json`, `.cursor/mcp.json`, etc.) to the project root.

---

## 5. Verify Server is Running

After restarting the editor, check the **Output Log** (Window → Output Log) for:

```
LogModelContextProtocol: Server started on http://127.0.0.1:8000/mcp
```

Also verify from a terminal:

```bash
curl http://127.0.0.1:8000/mcp
```

Expected: HTTP response (may be empty body on GET; SSE endpoint responds to POST).

---

## 6. Connect Your AI Client

The MCP endpoint is:

| Setting | Value |
|---------|-------|
| URL | `http://127.0.0.1:8000/mcp` |
| Transport | Streamable HTTP |
| Server name | `unreal-mcp` |

If `GenerateClientConfig` already wrote your client's config file, the connection is pre-configured. Just launch your AI tool from the project root directory.

If you need to configure manually, add an entry equivalent to:

```json
{
  "mcpServers": {
    "unreal-mcp": {
      "type": "http",
      "url": "http://127.0.0.1:8000/mcp"
    }
  }
}
```

**Important:** Start the Unreal Editor *before* launching the AI tool. The MCP server only exists while the editor is running.

---

## 7. Test

Send one of these prompts:

- "What actors do I have selected?"
- "What are a few things you can do in Unreal?"
- "List available toolsets."

If the AI responds with information about the editor, the MCP connection works.

---

## 8. Console Commands Reference

| Command | Description |
|---------|-------------|
| `ModelContextProtocol.StartServer [port]` | Start the MCP server |
| `ModelContextProtocol.StopServer` | Stop the MCP server |
| `ModelContextProtocol.RefreshTools` | Re-scan for toolsets after authoring new ones |
| `ModelContextProtocol.GenerateClientConfig <name>` | Write client config file to project root |

---

## 9. Troubleshooting

| Symptom | Fix |
|---------|-----|
| AI says "no tools available" | AllToolsets plugin not enabled |
| "Connection refused" | Editor not running, or start AI tool before editor |
| Port already in use | Change port in Editor Preferences → Model Context Protocol |
| Tools changed but not updated | Run `ModelContextProtocol.RefreshTools` in console |
| Server didn't auto-start | Check Auto Start Server in Editor Preferences; also check Output Log for bind errors |
| Live Coding changes not picked up | C++ UFUNCTION additions require full editor restart |

---

## 10. References

- [Official UE 5.8 MCP Documentation](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)
- [MCP Specification](https://modelcontextprotocol.io)
- [MCP Inspector (debugging)](https://github.com/modelcontextprotocol/inspector) — run `npx @modelcontextprotocol/inspector`
