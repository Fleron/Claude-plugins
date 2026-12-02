---
name: feature-planning
description: "Use when the user wants to be interviewed about an idea, asks to grill them, wants a detailed spec, plan or issue written before any code, or says feature-planning. Also use before starting any feature or non-trivial change that has no plan yet."
---

# Feature planning

Write no code and change no files until the plan is recorded. `Explore` the repo before asking anything the code can answer.

## Method

Interview until shared understanding. Each round: about five questions aimed at the biggest unknowns right now, numbered, each with your recommended answer. Wait for the answers, then recompute what is still unknown and ask the next round. A question that depends on an answer still open belongs to a later round.

```
❓ **Q1** - **<title>**: <question, with options where they exist>

➡️ <recommended answer>
```

Use `AskUserQuestion` for anything that reduces to discrete options. Facts come from the repo or a sub-agent, never from the user. Decisions are the user's. Push back on scope, offer two or three approaches with trade-offs, lead with your recommendation. Done when nothing is left silently assumed.

Keep the feature outcomes in mind while establishing the implementation approach, including the data model, data flow, and major architectural patterns. Resolve the decisions that shape the implementation without prescribing low-level details.

Ground that approach in the current flow: who owns the data and state, where it enters and changes, and which existing mechanisms can carry the new behaviour. Agree on the smallest coherent change and its verification before implementation. If discovery changes a major architectural boundary or the agreed scope, revisit that direction before expanding the work. Verify the intended repository and branch immediately before the first implementation mutation.

For changed collection reads, settle the semantics in the record: who owns the fields used
for filtering and ordering, where filtering, ordering and cursor selection happen, and what
bounds the work per request. Distinguish a page or batch size from a total-data limit and state
where any total-data limit is enforced and why it is a product requirement. Do not introduce
an unagreed customer-data cap to avoid paging. If the current boundary forces a workaround, compare
repairing the owner or contract before choosing it.

Then dispatch the `plan-reviewer` agent. Loop until it replies `approved, no blocking issues`. Then human approval.

## Output

Present the plan in chat as a decision record. It is read by the user, who was there, and by a
capable implementer who reads the code. It records what was decided and why, not instructions.

```markdown
# <feature name>: decisions

**Goal:** what changes for whom, and why, in one or two sentences.

## What you set
- <decision the user made, in their words> — <cost accepted, if any>

## What came up
- <question, finding or pushback from research, discussion or review> — <how it was settled and why>

## Agreed details
Names, patterns, structure, schema, contracts and UI validated together. Link approved
artifacts (mocks, schema, contracts) instead of re-pasting them; quote exact names and text only
where they were agreed.

## Needs your call
- <open decision> — <recommendation and its cost>

## Your validation
What the user checks themselves before it ships: the changes they review by hand (for example
contracts, database schema and package or dependency changes), UI proof for every UI change, and
any behaviour they want to see working.
```

Writing rules:

- **Record, don't instruct.** No file inventories, step lists, test commands or tours of the
  repo. The implementer finds those in the code.
- **The user's own words** for what they stated or set. Mark anything you assumed and they did not
  confirm as an assumption.
- **Every accepted cost is named** next to its decision. A cost buried in prose reads as settled.
- **Omit empty sections.** No "Needs your call" when nothing is open.
- **Ask what they validate** when it is not already known for this repo; don't invent a checklist.

## Record

After approval, `AskUserQuestion`: record the plan locally in `docs/tasks/<yyyy-mm-dd>-<slug>.md`, on a GitHub issue or milestone with `gh`, or not at all. Do that, then stop. Implementation is a separate decision.
