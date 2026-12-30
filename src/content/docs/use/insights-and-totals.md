---
title: Insights, weekly summary, and totals
description: Compare agents, projects, waste, safety, and monthly budgets across every chat on your computer — completely offline.
audience: everyone
---

Single-chat reports (`/sessioncost`) show where one chat's tokens went. When you want the bigger picture across **all your projects and all five agents** (Claude Code, Codex, Cursor, Antigravity, and GitHub Copilot), SessionCost has three cross-session views — all computed locally from your logs with zero network calls and no AI model.

## Insights dashboard

Compare every agent, project, waste pattern, and LiveGuard safety stat side by side in one offline dashboard (`~/.sessioncost/reports/insights.html`).

- **In a chat:** say **"show my insights"** or **"compare my agents"** (or type `/sessioncost insights`).
- **In a terminal:**

```sh
sessioncost insights                    # terminal summary + opens insights.html
sessioncost insights --days 30          # last 30 days only
sessioncost insights --project my-app   # filter to one project
sessioncost insights --agent claude     # filter to one agent
sessioncost insights --json             # structured JSON for scripts or agent summaries
sessioncost insights --no-open          # write HTML without opening the browser
```

Every number in the dashboard links down to the underlying sessions, and repeat runs use a local per-session summary cache so only new or changed chats are re-parsed.

## Weekly summary

See how **this week compares with last week** across all projects: total spend, waste share, the top 3 wastes ranked by dollar/token impact, and whether your applied fixes actually reduced waste.

- **In a chat:** say **"how was my week?"** or **"show my weekly summary"** (or type `/sessioncost week`).
- **In a terminal:**

```sh
sessioncost week                        # last 7 days vs the 7 days before + week.html
sessioncost week --week 2026-W11        # specific ISO week vs the week before
sessioncost week --project my-app       # filter to one project
sessioncost week --json                 # structured JSON on stdout
```

## Totals and budgets

Track spend by **project, team, agent, model, and week**, set monthly dollar budgets, and export spreadsheet-ready CSV or HTML reports.

```sh
sessioncost totals                              # terminal summary + totals.html
sessioncost totals --days 30                    # last 30 days
sessioncost totals --csv spend.csv              # spreadsheet-ready CSV (UTF-8 BOM)
sessioncost totals --json                       # structured JSON on stdout
sessioncost totals budget my-app 50             # set a $50/month budget for my-app
sessioncost totals budget --team-file team.json # use a shared org budgets file
```

Need cloud provider pricing (AWS Bedrock, Google Vertex AI, Azure Foundry) or service tiers (`batch`, `priority`, `flex`, `fast`)? See [Cloud providers, service tiers, and regions](/sessioncost-help/reference/money/#cloud-providers-service-tiers-and-regions).
