# Installing primitive paper (for agents like Cline)

primitive paper is a **hosted remote MCP server**. Connect from a client that supports remote MCP over streamable HTTP and OAuth dynamic client registration. Sign in through your browser.

- URL: `https://paper.primitiveai.com.au/mcp`
- Transport: streamable HTTP
- Auth: OAuth 2.1 with dynamic client registration (the client registers itself, then opens a browser sign-in)

## Steps

1. Add this server to the MCP settings file (for Cline, `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "primitive-paper": {
      "type": "streamableHttp",
      "url": "https://paper.primitiveai.com.au/mcp",
      "disabled": false
    }
  }
}
```

2. The client opens a browser to sign in. Choose the kinds of paper this connection can access and whether to let it read or edit (`paper:read`, `paper:write`). Grant access to form answers separately (`paper:responses`).
3. Confirm it works by calling the `discover_capabilities` tool, or asking "what's in my paper?".

The user needs a paper account, which they can open at https://paper.primitiveai.com.au.

## How to behave once connected

- Read before you write, and re-read if the page changed.
- Check the approval settings for the item. Changes that require approval remain pending until the user approves them. Automatic document edits are opt-in for each connection.
- Keep the receipt for a saved change. Eligible changes can be undone with the user's approval.
