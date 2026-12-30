---
title: For security teams
description: How to check what coding agents did, limit what they may do, and keep a record.
audience: security
---
SessionCost gives you two tools. **The report** shows what an agent did in a chat, afterwards. **The guard** checks each step
before it runs. Both run on the developer's computer, use no AI model and send no code or chats anywhere.

:::caution[Scope]
The guard is an extra layer, not a sandbox. Use it with your other controls. See
[what it cannot do](/sessioncost-help/guard/checks/#what-it-cannot-do).
:::

## See what an agent did

1. Build the report: say **"show my report"** in the chat, or run `sessioncost <chat id>` later (`sessioncost list` shows
   the ids).
2. Open **Trace & risk map**. Risky steps are marked, and a line shows when a step followed content from outside.
3. Use **Export Excel** for a list to work through.

## Send findings to your tools

```sh
sessioncost 3f2a9c1e --sarif findings.sarif --no-open
```

The file is SARIF 2.1.0, which GitHub code scanning and most viewers read. More:
[Exports](/sessioncost-help/reference/exports/#sarif).

## Set it up for a team

| You want | Run on each computer |
|---|---|
| A fixed version | `python -m pip install sessioncost==1.2.12`, then `python -m sessioncost setup` |
| No network use at all | `python -m sessioncost setup --offline` |
| More questions, and outside content distrusted for the whole chat | `sessioncost guard on strict` |
| Every changing step asks unless you listed it | `sessioncost guard allow-list on` |
| Everything stops if the guard itself fails | `sessioncost guard fail-closed on` |
| Checks at commit and push too, also without an agent | `sessioncost guard git on`, in the repository |

Expected steps go in `.sessioncost-allow` in the project:
[Allow steps in a project](/sessioncost-help/how/files-and-settings/#allow-steps-in-a-project).

## What it helps with

| Worry | What the guard does |
|---|---|
| Keys in the chat, a commit or a web address | Stops them, or asks |
| A page or file with hidden instructions | Stops risky steps that follow it |
| Invented or changed packages, plugins and tool servers | Asks before the risky ones |
| Lost work or rewritten history | Asks, or stops it |
| The agent switching the guard off | Stops it; only the user can |

The threats, their OWASP numbers and the limits:
[threat model](https://github.com/kish21/sessioncost/blob/main/docs/security/THREAT-MODEL.md).

## Keep a record

- Every decision is written to a log on that computer, and the report shows if a log was changed afterwards.
- `sessioncost guard report` makes one page for all chats and agents. Add `--json` for the numbers.
- A program running with the user's rights could still rewrite a log. If you need proof against that, copy the logs to
  another place.

## Try it

Use a test folder with made-up keys: [Try it in five minutes](/sessioncost-help/use/stay-safe/#try-it-in-five-minutes).
