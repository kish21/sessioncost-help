---
title: Security and privacy
description: What SessionCost reads and keeps, when it goes online, what the guard helps with and what it does not, and how to report a problem.
audience: everyone
---
## What it reads, keeps and sends

- It reads your agents' own chat logs **on your computer**. Reports and logs are files on your computer.
- It calls **no AI model** and collects **no usage data**. Your code and chats are never sent anywhere.
- Keys it recognises in a command are shown as **[secret hidden]** in the report.

Where each file is: [Files and settings](/sessioncost-help/how/files-and-settings/).

## When it goes online

| When | What is sent | Turn it off |
|---|---|---|
| Once a day, to see if a new version is out | nothing about you or your chats | "turn token tips off" |
| When your agent installs a public package, to see how old it is | the package's name, to PyPI or npm. Private packages are left out | `sessioncost guard fresh-releases off` |
| When you update SessionCost or its prices yourself | nothing about you or your chats | it runs only when you ask |

**No network at all:** `sessioncost setup --offline`, or `sessioncost guard offline on`, turns all of these off.

## What the guard helps with

- keys and logins leaking into the chat, a commit or the network
- pages and files with hidden instructions for your agent
- code from the internet that nobody has read
- lost work: force-pushes, deletes, wiped folders
- your agent switching off its own controls

What it stops and asks about: [What the guard checks](/sessioncost-help/guard/checks/).

## What it does not do

The guard is an extra layer, not a sandbox. It cannot stop malware already running on your computer, code written to
hide what it does, or steps your agent does not show it. Use it together with your agent's own permissions, and a sandbox
where the work needs one.

## How we test

Before each release, automated tests send safe and dangerous steps to the guard in the form each of the five agents uses.
We also run real chats in the agents by hand.

## Report a security problem

Please report security problems privately, not in a public issue: on GitHub, open the **Security** tab of
[the SessionCost repository](https://github.com/kish21/sessioncost) and choose **Report a vulnerability**. You will get
an answer within a few days. Only the latest release is supported.

For security reviewers: [SECURITY.md](https://github.com/kish21/sessioncost/blob/main/SECURITY.md) and the
[threat model](https://github.com/kish21/sessioncost/blob/main/docs/security/THREAT-MODEL.md).

SessionCost is free and open source under the [MIT license](https://github.com/kish21/sessioncost/blob/main/LICENSE).
