# Installing DiamondPaintingWinkel.nl shop advisor in Cline

This is a hosted remote MCP server. There is nothing to clone, build or install.

Add this entry to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "diamondpaintingwinkel": {
      "type": "streamableHttp",
      "url": "https://mcp.diamondpaintingwinkel.nl/mcp",
      "disabled": false
    }
  }
}
```

Authentication: No authentication. Public, read-only endpoint.

No credentials are needed.

Check the connection by asking: "Find a diamond painting with cats, square drills."
