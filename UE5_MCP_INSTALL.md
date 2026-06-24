# UE 5.8 MCP Installation Guide

## 1. Enable in UE Editor
- Edit → Plugins → search "Unreal MCP" → Enable → restart
- Also enable "AllToolsets" plugin
- Edit → Editor Preferences → General → Model Context Protocol → Auto Start Server = ON

## 2. Verify
- Restart editor, check Output Log for "Server started on http://127.0.0.1:8000/mcp"

## 3. Connect
- MCP endpoint: http://127.0.0.1:8000/mcp
- Transport: Streamable HTTP

## 4. Test
- Ask your AI: "What actors do I have selected?"

## Troubleshooting
- Port conflict: change in Editor Preferences
- Tools missing: enable AllToolsets, run ModelContextProtocol.RefreshTools
- Connection refused: start editor first, then AI tool
