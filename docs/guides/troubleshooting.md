# Troubleshooting Context7

Common issues and solutions.

## MCP Server Issues

### "Context7 tools not appearing"

**Symptoms:** Your AI assistant doesn't recognize "use context7" or Context7 tools aren't available.

**Solutions:**

1. **Restart your AI client** — MCP servers load on startup
2. **Check config syntax** — Ensure valid JSON in your config file
3. **Verify file location:**
   - Cursor: `~/.cursor/mcp.json`
   - Claude Desktop: Check Settings → Developer → Edit Config
   - Claude Code: Run `claude mcp list` to see installed servers

4. **Test the server manually:**
   ```bash
   npx -y @upstash/context7-mcp --api-key YOUR_KEY
   ```
   If this errors, the issue is with the package or your Node.js setup.

### "Connection refused" or "Network error"

**For remote server:**
1. Check your internet connection
2. Verify the URL is correct: `https://mcp.context7.com/mcp`
3. Try the health endpoint: `curl https://mcp.context7.com/ping`

**For local server:**
1. Ensure Node.js 18+ is installed: `node --version`
2. Clear npm cache: `npm cache clean --force`
3. Try with verbose logging: `npx -y @upstash/context7-mcp --api-key YOUR_KEY --verbose`

### "Invalid API key"

1. Check for typos — keys start with `ctx7sk_`
2. Regenerate key at [context7.com/dashboard](https://context7.com/dashboard)
3. Ensure no extra spaces or quotes around the key

---

## Library Search Issues

### "Library not found"

**Solutions:**

1. **Check spelling** — Try exact name (e.g., "next.js" not "nextjs")
2. **Use full name** — "react-query" instead of "query"
3. **Browse Context7** — Find exact ID at [context7.com](https://context7.com)
4. **Specify library ID directly:**
   ```
   Use library /vercel/next.js for this question
   ```

### "Wrong library returned"

If Context7 picks the wrong library:

1. **Be more specific in your query:**
   ```
   How do I use React hooks? use context7
   ```
   vs
   ```
   How do I use hooks in React.js (facebook/react)? use context7
   ```

2. **Use the library ID directly:**
   ```
   use library /facebook/react
   ```

### "Outdated documentation"

If docs seem stale:

1. Check the library's last update date on Context7
2. Request re-index on the library page
3. Report via the "Report" button if content is incorrect

---

## Rate Limiting

### "Rate limit exceeded"

**Symptoms:** 429 errors or "too many requests" messages.

**Solutions:**

1. **Get a free API key** at [context7.com/dashboard](https://context7.com/dashboard)
2. **Reduce request frequency** — add delays between requests
3. **Cache responses** — don't re-fetch the same docs repeatedly

**Rate limits:**

| Tier | Requests/minute |
|------|-----------------|
| Anonymous | 10 |
| Free API Key | 60 |
| Pro | 300 |

---

## Configuration Issues

### Cursor config not loading

1. Check file location: `~/.cursor/mcp.json`
2. Validate JSON syntax at [jsonlint.com](https://jsonlint.com)
3. Ensure proper structure:
   ```json
   {
     "mcpServers": {
       "context7": {
         "url": "https://mcp.context7.com/mcp"
       }
     }
   }
   ```

### Claude Code config issues

1. List current servers: `claude mcp list`
2. Remove and re-add:
   ```bash
   claude mcp remove context7
   claude mcp add context7 -- npx -y @upstash/context7-mcp --api-key YOUR_KEY
   ```

### Environment variable not working

If using `CONTEXT7_API_KEY` environment variable:

1. Ensure it's exported: `export CONTEXT7_API_KEY=ctx7sk_...`
2. Restart your terminal/shell
3. Verify: `echo $CONTEXT7_API_KEY`

---

## Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| `ENOENT: no such file` | Config file missing | Create the config file |
| `SyntaxError: Unexpected token` | Invalid JSON | Fix JSON syntax |
| `ECONNREFUSED` | Server unreachable | Check internet/firewall |
| `401 Unauthorized` | Bad API key | Regenerate key |
| `404 Not Found` | Library doesn't exist | Check library name/ID |
| `429 Too Many Requests` | Rate limited | Get API key or slow down |

---

## Getting Help

If you're still stuck:

1. **Discord:** [upstash.com/discord](https://upstash.com/discord) — fastest response
2. **GitHub Issues:** [github.com/upstash/context7/issues](https://github.com/upstash/context7/issues)
3. **Twitter/X:** [@context7ai](https://x.com/context7ai)

When reporting issues, include:
- Your AI client (Cursor, Claude Code, etc.)
- Config file contents (redact API key)
- Error messages
- Steps to reproduce
