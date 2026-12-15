# GPTease MCP

Connect your **GPTease Insights** to Claude, ChatGPT, Cursor, VS Code and any app that supports remote MCP servers. Ask about your earnings, subscribers and top fans across your OnlyFans, Fansly and LoyalFans accounts in plain English.

- **Server URL:** `https://gptease.ai/api/mcp` (Streamable HTTP, OAuth 2.1)
- **Docs and prompts:** https://gptease.ai/mcp
- **Read-only.** It cannot read or send messages, see vault media, fan notes or AI fan analysis, or change anything.

This repository holds configuration, a Claude Code plugin, skills and example prompts. The server itself is hosted by GPTease.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=gptease&config=eyJ1cmwiOiJodHRwczovL2dwdGVhc2UuYWkvYXBpL21jcCJ9)
[![Add to VS Code](https://img.shields.io/badge/VS_Code-Add_GPTease-0098FF?logo=visualstudiocode&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=gptease&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fgptease.ai%2Fapi%2Fmcp%22%7D)

## Requirements

A GPTease account with Insights and at least one connected creator account. Each app asks you to sign in to GPTease and click **Allow** once. Disconnect any app in GPTease under **Account settings, Connected apps**.

## Setup

| App | How |
|---|---|
| Claude (web, desktop, mobile) | Settings, Connectors, **Add custom connector**, paste `https://gptease.ai/api/mcp`, Connect |
| ChatGPT | Settings, Apps, Advanced settings, turn on **Developer mode**, create an app with `https://gptease.ai/api/mcp` and OAuth |
| Claude Code | `claude mcp add --transport http gptease https://gptease.ai/api/mcp` then `/mcp` to sign in |
| Claude Code plugin | `claude plugin marketplace add savasana-ai/gptease-mcp` then `claude plugin install gptease@gptease` |
| Cursor | Button above, or `{"mcpServers":{"gptease":{"url":"https://gptease.ai/api/mcp"}}}` in `~/.cursor/mcp.json` |
| VS Code | Button above, or `{"servers":{"gptease":{"type":"http","url":"https://gptease.ai/api/mcp"}}}` in `.vscode/mcp.json` |
| Codex CLI | `codex mcp add gptease --url https://gptease.ai/api/mcp` then `codex mcp login gptease` |
| Gemini CLI | `gemini mcp add --transport http gptease https://gptease.ai/api/mcp` then `/mcp auth gptease` |
| Other | Remote MCP server, Streamable HTTP, URL `https://gptease.ai/api/mcp`, OAuth |

## Tools

All tools are read-only (`readOnlyHint: true`).

| Tool | Returns |
|---|---|
| `get_account_status` | Connected accounts and when each last synced |
| `get_analytics_summary` | Earnings, tips and active subscribers across accounts |
| `get_detailed_earnings` | Earnings for a period, by income type |
| `get_monthly_earnings` | This month against last month |
| `get_daily_earnings` | Day by day earnings, up to 30 days |
| `get_subscriber_stats` | Active, new, renewed and cancelled subscribers |
| `get_top_fans` | Fans ranked by spend |
| `get_transaction_breakdown` | Income by type and biggest purchases |
| `get_recent_transactions` | Latest transactions |
| `get_fan_summary` | One fan's spend and subscription status |

## Example prompts

See [examples/prompts.md](examples/prompts.md). A few to start:

- "Using GPTease, give me a weekly check-in: earnings this week vs last week, new and cancelled subscribers, and my top 5 fans by spend."
- "Using GPTease, compare this month with last month by income type and tell me what caused the change."
- "Using GPTease, put my daily earnings for the last 30 days in a table with date, gross and net."

## Let your AI set it up

Paste this into Claude Code, Cursor or Codex:

> Add the GPTease MCP server to this app. It is a remote Streamable HTTP server at https://gptease.ai/api/mcp that uses OAuth. Use this app's own command or config file to add it, then tell me how to sign in.

## Security and privacy

- Every request is tied to your GPTease sign-in and reads only your own connected accounts.
- Only Claude, ChatGPT and apps running on your own computer can connect.
- Report security issues to support@gptease.ai. See [SECURITY.md](SECURITY.md).
- Privacy policy: https://gptease.ai/privacy-policy

GPTease is for adults (18+) and does not host or distribute adult content.

## License

The files in this repository are under the [Apache 2.0 License](LICENSE). The GPTease service is subject to the [GPTease Terms of Service](https://gptease.ai/tos).
