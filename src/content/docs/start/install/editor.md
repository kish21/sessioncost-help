---
title: Editor extension (VS Code, Cursor, Antigravity)
description: SessionCost in the status bar of VS Code, Cursor and Antigravity - the guard, and the tokens and cost of this folder's newest chat.
audience: everyone
---

The extension shows SessionCost in your editor's status bar, for example:

`🛡 Guard on · fix the login · 84k tokens · $0.62`

- **Status bar:** the guard, and the name, tokens and cost of this folder's newest chat, from any of the five agents. Hover
  over it for details.
- **Chat size:** when a chat grows long it says so, for example "chat size 273k, time for a handover". This is the limit
  for a handover, not how much room your agent has left.
- **Amber** means it needs you: a step was stopped, a chat is long, or SessionCost is not set up.
- **Pop-up** when the guard stops or asks about a step, with **Show** for the guard report.
- **Click it** for the menu: open the report, open the Insights dashboard, token tips on or off, fix token waste, undo the last fix, guard on or
  off, the guard report, the handover, prices, set up your agents, update, and uninstall.
- **Auto-refresh on upgrade:** when the extension updates, it automatically refreshes configured skills across your agents.

## Install

1. Open the Extensions view and search for **SessionCost** (VS Code uses the Visual Studio Marketplace; Cursor and
   Antigravity use Open VSX).
2. Click **Install**. The first time, it asks to install the SessionCost tool into its own folder
   (`~/.sessioncost/editor`). It needs the internet once, and no separate Python or Node.
3. Click **SessionCost** in the status bar, then **Set up your agents**, to add `/sessioncost` and the guard to your
   agents.

When the extension updates, it updates its SessionCost to the same version; the status bar says **Updating
SessionCost…** until it is done (about a minute). VS Code, Cursor and Antigravity share this one copy: an editor whose
extension is older uses the newer copy as it is and never puts an older one back. If you already installed SessionCost
another way (one-line install, npm, Python or the Claude Code plugin), that keeps working; both use the same data in
`~/.sessioncost`.

## Fix token waste

**Fix token waste** first shows the changes for the chat in the status bar. Only after you say yes does it apply
them, after a backup, to that same chat. **Undo the last fix** puts the files back.

## Several folders in one window

The status bar shows the chat of the folder your open file is in. Opening a file in another folder switches it at
once.

## Remove it

Click **SessionCost** in the status bar → **Uninstall** (choose **Uninstall** for a clean delete, or **Uninstall with backup** to save a copy in your home folder first), then uninstall the **SessionCost** extension from the **Extensions** panel and restart your editor. Or say **"remove SessionCost"** in any chat for the terminal command. Full guide: [Uninstall SessionCost](/sessioncost-help/start/uninstall/).

## Settings

| Setting | Default | What it does |
|---|---|---|
| `sessioncost.refreshSeconds` | 10 | How often the status bar checks whether the chat or the guard changed. It asks SessionCost again only when something changed, and only while the window has focus. |
| `sessioncost.notifyGuard` | on | The pop-up when the guard stops or asks about a step. |

## Privacy

Everything runs on this computer. The extension runs SessionCost, which reads your agents' chat logs here and never sends
them anywhere. [When it goes online](/sessioncost-help/how/security/#when-it-goes-online).
