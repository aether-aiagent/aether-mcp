# Aether MCP — MCP servers for the Android AI agent

> **Aether** is an open-source **AI agent for Android** with a built-in MCP client.
> This repository collects MCP (Model Context Protocol) servers that work with it,
> with ready config snippets. `Aether` — ИИ-агент для Android со встроенным MCP-клиентом.

Main app: https://github.com/jcufyr6d5djj-beep/aether/releases/latest · Site: https://jcufyr6d5djj-beep.github.io/aether · Telegram: https://t.me/AetherAIAgent

## How the MCP client works in Aether

Settings → MCP servers. Aether starts the server process inside its own runtime
(Alpine proot or Termux), speaks MCP over stdio, and exposes the server's tools to the
model next to the built-in ones (bash, read, write, edit, grep, find, ls).
Each tool call is shown in the chat with its arguments and result.

## Servers that fit an on-device agent

| Server | What the agent gets | Runtime notes |
|---|---|---|
| `@modelcontextprotocol/server-filesystem` | Extra file tools scoped to a directory | Needs Node in the runtime |
| `@modelcontextprotocol/server-fetch` | Fetch a URL and return readable text | Network only |
| `@modelcontextprotocol/server-memory` | Persistent key-value memory across chats | Local JSON store |
| `@modelcontextprotocol/server-sqlite` | Query a local SQLite database | Local file |
| `@modelcontextprotocol/server-git` | Inspect a repository, read history | Needs git |

## Example configuration

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/root/workspace"]
    },
    "fetch": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-fetch"]
    }
  }
}
```

## Writing your own MCP server

Any process that speaks MCP over stdio works. The agent sees `tools/list` results as tools
it can call, and `tools/call` results as tool output shown in the chat.

## Related repositories

- [aether](https://github.com/jcufyr6d5djj-beep/aether) — the Android AI agent itself
- [aether-plugins](https://github.com/jcufyr6d5djj-beep/aether-plugins) — extensions
- [aether-skills](https://github.com/jcufyr6d5djj-beep/aether-skills) — agent skills
- [aether-docs](https://github.com/jcufyr6d5djj-beep/aether-docs) — install and troubleshooting
