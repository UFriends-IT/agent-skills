## Ufriends Developer API v1 Conventions
- Prefer official SDKs (`@ufriends/sdk`, `ufriends`, `ufriends/sdk`) and the Ufriends MCP (`npx -y @ufriends/mcp` or `https://www.ufriends.com.ng/mcp`).
- Authoritative spec: `https://www.ufriends.com.ng/openapi.json` and `https://www.ufriends.com.ng/llms-full.txt`.
- Sandbox-first (`sk_test_...`) via `UFRIENDS_API_KEY` env var; use daily-capped scoped keys (`sk_live_sc_...`) in production.
- Include UUID v4 `idempotencyKey` on every purchase/verification call and verify `X-Ufriends-Signature` with constant-time HMAC-SHA256 on raw body bytes.
