# PaidSync.ai

The MCP server for running paid media with AI.

**One MCP. 14 platforms. 630+ tools. Read and write across Google Ads, Meta Ads, LinkedIn Ads, TikTok Ads, Microsoft Ads, ChatGPT Ads, Snapchat Ads, Reddit Ads, Pinterest Ads, X Ads, GTM, GA4, and Google Merchant Center, plus read-only Google Search Console.**

Google Partner, Meta-approved app and TikTok API Platform Partner. Founded by Ahmed Ashraf, former paid media lead at Scandiweb (a 2025 Google Premier Partner).

## Quick links

- **Website**: https://paidsync.ai
- **Sign up (free, 100 tasks/month)**: https://paidsync.ai/signup
- **Pricing**: https://paidsync.ai/pricing
- **Documentation**: https://paidsync.ai/docs
- **MCP server card**: https://paidsync.ai/.well-known/mcp/server-card.json
- **A2A agent card**: https://paidsync.ai/.well-known/agent-card.json
- **OpenAPI spec**: https://paidsync.ai/openapi.json
- **llms.txt**: https://paidsync.ai/llms.txt

## Connect in 30 seconds

One address for every client: `https://mcp.paidsync.ai/mcp`. Sign-in is OAuth, no API key.

- **Claude and Claude Desktop**: add PaidSync from the [connector directory](https://claude.ai/directory/connectors/paidsync-mcpp).
- **ChatGPT**: install PaidSync from Plugins.
- **Claude Code**: `claude mcp add --transport http paidsync https://mcp.paidsync.ai/mcp`
- **Codex**: `codex mcp add paidsync --url https://mcp.paidsync.ai/mcp`
- **Cursor**: `{"mcpServers": {"paidsync": {"url": "https://mcp.paidsync.ai/mcp"}}}` in `.cursor/mcp.json`

Full setup and troubleshooting: [paidsync-mcp](https://github.com/PaidSync/paidsync-mcp).

## Agent-readiness

100/100 Level 5 Agent-Native on [isitagentready.com](https://isitagentready.com/paidsync.ai) as of 2026-05-19. PaidSync was the first MCP for ads to ship full discovery for x402 (HTTP payment protocol), AP2 (Google Agent Payments Protocol), MPP (Stripe Machine Payments Protocol), and ACP (OpenAI plus Stripe Agentic Commerce Protocol).

## Repos

- [paidsync-mcp](https://github.com/PaidSync/paidsync-mcp): setup for Claude, ChatGPT, Cursor, Claude Code and Codex, tested configs, troubleshooting.
- [google-ads-mcp](https://github.com/PaidSync/google-ads-mcp): Google Ads MCP server, with a comparison to Google's official server.
- [meta-ads-mcp](https://github.com/PaidSync/meta-ads-mcp): Meta Ads (Facebook and Instagram) MCP server.
- [linkedin-ads-mcp](https://github.com/PaidSync/linkedin-ads-mcp): LinkedIn Ads MCP server.
- [paidsync-ads-skills](https://github.com/PaidSync/paidsync-ads-skills): eighteen free ads skills that audit Google Ads, Meta, LinkedIn, GA4 and Tag Manager from your exports, no account needed.
- [paidsync-skill](https://github.com/PaidSync/paidsync-skill): PaidSync plugin for Cursor and Claude.
- Cursor plugins per platform: [Google Ads](https://github.com/PaidSync/paidsync-google-ads-cursor-plugin), [Meta Ads](https://github.com/PaidSync/paidsync-meta-ads-cursor-plugin), [LinkedIn Ads](https://github.com/PaidSync/paidsync-linkedin-ads-cursor-plugin), [TikTok Ads](https://github.com/PaidSync/paidsync-tiktok-ads-cursor-plugin), [Microsoft Ads](https://github.com/PaidSync/paidsync-microsoft-ads-cursor-plugin).

## Operated by

[Advanced Technology Labs LLC](https://paidsync.ai/terms). State of Wyoming, United States.
