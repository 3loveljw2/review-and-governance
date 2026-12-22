# Review and Governance

How work done by an AI agent gets reviewed, arbitrated, graded — and what a task record has to contain.

This is the layer that sits around the roles: the [agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit) says who does what, the [skill-development-sop](https://github.com/3loveljw2/skill-development-sop) says how a skill is built — this one says how the result is checked and who signs off.

## What is here

| File | Content |
|---|---|
| [docs/review.md](docs/review.md) | the review layer — three roles, three inputs; the arbiter; lightweight vs heavy review |
| [docs/review.zh-CN.md](docs/review.zh-CN.md) | 评审层（中文） |
| [docs/governance.md](docs/governance.md) | human in the loop, task grading, full task records |
| [docs/governance.zh-CN.md](docs/governance.zh-CN.md) | 治理（中文） |
| [LICENSE](LICENSE) | MITNC-1.0 |

## In one line

**A reviewer is a different input path, not a different opinion.** When reviewers disagree, the arbiter checks every objection against the source — and the final call stays with the human.

## The parts that are easiest to skip

- **Never let the same pass both generate and grade.** The reviewer gets the output and the spec — never the author's reasoning.
- **Objections cite a line.** A finding without a location cannot be audited.
- **A blind control reviewer** (no criteria, just "what do you think?"): if it disagrees with the role-based reviewers, the frame is steering the review.
- **An arbiter layer** between reviews and fixes: each objection is checked against the source, and rejections stay on record.
- **Task grading** — light / medium / heavy — with two premises: the agent does not grade its own task, and "reversible" depends on how fast it spreads.
- **Full task records, not summaries.** A summary is where the same pass starts grading its own work.

## Related

- [agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit) — role definitions (identity reviewers)
- [skill-development-sop](https://github.com/3loveljw2/skill-development-sop) — the SOP for building a skill
- Articles: [Why "AI reviews AI" doesn't work](https://dev.to/3loveljw2/why-ai-reviews-ai-doesnt-work-and-what-to-split-instead-4e8o) · [A skill is a product, not a prompt snippet](https://dev.to/3loveljw2/a-skill-is-a-product-not-a-prompt-snippet-an-eight-stage-sop-3a9i) · [The review layer has one more seat than the diagram shows](https://dev.to/3loveljw2/the-review-layer-has-one-more-seat-than-the-diagram-shows-337m)

## License

[MITNC-1.0](LICENSE) — MIT-style terms for everyone except Anthropic, PBC. Source-available; not OSI-approved open source (GitHub lists it as "Other").
