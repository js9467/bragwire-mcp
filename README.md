# Bragwire

Your picks, your group and your LED scoreboard, run from your AI.

Friends track their picks with each other. Bragwire never collects or holds money.

Connect ChatGPT, Claude, Cursor, VS Code or LM Studio to Bragwire over the Model Context Protocol (MCP). This repository holds the public listing files only (readme, `server.json`, and the logo). The server itself is a remote endpoint.

## Connect

- MCP URL (Streamable HTTP): https://app.bragwire.com/api/bb/mcp
- Docs: https://app.bragwire.com/connect-ai.html
- In-app (signed in): https://app.bragwire.com/#/settings/connect-ai

Add this to your client's MCP config:

```json
{
  "mcpServers": {
    "bragwire": {
      "url": "https://app.bragwire.com/api/bb/mcp"
    }
  }
}
```

```bash
claude mcp add --transport http bragwire https://app.bragwire.com/api/bb/mcp
```

## Auth

Sign in with your Bragwire account through OAuth 2.1 and PKCE. The client registers itself, you approve access, and you can disconnect at any time. There is no API key in this setup.

- Issuer: https://app.bragwire.com/api/bb
- Authorization-server metadata: https://app.bragwire.com/api/bb/.well-known/oauth-authorization-server
- Protected-resource metadata: https://app.bragwire.com/api/bb/.well-known/oauth-protected-resource
- Scopes: `bragwire.read`, `bragwire.boards`, `bragwire.picks`

## What you can do

Connect ChatGPT, Claude, Cursor, VS Code or LM Studio to Bragwire. Ask about games, odds, your picks and group standings, propose picks you confirm yourself, and put messages, pictures and schedules on your Bragwire LED boards. Sign in with your Bragwire account; disconnect any time.

Friends track their picks with each other. Bragwire never collects or holds money.

1. Games, live scores and cached odds
2. Your picks, pick history and group standings
3. Group reports, trends and head-to-head charts
4. Propose picks as a preview (nothing placed until you confirm)
5. Show a message or picture on your boards (or a friend's, in your groups)
6. Schedule board messages and set standing rules ("when my team scores…")
7. Add, switch, reorder and remove board pages (clock, weather, scores, stocks, news, now playing)
8. Brightness, sleep schedule, walls, feeds and favorite teams

## Logo

`bragwire-logo-512.png` (512×512). Also live at https://app.bragwire.com/images/icon-512.png.
