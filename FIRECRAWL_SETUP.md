# Firecrawl Setup (Optional)

Firecrawl lets you automatically scrape job boards. **This is optional** - you can use this template by simply pasting job descriptions directly.

## Do I Need This?

- **NO** - If you're happy copying/pasting job descriptions manually
- **YES** - If you want to automatically search LinkedIn, Indeed, etc.

## Setup Steps

### 1. Get Your API Key

1. Go to [firecrawl.dev](https://firecrawl.dev)
2. Click "Sign Up" (free tier available)
3. After signing in, go to your Dashboard
4. Copy your API key (starts with `fc-`)

### 2. Add to Your Config

Open `.mcp.json` and replace the contents with:

```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": ["-y", "firecrawl-mcp"],
      "env": {
        "FIRECRAWL_API_KEY": "fc-your-actual-key-here"
      }
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"],
      "env": {
        "MCP_MEMORY_DB_PATH": "./data/memory.db"
      }
    }
  }
}
```

Replace `fc-your-actual-key-here` with your actual API key.

### 3. Restart Claude Code

Close and reopen Claude Code for changes to take effect.

### 4. Test It

Type: `"Search for Product Manager jobs in Toronto"`

## Troubleshooting

**"API key invalid"**
- Make sure you copied the full key starting with `fc-`
- Check there are no extra spaces

**"Firecrawl not found"**
- Make sure Node.js is installed: `node --version`
- Try: `npx firecrawl-mcp --help`

## Cost

Firecrawl has a free tier. Check [firecrawl.dev/pricing](https://firecrawl.dev/pricing) for limits.
