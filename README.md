# Ship Check

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-turleydesigns-ship-check-97cd9f81/badge.svg)](https://www.tensorblock.co/mcp/servers/github-turleydesigns-ship-check-97cd9f81)

Ship Check scans a deployed web app from the outside and tells your coding agent what to fix before launch: secret keys exposed in the page or its JS bundles, Supabase tables anyone can read with the public anon key, missing security headers, HTTPS and server errors, broken links, slow responses, and pages AI crawlers see as empty. Every finding comes with a concrete fix.

It is a free remote MCP server (no signup, no API key) plus a skill that tells agents like Claude Code and Cursor when to run it: after every deploy of an app built with Lovable, Bolt, Cursor, v0, Replit or similar.

- MCP server: `https://uxcontinuum.com/api/mcp/ship-check` (Streamable HTTP, no auth)
- Tools (all read-only): `ship_check(url, fresh?)`, `seen_by_ai_check(url, fresh?)`, `check_connector_signin(url)`, `check_model_cutoffs(text)`, `check_lemon_squeezy_exit(url?, text?)`
- Built by Matt Turley, Continuum: https://uxcontinuum.com/ship-check

## Install

**Claude Code (plugin, includes the skill)**

```
/plugin marketplace add turleydesigns/ship-check
/plugin install ship-check@uxcontinuum
```

**Claude Code (server only)**

```
claude mcp add --transport http ship-check https://uxcontinuum.com/api/mcp/ship-check
```

**Skill only (any agent that supports Agent Skills)**

```
npx skills add turleydesigns/ship-check
```

**Cursor**: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=ship-check&config=eyJ1cmwiOiJodHRwczovL3V4Y29udGludXVtLmNvbS9hcGkvbWNwL3NoaXAtY2hlY2sifQ==), or add to `.cursor/mcp.json`:

```json
{ "mcpServers": { "ship-check": { "url": "https://uxcontinuum.com/api/mcp/ship-check" } } }
```

**VS Code**: [Install](vscode:mcp/install?%7B%22name%22%3A%22ship-check%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fuxcontinuum.com%2Fapi%2Fmcp%2Fship-check%22%7D), or `code --add-mcp '{"name":"ship-check","type":"http","url":"https://uxcontinuum.com/api/mcp/ship-check"}'`

## Use

Ask your agent: "I just deployed to https://my-app.lovable.app, run ship_check on it and fix what it finds."

## Limits and privacy

- Read-only: plain GET and HEAD requests to the URL you give it. It never logs in or submits forms. The Supabase check only counts rows (HEAD with `Prefer: count=exact`) and never downloads row data.
- Results are cached for 24 hours per URL; pass `fresh: true` after a fix. Fair-use rate limits apply.
- It is an outside-in check, not a code audit. A clean result does not mean an app is secure.
- Only scan apps you own or are authorized to test.
- Privacy policy: https://uxcontinuum.com/privacy. Terms: https://uxcontinuum.com/terms

## License

MIT
