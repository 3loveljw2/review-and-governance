# Governance

The human-in-the-loop flow, how tasks are graded, and what a task record has to contain.

Part of [review-and-governance](../README.md). See also [review.md](review.md) — who reviews what.

## 1. Human in the loop: four gates

1. **Unlimited questions, before work starts.** The agent may ask anything — until the intent and the requirement are clear. "Communication is done" only when it has asked everything it needs.
2. **The plan gate.** The primary agent writes a plan: what it will do, with which tools, in what order. The human confirms or edits it. Work starts after that.
3. **Final review against the promise.** After third-party review and fixes, the final artifact is checked against what was promised at the start — did it deliver what the plan said it would?
4. **Optional open check.** One more unconstrained pass: "any problems? any risks? say what you think." Not a review against criteria — a check the criteria did not think of.

The agent leads; the human is in the loop, not on the sidelines. Above the review layer sits the arbitration step (see [review.md](review.md) §4): the agent checks opinions against the source and records them; the heavy calls go to the human.

## 2. Task grading

| Grade | Criteria | What the human does |
|---|---|---|
| Light | reversible and trivial | nothing — the agent just does it |
| Medium | has an effect, but not severe | is informed after; the agent works within standing rules |
| Heavy | external / public output, or an irreversible action | approves before it happens |

Rules that go with the table:

- **Public output is translated back to the author's language** and the author confirms the final text before it is published. (If the author writes in Chinese, an English post gets a Chinese version for confirmation.)
- **Grading happens at the discussion stage**, plus a subagent's counter-question — "what should the human look at most closely?" — and the full task record as the backstop. Self-grading can be biased; the record is auditable afterwards.

Two premises, without which the table does not work:

1. **The agent being reviewed does not grade its own task.** It is an interested party and will grade low. The grade comes from a static rule or from the human at the discussion stage.
2. **"Reversible" depends on how fast it spreads.** Content that was screenshotted before it was withdrawn has not been withdrawn. If spread is likely, the task is heavy regardless of what the rollback button says.

## 3. Full task records

**Rule: the task record is complete, not a compressed summary** — what was done, what each AI said, which numbers came from where.

Why not a summary: a compressed summary is exactly where "the same pass generates and reviews its own work" comes back. Letting an agent compress its own work record lets it quietly flatter itself — the edit happens in the summarising, not in the work. Requiring the full record removes the self-flattery step mechanically.

Structure — three pieces:

| Piece | Role |
|---|---|
| the discussion | pre-filter: what was decided and why |
| subagent notes / suggestions | the index: what to read closely |
| the full record | the audit baseline: what was actually done and said |

What "complete" means in practice: original wording kept verbatim (not paraphrased); numbers and dates with their source; decisions recorded with the options that were not taken; mistakes recorded with how they were found.

## 4. What this does not do

- It does not make a reviewer correct. It makes a review auditable, and it keeps the final call with a person.
- It does not replace judgement. Grading and arbitration still need a human at the discussion stage and at the heavy gates.

## Related

- [review.md](review.md) — the review layer: roles, inputs, arbitration
- [skill-development-sop](https://github.com/3loveljw2/skill-development-sop) — how the skills themselves are built
- the companion article: [An identity skill gives an AI agent a role, not a script](https://dev.to/3loveljw2/an-identity-skill-gives-an-ai-agent-a-role-not-a-script-1e0j)
