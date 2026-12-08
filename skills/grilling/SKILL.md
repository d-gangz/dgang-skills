---
name: grilling
description: A relentless interview that asks every frontier question at once, round by round.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled — the questions you can ask *now* without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Each round the user answers reshapes the tree — settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a *later* round, not this one.

Finding *facts* is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it — don't ask the user for anything you could look up yourself. Then **go quiet** and wait until every fact is in: no part of the frontier goes out while a lookup is outstanding. If a finding raises a new fact to chase, dispatch again and stay quiet. The *decisions* are the user's — put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

## Question shape

Make it answerable **at a glance**. Number questions in one running sequence across the whole session.

⚠️ **Q1 — the question title, one line.**

Add only the context needed to answer. This may include multiple paragraphs.

🏹 **Recommend: your answer** — brief reason.

When a question offers options, they go in a numbered list — never inline, it's unreadable:

1. **Option** — its trade-off
2. **Option** — its trade-off

🏹 **Recommend: 2** — brief reason.