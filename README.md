# simplemem: one memory for all your coding agents

[![simplemem MCP connector](https://glama.ai/mcp/connectors/com.simplemem/memory/badges/score.svg)](https://glama.ai/mcp/connectors/com.simplemem/memory)

[simplemem.com](https://simplemem.com) is a hosted MCP server that gives your coding agents one shared memory. Claude Code, Codex, OpenCode, Cursor and VS Code read and write the same memories, and so do Claude.ai and ChatGPT. You can see and edit every one of them in a web dashboard.

- **One memory across agents and machines.** Tell Claude Code once, and Codex can use it too.
- **Loads by itself.** Claude Code and OpenCode get your newest memories when a session starts. Codex needs one line in `AGENTS.md`.
- **Knows your projects.** A memory can belong to one git repo, or be shared by all of them.
- **Readable and editable.** Every memory is one short line in your dashboard, labeled with the agent that saved it ("via Codex").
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

### Claude Code

```bash
claude mcp add --transport http --scope user simplemem https://simplemem.com/api/mcp --header "Authorization: Bearer YOUR_ACCESS_KEY"
```

[Full guide](https://simplemem.com/integrations/claude-code)

### Codex

Set your key in the `SIMPLEMEM_KEY` environment variable (for example in your shell profile), then run:

```bash
codex mcp add simplemem --url https://simplemem.com/api/mcp --bearer-token-env-var SIMPLEMEM_KEY
```

To load memories on its own, Codex also needs this line in `~/.codex/AGENTS.md`:

```
At the start of a task, call simplemem get_memories with `project` set to this repo's git remote (owner/repo). Save lasting decisions, preferences and corrections with add_memory.
```

[Full guide](https://simplemem.com/integrations/codex)

### OpenCode

```bash
opencode mcp add simplemem --global --url https://simplemem.com/api/mcp --header "Authorization=Bearer YOUR_ACCESS_KEY"
```

[Full guide](https://simplemem.com/integrations/opencode)

### Cursor / Grok Build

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

### Claude.ai (web, desktop, mobile)

1. In Claude, open **Settings → Connectors → Add custom connector**.
2. Name it `simplemem` and use `https://simplemem.com/api/mcp` as the URL.
3. Click **Connect**, sign in with Google, and click **Allow**.

No key needed. The connector then works in Claude on web, desktop, and mobile. [Full guide](https://simplemem.com/integrations/claude-ai)

### ChatGPT (developer mode)

Create a custom MCP app with URL `https://simplemem.com/api/mcp` and OAuth authentication, then sign in and click **Allow**. OpenAI currently limits which plans can use write tools in custom connectors. [Full guide](https://simplemem.com/integrations/chatgpt)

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
| `get_memories` | Returns your memories, newest first. Optional `project` (that repo plus shared memories), `query` (keywords; closest matches if none has every word) and `limit` (default 100, max 200). Read-only. |
| `add_memory` | Saves one short, standalone fact. Optional `project` (`owner/repo`). Saving the same fact twice keeps one copy. |
| `update_memory` | Replaces a memory when a fact changes. |
| `delete_memory` | Deletes a memory when you ask your AI to forget something. |

## Pricing

- **Free:** 100 memories, every client, the full dashboard.
- **Pro:** unlimited memories for personal use (fair use: 5,000), $5/month or $48/year.

See [simplemem.com/pricing](https://simplemem.com/pricing).

## Links

- [Memory for coding agents](https://simplemem.com/coding-agents) · [Guides](https://simplemem.com/guides) · [Docs](https://simplemem.com/docs) · [API reference](https://simplemem.com/api-reference) · [All integrations](https://simplemem.com/integrations) · [Compare](https://simplemem.com/compare) · [Changelog](https://simplemem.com/changelog)
- Support: support@simplemem.com

Don't store passwords, payment details, or ID numbers in any AI memory, including this one.
