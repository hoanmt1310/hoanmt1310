# Hi, I build small systems for coordinating coding agents

I run more than one coding agent on real projects, and the hard part turned
out not to be prompting — it was coordination: routing tasks to the agent
that fits, locking write scope so agents do not overwrite each other,
verifying "done" with evidence instead of trust, and keeping quota spend
visible per session.

## Current focus

- **Multi-Agent Coordination Kit (free sample):** a Markdown-first operating
  loop for solo developers running two or more coding agents — routing
  matrix, one-writer busy locks, brief/report templates, quota guardrails,
  and evidence checklists.
  Sample repository: https://github.com/hoanmt1310/multi-agent-coordination-kit
- Practical templates and checklists that work in any repo, with any agents
  that can read Markdown.

I also run a personal Telegram assistant and home-lab automation; the black cat is its mascot and now supervises this profile.

## Honest status

I am validating whether a paid full version of the kit is worth building.
**It does not exist yet**, and there is nothing to buy. The free sample is
the whole offer right now; feedback on where the loop breaks in real
workflows is what decides whether a full version happens.

No invented users, revenue, or testimonials here — if it is not in a public
repository, I am not claiming it.

## How I work

- Rules, current state, handoff detail, and history in separate files, so
  agents stop reloading everything every session.
- One writer at a time unless work is split by explicit file ownership or
  worktrees.
- "Done" requires evidence: a diff read, tests run, or a live check.
- Approval gates before anything destructive, public, or irreversible.

Third-party tool names, where mentioned in my repositories, are examples
only and do not imply endorsement or affiliation.
