---
title: Pro mode
description: Pro mode makes Slopbot think longer in a web chat. It uses read-only helpers, writes 3 drafts and checks them against each other. It uses 2x usage.
sidebar:
  order: 5.5
---

Pro mode is for hard tasks. Slopbot works longer, can use helpers, and checks 3 drafts before it answers. A Pro answer takes more time and uses more of your [usage](/slopbot/usage-and-limits/) than a normal answer.

## Turn Pro on

- In a [web console](/slopbot/web-console/) chat, turn on the **Pro** switch next to the model and effort picker.
- Slopbot saves the switch for each chat.
- Pro works with each effort level: Low, Medium and Extra.
- Pro is only in web chats for now. It is not in Discord and not in the Bud assistant.

The tooltip in the app says: "Pro thinks longer, uses helpers and checks 3 drafts. It uses 2x usage."

## How a Pro answer works

1. **Working.** Slopbot works on the task. There is no limit on the number of tool steps. It can start up to 4 helpers at the same time for parts of the job. Helpers are read-only. They can read and research, but they cannot change anything.
2. **Drafting.** Slopbot writes 3 drafts.
3. **Judging.** Slopbot checks the 3 drafts against each other.
4. **Wrapping up.** A final pass merges the drafts into one answer.

While Slopbot works, the chat shows "Pro thinking · 3 drafts" and the phase: Working, Drafting, Judging or Wrapping up. You can see the drafts in the run view.

## Usage

Pro uses 2x usage per token for everything in the run. This includes the main work, the helpers, the drafts and the final pass.

## Limits

- A Pro answer stops after 1 hour.
- When you reach your usage limit during a Pro answer, Slopbot stops using tools. This is true for all plans, including the free plan. Slopbot then writes a short final answer from what it has, and says what is not finished.
- Slopbot summarizes long conversations automatically, so Pro can keep going.
