# Getting Started with Context7

Get up-to-date library documentation in your AI assistant in under 2 minutes.

## What You'll Need

- An AI coding assistant (Claude Code, Cursor, Claude Desktop, or any MCP client)
- Optionally, a free Context7 API key for higher rate limits

## Step 1: Get Your API Key (Recommended)

1. Go to [context7.com/dashboard](https://context7.com/dashboard)
2. Sign in with GitHub or Google
3. Copy your API key (`ctx7sk_...`)

API keys are free and give you higher rate limits.

## Step 2: Install Context7

### Option A: One-Click Setup

```bash
npx ctx7 setup
```

This automatically configures Context7 for your detected AI client.

### Option B: Manual Setup

#### Claude Code

```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY
```

#### Cursor

Edit `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "context7": {
      "url": "https://mcp.context7.com/mcp",
      "headers": {
        "CONTEXT7_API_KEY": "YOUR_API_KEY"
      }
    }
  }
}
```

#### Claude Desktop

1. Open Settings → Developer → Edit Config
2. Add the same JSON configuration as Cursor
3. Restart Claude Desktop

## Step 3: Restart Your Client

After configuration changes, restart your AI client for the MCP server to load.

## Step 4: Test It

Ask your AI assistant:

```
What's new in React 19? use context7
```

You should see Context7 fetch the latest React documentation and provide accurate, up-to-date information.

## Step 5: Set Up Auto-Invoke (Optional)

To avoid typing "use context7" every time, add a rule:

**Cursor:** Settings → Rules
**Claude Code:** Add to `CLAUDE.md` or `~/.claude/CLAUDE.md`

```
Always use Context7 MCP when I need library documentation, code examples, or setup instructions.
```

---

## Next Steps

- [Browse available libraries](https://context7.com)
- [Add your own library](https://context7.com/add-library)
- [Read the API documentation](./api/rest-api.md)
- [Troubleshooting guide](./guides/troubleshooting.md)
