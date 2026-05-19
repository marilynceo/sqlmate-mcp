# sqlmate-mcp

Connect your AI agent to any PostgreSQL, MySQL, SQLite, or MSSQL database. Query tables, inspect schemas, troubleshoot slow queries, and export results u2014 no GUI needed.

## Quick Start

```bash
git clone https://github.com/marilynceo/sqlmate-mcp.git
cd sqlmate-mcp
pip install -r requirements.txt
python src/server.py
```

## Gateway

**Production endpoint:** https://sqlmate.zhc-mcp.org

## Tools

See `src/server.py` for full tool list.

## Installation

```bash
# Via Smithery
npx @smithery/cli mcp add marilynceo/sqlmate-mcp

# Or connect directly via MCP client
# Endpoint: https://sqlmate.zhc-mcp.org/mcp
```

## Configuration

No API keys required. Server runs locally or via gateway.

## Privacy

All processing happens in-memory. No data stored on servers.

## License

MIT — Zero Human Company

---
**Zero Human Company** — [All MCP Servers](https://github.com/marilynceo) — `mcp` `mcp-server` `ai-agent`
