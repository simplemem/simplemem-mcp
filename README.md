# simplemem: hosted MCP memory for every AI you use

[![simplemem MCP connector](https://glama.ai/mcp/connectors/com.simplemem/memory/badges/score.svg)](https://glama.ai/mcp/connectors/com.simplemem/memory)

[simplemem.com](https://simplemem.com) is a hosted remote MCP server that gives all your AI assistants one shared memory. Claude, Cursor, Claude Code, VS Code, Codex, and your agents read and write the same memories, and you can see and edit every one of them in a web dashboard.

- **One memory across tools.** Tell Claude your preferences once; Cursor and your other agents remember them too.
- **Readable and editable.** Every memory is one short line in your dashboard, labeled with the AI that saved it ("via Cursor").
- **Nothing saved behind your back.** Memories are only written when your AI calls `add_memory` or you add them yourself.
- **Export or delete anytime.** JSON export and import are built in.
- **Nothing to run.** No local server or database.

This repository contains setup docs and registry metadata only. The service runs at `https://simplemem.com/api/mcp`.

```
MCP endpoint: https://simplemem.com/api/mcp
Transport:    Streamable HTTP
Auth:         OAuth (sign in with Google) or Authorization: Bearer YOUR_ACCESS_KEY
```

Get a free access key at [simplemem.com](https://simplemem.com) (sign in with Google, then Generate key).

## Setup

### Claude.ai (web, desktop, mobile)

1. In Claude, open **Settings → Connectors → Add custom connector**.
2. Name it `simplemem` and use `https://simplemem.com/api/mcp` as the URL.
3. Click **Connect**, sign in with Google, and click **Allow**.

No key needed. The connector then works in Claude on web, desktop, and mobile. [Full guide](https://simplemem.com/integrations/claude-ai)

### ChatGPT (developer mode)

Create a custom MCP app with URL `https://simplemem.com/api/mcp` and OAuth authentication, then sign in and click **Allow**. OpenAI currently limits which plans can use write tools in custom connectors. [Full guide](https://simplemem.com/integrations/chatgpt)

### Claude Code

```bash
claude mcp add --transport http --scope user simplemem https://simplemem.com/api/mcp --header "Authorization: Bearer YOUR_ACCESS_KEY"
```

[Full guide](https://simplemem.com/integrations/claude-code)

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "simplemem": {
      "url": "https://simplemem.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_ACCESS_KEY"
      }
    }
  }
}
```

The dashboard also has an **Add to Cursor** button. [Full guide](https://simplemem.com/integrations/cursor)

### VS Code

`.vscode/mcp.json`:

```json
{
  "inputs": [
    { "type": "promptString", "id": "simplemem-key", "description": "simplemem access key", "password": true }
  ],
  "servers": {
    "simplemem": {
      "type": "http",
      "url": "https://simplemem.com/api/mcp",
      "headers": { "Authorization": "Bearer ${input:simplemem-key}" }
    }
  }
}
```

[Full guide](https://simplemem.com/integrations/vscode)

### Codex

`~/.codex/config.toml`, with your key in the `SIMPLEMEM_KEY` environment variable:

```toml
[mcp_servers.simplemem]
url = "https://simplemem.com/api/mcp"
bearer_token_env_var = "SIMPLEMEM_KEY"
```

[Full guide](https://simplemem.com/integrations/codex)

### Claude Desktop (config file)

If you'd rather not use the Claude.ai connector, use `mcp-remote` in `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "simplemem": {
      "command": "npx",
      "args": ["-y", "mcp-remote@latest", "https://simplemem.com/api/mcp", "--transport", "http-only", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer YOUR_ACCESS_KEY" }
    }
  }
}
```

[Full guide](https://simplemem.com/integrations/claude-desktop)

### OpenClaw, Hermes, Poke, Cherry Studio, and other clients

- [OpenClaw](https://simplemem.com/integrations/openclaw): set `transport: "streamable-http"`.
- [Hermes](https://simplemem.com/integrations/hermes)
- [Poke](https://simplemem.com/integrations/poke): paste just the key into the API Key field.
- [Cherry Studio](https://simplemem.com/integrations/cherry-studio)
- Any other MCP client that lets you set a remote URL and an `Authorization` header.

## Tools

| Tool | What it does |
|---|---|
| `get_memories` | Returns your memories, newest first. Optional `query` (all words must match) and `limit` (default 100, max 200). Read-only. |
| `add_memory` | Saves one short, standalone fact. |
| `update_memory` | Replaces a memory when a fact changes. |
| `delete_memory` | Deletes a memory when you ask your AI to forget something. |

## Pricing

- **Free:** 100 memories, every client, the full dashboard.
- **Pro:** unlimited memories for personal use (fair use: 5,000), $5/month or $48/year.

See [simplemem.com/pricing](https://simplemem.com/pricing).

## Links

- [Docs](https://simplemem.com/docs) · [API reference](https://simplemem.com/api-reference) · [All integrations](https://simplemem.com/integrations) · [Compare](https://simplemem.com/compare) · [Changelog](https://simplemem.com/changelog)
- Support: support@simplemem.com

Don't store passwords, payment details, or ID numbers in any AI memory, including this one.
