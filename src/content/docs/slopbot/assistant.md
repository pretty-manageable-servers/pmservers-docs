---
title: Assistant (Bud)
description: Bud is an opt-in assistant that wakes on a timer, on your Discord mentions and on your connectors. Learn what it reads, how sprouts and approvals work, the limits, and how to turn it off.
sidebar:
  order: 9
---

Bud is a personal assistant in Slopbot. It is off until you turn it on. When it is on, Bud can wake up on its own and work on goals you have approved. Each goal is a **sprout**.

## What Bud reads

Bud reads only these things:

- Its timer. A sprout wakes on the interval it was approved with, never more often than the [limit](#limits).
- Messages in a Discord server that @mention you, plus the 5 messages before each mention.
- Your personal connectors. You add them in **Settings > Bud** in the web console.

Bud never watches whole channels.

## Sprouts

A sprout is a goal that Bud works on over time, for example "check my open pull requests each morning and tell me what needs review."

Bud proposes a sprout. It does nothing for it until you approve it. You see proposals on the Bud page in the web console. When you approve a sprout, you also approve how often it wakes. You can pause, change or cancel a sprout at any time.

## Reads and approvals

Bud runs reads freely. A read looks at something and does not change it. Before Bud makes a write, such as sending a message or changing a connected service, it asks you first.

When Bud asks, you get an approval with three choices:

- **Approve** runs this one write.
- **Deny** stops this write.
- **Always allow** approves this write and sets the sprout's rule for that tool to allow.

You can answer an approval in the console or in a DM from Bud. An approval you do not answer expires after the approval lifetime set by the PMServers team.

### Rules for each sprout

Each sprout has a rule for each tool it can use. A rule is one of:

- **Allow** runs the tool without asking.
- **Ask** asks you before each use.
- **Block** never runs the tool.

Reads are set to allow and writes are set to ask when a sprout starts. You can change any rule in the sprout's settings.

## Limits

These are the default limits. The PMServers team can change them.

- A user can have up to 5 active sprouts.
- A sprout can wake at most once every 60 minutes.
- Each wake counts toward your [usage limits](/slopbot/usage-and-limits/), like any other work that Slopbot does for you.

When you reach a usage limit, Bud pauses your sprouts until the window resets. The sprouts stay approved, and they start again after the reset.

## Turn Bud off

You can turn Bud off in **Settings > Bud** in the web console.

A server admin can also turn off Bud's wakes on mentions in a server with the `assistant_mentions` server setting.
