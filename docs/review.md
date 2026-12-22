# The Review Layer

How a review of AI-agent work is set up: who sees what, who reviews, who arbitrates when reviewers disagree, and who signs off.

Part of [review-and-governance](../README.md). See also [governance.md](governance.md) — the human-in-the-loop flow, task grading, and task records.

## 1. One pass cannot grade itself

An AI writes a document and the same pass reviews it. The review comes back clean. Errors inside a shared premise are invisible from inside that premise. When both voices belong to one process, agreement is produced by construction.

**Never let the same pass both generate and grade.**

## 2. Three roles, three inputs

| Role | Gets | Must not get |
|---|---|---|
| Builder | the spec, the context, the goal | the review criteria |
| Reviewer | the output **plus the spec**, as if the output were not written yet | the author's reasoning |
| Shipper | the reviewed artifact | anything unreviewed |

The common mistake is handing the author's explanation ("here is what I was going for, why I did it this way") to the reviewer. The reviewer then checks whether the reasoning is coherent instead of whether the output is correct — and coherent-but-wrong passes.

## 3. Two rules on top

**Objections cite a line.** A review that says "there are five serious problems" without line references cannot be audited. In one real case, three of five reported problems did not exist when checked against the source. Every finding points at a specific line, and that line is checked against the source.

**A check with no path back is not a check.** A CI workflow that fails on every push for months and nobody looks at is decoration: it produces the feeling of coverage without the coverage. A failing check has to surface where a person will see it.

## 4. The seat the diagram leaves out: the arbiter

With more than one reviewer, three things go wrong:

1. **Reviewers conflict.** Different models prefer different things; two reviews disagree and both sound confident.
2. **Reviewers can agree and still be wrong.** Models share training distribution blind spots — consensus is not evidence.
3. **An objection without a line reference** costs more to check than it cost to raise.

So a run needs an arbitration step between the reviews and the fix list. The primary agent is not a "final reviewer"; it is an arbiter:

- each objection is checked **against the source**, one by one;
- accepted, rejected, or held for a decision — with the reason written down;
- a rejected objection stays on record — it is not silently dropped.

And because the primary agent is itself a model, it tends to favour judgements that agree with its own: "not blindly following" is a matter of mechanism, not attitude. **Judgement belongs to the human.** The agent may propose the call with reasons; when the call is heavy, it may not make it alone.

```
 spec + artifact
   ├── identity reviewer (facet A)
   ├── identity reviewer (facet B)
   └── raw reviewer (control: no criteria, just an opinion)
            ↓
      primary agent — checks each objection against the source, records accept / reject
            ↓
          human — the final call
```

## 5. Two review modes

### Lightweight — one outside check, four elements in the prompt

1. **State the purpose** — give the spec, not just the draft.
2. **Ask for an opinion** — not for approval.
3. **Require quotations** — the reviewer must cite the original text, or give enough detail to locate the issue quickly.
4. **Ask for risks the author did not think of** — security, legal, operational.

### Heavy — several identity reviewers plus one blind control

- Several reviewer roles, one per facet (architecture, security, wording, …), each with its own criteria.
- Plus one **raw reviewer**: no criteria, no persona — just "what do you think?"
- **Reading the control:** if the raw review and the role-based reviews diverge a lot, the frame is steering the review. If they agree, the conclusion deserves more weight.
- Do not skimp on review passes: one review pass avoids a full rework.

## 6. After the review

- **Final check against the promise.** After the third-party review and the fixes, compare the final artifact with what was promised before work started. Did it do what the plan said it would do?
- **External objections are hypotheses, not findings.** Review each item against the source and accept only what survives. A whole review taken at face value will turn correct things into wrong ones.
- **A claim that was not checked is not a finding** — neither from the author nor from a reviewer.

## Related

- [governance.md](governance.md) — human-in-the-loop flow, task grading, full task records
- [agent-identity-kit](https://github.com/3loveljw2/agent-identity-kit) — the role definitions that provide "identity reviewers"
- the companion article: [Why "AI reviews AI" doesn't work](https://dev.to/3loveljw2/why-ai-reviews-ai-doesnt-work-and-what-to-split-instead-4e8o)
