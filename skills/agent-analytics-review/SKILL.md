---
name: agent-analytics-review
description: Review Rankability Agent Analytics for a client across saved server/CDN crawler requests, Tracker citations, and GA4 AI Assistant traffic and outcomes. Use when the user asks which AI bots or agents are crawling a site, whether AI crawlers are hitting 4xx/5xx errors, how crawler activity sits beside citations or GA4 AI referrals, or wants a monthly Agent Analytics summary.
---

# Review Agent Analytics

Outcome: an accurate readout of AI crawler and autonomous agent request activity for a defined window, shown alongside (not merged with) saved Tracker citations and GA4 AI Assistant traffic, plus the next three actions.

All tools used by this skill are read-only and start no collection, scans, or paid log analyses.

## 1. Find the client and inspect the catalog

1. Resolve the client with the Rankability connector's `resolve_client`. If several candidates match, ask which one.
2. Call `get_agent_analytics_catalog` with `client_id`. Check:
   - the owned site and collection status;
   - available saved log analyses (`runId` values and date coverage);
   - whether buffered live logs are waiting without an analyzed run;
   - the GA4 outcome catalog (and whether GA4 is connected).
3. If multiple saved log analyses exist, choose **one** relevant `runId` (typically the latest non-overlapping run covering the requested window; ask the user if ambiguous) so overlapping uploads are never double-counted.
4. If live logs are buffered but have not been analyzed yet, state plainly that this connector does not trigger log analyses and that the user needs to run **Analyze buffered logs** in the Rankability app (Agent Analytics) to include them. Never expose or invent ingest tokens.

## 2. Read the analytics window

1. Agree the `start` and `end` dates (`YYYY-MM-DD`). If the user did not specify a range, default to the last 30 complete days and state the exact dates.
2. Call `get_agent_analytics` with `client_id`, `start`, `end`, `comparison: "previous"`, and `runId` (when a saved log analysis was selected). Choose `grouping: "daily"` (or `"weekly"`/`"monthly"` for longer ranges).
3. Run focused follow-up calls only where needed:
   - filter `status: "4xx"` and/or `status: "5xx"` to surface broken or blocked URLs;
   - filter by `purpose` (`user`, `agent`, `index`, `train`, `other`), `operator`, `crawler`, `verification` (`verified`, `unverified`, `spoofed`, `unknown`), or `page` / `pageOp` to inspect a specific pattern.
4. If specific paths show `4xx` blocks or missing access from known crawlers, optionally call `check_agent_readiness` (read-only) on those relative paths to verify whether `robots.txt` blocks them.

## 3. Reading measurements honestly

- **Three independent sources:** saved server/CDN requests, saved Tracker citations, and GA4 AI Assistant sessions/outcomes/revenue are reported **independently**. A crawler request does not prove it caused a citation, a visit, or a conversion. Never claim causal attribution across them.
- **Request-only filters:** `purpose`, `crawler`, `verification`, and `status` filter request logs **only**—they never filter Tracker citations or GA4 numbers. State that clearly whenever summarizing a filtered request call.
- **Verification labels:** report `verified`, `unverified`, `spoofed`, and `unknown` counts as returned. Do not claim cryptographic RFC 9421 Ed25519 signature verification unless the tool explicitly confirms it.
- **WordPress log scope:** if the site collects logs through the opt-in Rankability WordPress plugin, note that it records origin PHP hits only; cached edge or static responses may not appear.
- **Missing data is not zero:** explicitly report unavailable sources (for example, no log analysis run or GA4 not connected), sampling, coverage gaps, unmapped operators, and `comparison` absence. Never turn missing or unavailable data into zero.

## Output

- **Headline:** one or two sentences naming the exact date range, selected log analysis (`runId` or label), and the single most notable finding.
- **Crawler & agent requests:** totals and previous-period comparison (when available), broken down by `purpose`, top `operator`/`crawler`, `verification`, and HTTP status class (`2xx`/`3xx`/`4xx`/`5xx`).
- **Errors & friction:** top `4xx`/`5xx` URLs and any matching `robots.txt` blocks found via `check_agent_readiness`.
- **Independent signals (same window):** saved Tracker citations and GA4 AI Assistant traffic/outcomes reported separately alongside the request summary, with no causal claim connecting them.
- **Next three actions:** concrete fixes (for example fixing `404`/`5xx` responses on high-value URLs, updating `robots.txt` or CDN rules, or running **Analyze buffered logs** in the app).
- **Data & coverage notes:** selected `runId`, unavailable sources, unanalyzed buffered logs, sampling, coverage gaps, and unmapped operators.
