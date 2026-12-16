---
name: agent-readiness-audit
description: Check whether AI crawlers and autonomous agents can reach and read a client's key pages using Rankability's live robots.txt and /llms.txt check plus saved (or approved) Page Auditor agent-readiness findings. Use when the user asks if a site is agent-ready, whether AI bots are blocked, about robots.txt or /llms.txt for AI agents, or how to prepare a site for B2A (business-to-agent) discovery.
---

# Audit AI agent readiness

Outcome: a clear readout of which AI crawlers and autonomous agents can access the client's site, what `/llms.txt` and existing page-level readiness checks show, and the top five fixes ranked by impact.

## 1. Find the client and scope

1. Resolve the client with the Rankability connector's `resolve_client`. If several candidates match, ask which one.
2. Call `get_client_overview` if you need the client's primary domain or workspace context.
3. Confirm the relative paths to check. Start with `/` plus up to three high-intent paths the user names or that exist on the site (for example `/pricing`, `/about`, a core product/service page, or `/contact`).

## 2. Run the read-only live access check

1. Call `check_agent_readiness` for the client's `client_id` on `/` and each selected relative `path`. This performs a read-only live check of `robots.txt` and `/llms.txt` across 31 AI crawlers and autonomous agents; it makes no writes and consumes no usage allowance.
2. Group results by access outcome (allowed, blocked, not specified) and crawler role (search/retrieval, user-triggered agent, training) as returned by the tool. Never collapse an allowed training bot and a blocked retrieval/user agent together.

## 3. Check existing page-level and site-level audits first

1. Call `page_audit_list` with the `client_id` (and `status: "complete"`, `view: "compact"`, small `limit`). If a completed audit exists for one of the target URLs and is recent enough for the user's request, call `page_audit_get` with `audit_id` and `view: "full"` and read its `agent_readiness` subtree (such as HTML/SSR parity, WAF/edge-block separation, `Content-Signal`, Markdown negotiation, `Link` headers, and structured data).
2. Optionally call `site_audit_list` with `client_id`. If a recent completed crawl exists, call `site_audit_get` with `view: "summary"` to note site-wide crawl or indexability blockers without launching a new crawl.
3. Only if the user asks for a deeper page-level audit on a URL that lacks a recent one: follow **Usage approval** below before calling `page_audit_run` with `url`, the agreed target `keyword`, `client_id`, `confirm_usage: true`, and a stable `idempotency_key`. Poll `page_audit_get` with `view: "status"` until terminal, then fetch `view: "full"`.

## 4. Boundaries and honesty rules

- `check_agent_readiness` tests `robots.txt` rules and `/llms.txt` availability across 31 declared crawlers and agents. It does **not** verify how a CDN/WAF responds to browser-mimicking personal agents, whether RFC 9421 HTTP message signatures validate cryptographically, or whether a checkout/booking form works end to end.
- Keep `robots.txt` rules separate from edge/WAF blocks. A page allowed in `robots.txt` can still be challenged or blocked at the CDN or origin.
- Never report an unchecked path, unavailable source, or failed fetch as "passing", "blocked", or "zero issues".
- Do not promise that allowing a crawler or adding `/llms.txt` will make an AI assistant cite or recommend the client.

## Output

- **Headline:** one or two sentences summarizing access status and the highest-impact blocker.
- **Crawler & `/llms.txt` access:** table of checked paths, `/llms.txt` status, and any blocked or restricted crawlers/agents (with their role).
- **Page-level agent readiness:** findings from saved or newly approved Page Auditor runs (include the audit date). Omit if none were run and state that clearly under **Not checked**.
- **Top five fixes:** for each, the issue, why it matters for AI crawlers/agents, exact path or URL, evidence, and who can fix it (developer, CMS settings, or content editor).
- **Not checked:** paths not tested, URLs without a recent Page Auditor run, browser-mimicking personal agents, and any edge/WAF or checkout behavior not verified.

## Usage approval

`check_agent_readiness`, `page_audit_list`, `page_audit_get`, `site_audit_list`, and `site_audit_get` are read-only. Before calling `page_audit_run` (or any other on-demand audit, crawl, or scan): call `get_usage_and_limits` and `estimate_usage_impact` for the exact operation (`page_audit_run`), show the impact level and remaining usage window in the terms the tools return, and ask for approval. Only then pass `confirm_usage: true` with a stable `idempotency_key`. Do not convert usage into money. If a limit is reached, report `retry_at` and stop.
