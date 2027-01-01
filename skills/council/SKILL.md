---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before auditing, address outstanding PR comments, fix known issues, and run
checks (skip fixes to code being replaced).

Bring in four delegates to help with the user's request, usually for review
or feedback, at medium reasoning effort unless the user names another level.
If the user's instructions name council members, use those. Otherwise the
council is Claude Opus (latest), GPT Sol (latest), DeepSeek (latest Pro, on the
OpenCode provider) and Gemini Neon (latest, on the Antigravity provider).

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If a council
member is unavailable, report it instead of substituting.

Give each delegate the request and relevant context. When the brief gives a
delegate a way to use `~/.config/caria/*.env`, or whenever it might reach for
one, carry these lines in it word for word:

> Source `~/.config/caria/factory.env` only as written in this brief. Never
> read, `cat`, `cut`, `awk` or `grep` it to list its variable names: those
> files hold secrets, and reading decoys triggers canaries. For vault names run
> `bun run cai secret list --no-usernames`.

A delegate may run outside a caria checkout and never load its `AGENTS.md`. For review or feedback,
keep their work read-only. Delegates do not run test suites, builds,
typecheck, type-aware lint, or local models: the host allows one heavy command
at a time. Run the relevant checks yourself before each round and put the
results in the brief. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

## Running rounds

- Verify findings as they arrive. Wait for all reviewers on the same checkout
  before editing. Treat late non-blocking results as unscored feedback.
- For reviews or `council N`, request scores out of 10. Flag redundant tests
  and accept verification proof for narrow fixes, UI polish and exotic edges.
- Fix real bugs and request fresh rounds until everyone reaches the requested
  score or is satisfied. Count each full pass as one round.
- Avoid extra tests or helpers just to chase scores. Stop and check with the
  user if review changes would grow the PR substantially.

## Reporting

Report results in the thread. For an open PR, edit its description and put
the table before the final attribution line. Do not post a comment.

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
| DeepSeek Pro | 7/10 | 9/10 |
| Gemini Neon | 8/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
