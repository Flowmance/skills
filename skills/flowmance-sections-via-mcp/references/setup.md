# Connect the Flowmance MCP

1. Create a key at flowmance.com/account, card "MCP keys" (up to 3 keys). It starts with `fm_live_` and is shown once.
   A free account gets the free sections; All Access and Lifetime get every section. Every account, free
   included, can create keys.
2. Add the server to your client.

**Claude Code**
```bash
claude mcp add --transport http flowmance https://www.flowmance.com/api/mcp --header "Authorization: Bearer fm_live_YOURKEY"
```

**Cursor** (`~/.cursor/mcp.json`, or `.cursor/mcp.json` in a project)
```json
{
  "mcpServers": {
    "flowmance": {
      "url": "https://www.flowmance.com/api/mcp",
      "headers": { "Authorization": "Bearer fm_live_YOURKEY" }
    }
  }
}
```

**Claude Desktop** (`claude_desktop_config.json`, through the `mcp-remote` bridge)
```json
{
  "mcpServers": {
    "flowmance": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://www.flowmance.com/api/mcp", "--header", "Authorization:${FLOWMANCE_KEY}"],
      "env": { "FLOWMANCE_KEY": "Bearer fm_live_YOURKEY" }
    }
  }
}
```
(No space after the colon in `args`: that is mcp-remote's way round a Windows quoting bug.) The same snippets, kept
current, are on flowmance.com/mcp.

3. Keep the key out of git. Revoke a leaked key on the Account page; it stops working at once.

Searching works without a key; fetching code needs one. OAuth sign-in (no key) is planned after launch.
