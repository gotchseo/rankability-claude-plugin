# Rankability for Claude

Rankability helps business owners, in-house marketing teams, consultants, and agencies track and improve AI search visibility. This plugin connects Claude to your Rankability account so you can review how your business or clients appear in Google and AI platforms, find competitor citation gaps, create and refresh content, review technical issues, and share measured progress.

## What's included

- **Rankability connector** (`https://app.rankability.com/mcp`): your clients, Tracker measurements, Agent Analytics, live agent readiness checks, Copywriter, Page Auditor, Site Auditor, Search Console data, Search Intelligence, Prospector, publishing drafts and Serena.
- **Skills**
  - `local-category-campaign`: run a multi-week campaign to make a client the business Google Maps, Google and AI answers name for one category in one city, with a campaign record in Rankability, a Week 0 benchmark, audits, competitor gaps and weekly check-ins.
  - `ai-visibility-benchmark`: set a baseline for a client's money queries across AI engines and Google, or report where it stands.
  - `agent-readiness-audit`: check whether AI crawlers and autonomous agents can access key pages via `robots.txt` and `/llms.txt`, pair with saved (or approved) Page Auditor agent-readiness checks, and list the top fixes.
  - `agent-analytics-review`: review independent saved server/CDN crawler requests, Tracker citations and GA4 AI Assistant traffic/outcomes for a client, highlighting `4xx`/`5xx` friction and coverage gaps.
  - `competitor-citation-gap`: find where AI answers cite competitors instead of your client and brief the content to close the gap.
  - `refresh-decaying-page`: find a page losing clicks and produce an updated draft to reclaim it.
  - `technical-triage`: crawl a site and turn findings into a short, prioritized fix list.
  - `monthly-client-report`: assemble a client-ready monthly report from measured data.
  - `ai-visibility-to-website-pr`: turn one measured opportunity into a reviewed website pull request (Claude Code).

## Use it

1. Add the plugin, open its **Connectors** tab, and connect Rankability. You sign in with your Rankability account and approve the requested scopes.
2. Ask in plain language, for example: "How visible is Acme Plumbing in ChatGPT and AI Overviews?", "Check whether Acme Plumbing blocks AI agents on its pricing and service pages", "Review last month's Agent Analytics for Acme", or "Build this month's report for Acme."
3. Claude reads saved data first. Before anything that uses your Rankability usage allowance (scans, research, crawls, audits, content generation), Claude shows the usage impact and waits for your approval.

A Rankability account is required. Start at [rankability.com](https://www.rankability.com).

### Install

Rankability's hosted MCP server (`https://app.rankability.com/mcp`) is available in the Claude connector directory. To install this plugin (which bundles the connector plus the skills above) directly from GitHub:

- **Claude (web, desktop, Cowork):** Customize, Plugins, Add, Add marketplace, then enter `https://github.com/gotchseo/rankability-claude-plugin`.
- **Claude Code:** `/plugin marketplace add gotchseo/rankability-claude-plugin`, then `/plugin install rankability@rankability`.

## Data and privacy

This plugin contains only instructions and a reference to Rankability's hosted server. It runs no local code and sends data to no other destination. When you use it, Claude sends your requests and the parameters of each tool call (for example client names, domains, keywords and page URLs) to `app.rankability.com` under your Rankability account, and receives your Rankability data in return. Access is granted by OAuth and can be revoked in Rankability under Settings, Connected apps. Rankability's handling of this data is described in its [privacy policy](https://www.rankability.com/privacy/) and [terms](https://www.rankability.com/terms/).

## Support

- [Documentation](https://help.rankability.com/api/mcp-getting-started)
- [Help center](https://help.rankability.com)
- Email: support@rankability.com
