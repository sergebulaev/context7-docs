# Context7 Documentation

**Up-to-date code documentation for any AI prompt.** Context7 is an MCP server that gives AI assistants access to current, version-specific library documentation — eliminating hallucinated APIs and outdated code examples.

Built by [Upstash](https://upstash.com). Free to use.

**Website:** [context7.com](https://context7.com) | **Dashboard:** [context7.com/dashboard](https://context7.com/dashboard) | **Discord:** [upstash.com/discord](https://upstash.com/discord)

## The Problem

LLMs have stale training data. When you ask about Next.js 15, React 19, or any recently updated library:

- Code examples are outdated (based on training data from months/years ago)
- APIs get hallucinated (functions that don't exist)
- Answers are generic (not version-specific)

## The Solution

Add `use context7` to your prompt:

```
Create a Next.js 15 middleware that checks for a valid JWT. use context7
```

Context7 fetches current documentation from the source and injects it into your AI's context. No hallucinations, no outdated patterns.

## Quick Start

### 1. Get a Free API Key (Recommended)

Sign up at [context7.com/dashboard](https://context7.com/dashboard) for higher rate limits.

### 2. Add to Your AI Client

**Claude Code:**
```bash
claude mcp add context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY
```

**Cursor / Claude Desktop:**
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

### 3. Use It

Just add `use context7` to any coding question:

> "How do I set up authentication in Supabase? use context7"

---

## Who Is This For?

- **Developers** — get accurate code examples for any library
- **Content creators** — write tutorials with up-to-date code
- **Students** — learn from current documentation, not outdated examples
- **Anyone using AI assistants** — better answers for technical questions

---

## How It Works

```
Your Prompt: "How do I use React hooks? use context7"
                    │
                    ▼
        ┌─────────────────────┐
        │  Context7 MCP       │
        │  1. Find library    │
        │  2. Fetch docs      │
        │  3. Inject context  │
        └─────────────────────┘
                    │
                    ▼
        AI responds with accurate,
        up-to-date code examples
```

Context7 provides two MCP tools:

1. **resolve-library-id** — finds the right library from your query
2. **query-docs** — fetches relevant documentation and code examples

---

## Installation

### Claude Code

```bash
# Local (recommended)
claude mcp add context7 -- npx -y @upstash/context7-mcp --api-key YOUR_API_KEY

# Remote
claude mcp add --header "CONTEXT7_API_KEY: YOUR_API_KEY" --transport http context7 https://mcp.context7.com/mcp
```

### Cursor

Add to `~/.cursor/mcp.json`:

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

Or use local:

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp", "--api-key", "YOUR_API_KEY"]
    }
  }
}
```

### Claude Desktop

Same as Cursor — edit the MCP config in Settings → Developer → Edit Config.

### Opencode

```json
{
  "mcp": {
    "context7": {
      "type": "remote",
      "url": "https://mcp.context7.com/mcp",
      "headers": {
        "CONTEXT7_API_KEY": "YOUR_API_KEY"
      },
      "enabled": true
    }
  }
}
```

### One-Click Setup

```bash
npx ctx7 setup
```

Authenticates via OAuth, generates API key, and configures your client automatically.

---

## Pro Tips

### Auto-Invoke Without Typing "use context7"

Add a rule to your AI client:

**Cursor:** Settings → Rules
**Claude Code:** Add to `CLAUDE.md`

```
Always use Context7 MCP when I need library documentation, code generation, or setup steps.
```

### Specify a Library Directly

If you know the library ID, skip the search step:

```
Implement auth with Supabase. use library /supabase/supabase
```

### Request a Specific Version

Just mention the version in your prompt:

```
How do I set up Next.js 14 middleware? use context7
```

---

## Available Tools

### resolve-library-id

Finds a library and returns its Context7 ID.

**Parameters:**
- `query` (required) — your question (used for relevance ranking)
- `libraryName` (required) — library name to search

**Returns:** List of matching libraries with:
- Library ID (e.g., `/vercel/next.js`)
- Code snippet count
- Source reputation (High/Medium/Low)
- Benchmark score (0-100)
- Available versions

### query-docs

Fetches documentation for a specific library.

**Parameters:**
- `libraryId` (required) — Context7 library ID
- `query` (required) — your question

**Returns:** Relevant code snippets and documentation.

---

## REST API

Context7 also provides a REST API for programmatic access.

**Base URL:** `https://context7.com/api`

### Search Libraries

```bash
curl "https://context7.com/api/v2/libs/search?query=how+to+use+hooks&libraryName=react" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

### Get Documentation

```bash
curl "https://context7.com/api/v2/context?query=useEffect+examples&libraryId=/facebook/react" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

---

## Supported Libraries

Context7 indexes 10,000+ libraries including:

- **Frontend:** React, Vue, Svelte, Next.js, Nuxt, Angular
- **Backend:** Node.js, Express, FastAPI, Django, Rails
- **Databases:** PostgreSQL, MongoDB, Supabase, Firebase, Prisma
- **Cloud:** AWS, GCP, Azure, Vercel, Cloudflare
- **AI/ML:** OpenAI, Anthropic, LangChain, Hugging Face
- **And many more...**

Browse all libraries at [context7.com](https://context7.com).

---

## Add Your Library

Get your library's documentation indexed on Context7:

1. Go to [context7.com/add-library](https://context7.com/add-library)
2. Submit your GitHub repo URL or documentation website
3. Context7 crawls and indexes your docs
4. Your library becomes available to all AI assistants using Context7

### Optimize with context7.json

Add a `context7.json` to your repo root:

```json
{
  "projectTitle": "My Library",
  "description": "What this library does",
  "folders": ["docs", "guides"],
  "excludeFolders": ["src", "tests", "node_modules"],
  "rules": [
    "Always use TypeScript",
    "Prefer async/await patterns"
  ]
}
```

---

## Authentication

API keys are optional but recommended for higher rate limits.

**Methods:**
- `Authorization: Bearer ctx7sk_...`
- `CONTEXT7_API_KEY: ctx7sk_...` (header)
- `X-Context7-API-Key: ctx7sk_...` (header)

Get your free key at [context7.com/dashboard](https://context7.com/dashboard).

---

## Packages

| Package | Description |
|---------|-------------|
| [@upstash/context7-mcp](https://www.npmjs.com/package/@upstash/context7-mcp) | Main MCP server |
| [@upstash/context7-sdk](https://www.npmjs.com/package/@upstash/context7-sdk) | TypeScript SDK |
| [ctx7](https://www.npmjs.com/package/ctx7) | CLI setup tool |

---

## Troubleshooting

### "Library not found"

- Check spelling of the library name
- Try the full name (e.g., "next.js" instead of "next")
- Browse [context7.com](https://context7.com) to find the exact library ID

### Rate limited

- Get a free API key at [context7.com/dashboard](https://context7.com/dashboard)
- Authenticated requests have higher limits

### MCP not connecting

- Restart your AI client after config changes
- Check JSON syntax in your config file
- Verify your API key is correct

---

## Links

- **Website:** [context7.com](https://context7.com)
- **Dashboard:** [context7.com/dashboard](https://context7.com/dashboard)
- **GitHub:** [github.com/upstash/context7](https://github.com/upstash/context7)
- **Discord:** [upstash.com/discord](https://upstash.com/discord)
- **Twitter/X:** [@context7ai](https://x.com/context7ai)

---

## License

MIT

---

**Context7** by [Upstash](https://upstash.com) — Up-to-date code docs for any prompt.
