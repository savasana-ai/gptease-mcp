---
name: earnings-deep-dive
description: Explain why a creator's earnings went up or down using GPTease Insights. Use when the user asks why earnings changed, what is driving revenue, or how this month compares with last month.
---

# Earnings deep dive

Use the GPTease MCP tools (read-only, the creator's own data).

1. Call `get_monthly_earnings` for this month against last month by income type.
2. Call `get_transaction_breakdown` with `days: 30` for the biggest purchases and income mix.
3. Call `get_subscriber_stats` with `period: "this_month"` for subscriber flow.
4. If one account or platform explains most of the change, call `get_detailed_earnings` for it.

Answer with the main driver first (for example "tips fell by $120, most of the drop"), then the supporting numbers, then two or three things to try. Use only numbers the tools return.
