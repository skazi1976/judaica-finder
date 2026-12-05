# Installing the Judaica Finder MCP server (instructions for AI agents)

Judaica Finder is a **hosted, remote MCP server**. There is nothing to download, build or run locally, and no API key, account or environment variable is needed.

- Transport: Streamable HTTP
- URL: `https://judaicafinder.com/mcp`
- Auth: none
- Tools: `search_judaica`, `search_guides`, `get_guide` (all read-only)

## Steps

1. Open the user's MCP settings file for the current client (for Cline: `cline_mcp_settings.json`).
2. Add this entry inside `mcpServers` (keep any existing servers):

```json
"judaicafinder": {
  "type": "streamableHttp",
  "url": "https://judaicafinder.com/mcp",
  "disabled": false,
  "autoApprove": []
}
```

   Some clients use `"type": "http"` instead of `"streamableHttp"`: use whichever the client documents for remote HTTP servers.

3. Save the file. The client connects automatically; no local process needs restarting.
4. If the client cannot connect to remote HTTP servers, use the stdio bridge instead (requires Node.js 18+):

```json
"judaicafinder": {
  "command": "npx",
  "args": ["-y", "mcp-remote", "https://judaicafinder.com/mcp"]
}
```

## Check it works

Call `search_judaica` with `{"query": "mezuzah case", "country": "US", "max_results": 3}`. Each listing should come back with a price, a link and the label "Case only".
