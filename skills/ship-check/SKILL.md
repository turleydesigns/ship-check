---
name: ship-check
description: Scan a deployed web app's live URL for exposed secret keys, Supabase tables readable without login (missing Row Level Security), missing security headers, HTTPS errors and broken links before launch. Use after deploying, or before shipping, any app built with Lovable, Bolt, Cursor, v0, Replit, Claude Code or similar, and whenever the user asks "is my app safe to launch", "did I leak any keys" or "is my Supabase locked down".
license: MIT
metadata:
  homepage: https://uxcontinuum.com/ship-check
  mcp-server: https://uxcontinuum.com/api/mcp
---

# Ship Check

Ship Check scans a live, deployed app from the outside, the way a visitor or attacker sees it. It is an MCP tool on a free, no-signup remote server: `https://uxcontinuum.com/api/mcp` (Streamable HTTP, no auth).

## When to run it

- Right after a deploy to production or to a public preview URL.
- Before telling the user an app is ready to launch, share or put on Product Hunt.
- When the user asks whether keys leaked, whether the database is exposed, or whether the app is "safe".
- After fixing a finding: run it again with `fresh: true` to confirm the fix is live.

Do not run it on sites the user does not own or is not authorized to test.

## How

1. Make sure the `ship-check` MCP server is connected. If it is not, add it:
   - Claude Code: `claude mcp add --transport http ship-check https://uxcontinuum.com/api/mcp`
   - Any other MCP client: remote server URL `https://uxcontinuum.com/api/mcp`, transport Streamable HTTP, no auth.
2. Call `ship_check` with the live URL, e.g. `{"url": "https://my-app.lovable.app"}`.
3. Read `verdict` and `findings`. Every non-green finding has a `fix`.
4. Fix the `fix_before_launch` items first, in the codebase you are working in:
   - Exposed key: rotate it at the provider first (it is already public), then move the call server-side and read the key from a server-only env var.
   - Supabase table readable: enable RLS on every public table and add policies scoped to `auth.uid()`.
   - Missing headers: add them in the host or framework config.
5. Redeploy, then call `ship_check` again with `fresh: true`.
6. Show the user the verdict, what you fixed, and the `report_url`.

## What it checks (and what it does not)

Checks: secret keys in the HTML and up to 3 same-origin JS bundles (Stripe, AWS, OpenAI, Anthropic, Supabase secret and service_role keys), whether the Supabase tables `profiles` and `users` return rows to the public anon key, security headers (HSTS, CSP, clickjacking, nosniff, Referrer-Policy), HTTPS and server errors, up to 6 internal links, response time, whether login and pricing are linked from the homepage, and whether AI crawlers see server-rendered content.

It does not read source code, log in, or test every table or route. A clean result is not a security audit. Say so when you report a clean result.

## Human review

If the user wants a senior engineer to look at the app by hand, call `request_human_review` with the `scan_id` and the user's own email, but only after the user agrees. It returns a $299 Stripe Checkout link and a booking link for the user to open. The tool charges nothing and sends no email.
