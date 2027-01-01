# agent-skills adaptations

This branch is pinned by flexi767/agent-skills. Only `council` is installed.
Rebase it onto upstream `main` to re-pin.

- `council`: delegates must not run test suites, builds, typecheck, type-aware
  lint or local models; the parent runs checks and passes results in the brief.
  Reason: the host resource policy allows one heavy command at a time, and three
  parallel reviewers each running the suite would exhaust memory.
- `council`: delegates run at medium reasoning effort, not high, unless the user
  names a level. Reason: owner, 2026-11-04, to save tokens.
- `council`: default members are Claude Opus, GPT Sol, GPT Astra (owner,
  2026-11-04) and Gemini Neon on Antigravity (owner, 2026-12-03), replacing
  "one flagship per provider".
- `council`: the brief carries caria's rule against reading `~/.config/caria/*.env`
  names (source factory.env only as written, list vault names with
  `bun run cai secret list --no-usernames`). Reason: a delegate may run outside a
  caria checkout, never loads its `AGENTS.md`, and reading decoy env files
  triggers canaries (caria#3219, from the supervisor skill's rule).

Not installed, with reasons: `agent-skills/DECISIONS.md`.
