---
name: evidence-synthesis
description: 'Reconcile conflicting reports, trace copied or overlapping evidence, and decide what several sources jointly support. Use when a conclusion depends on independence, comparability, or missing results. A single lookup or a reading list needs no synthesis.'
license: MIT
---

# Evidence synthesis

## 1. Set the claim

Write the narrowest claim that would answer the question. Identify the population or system, outcome, comparison, period or version, and intended use. Split compound statements where the evidence could support one part and leave another open. A documented default, an observed setting and the frequency of that setting are three different claims.

Respect the requested evidence boundary. For open research, look for the original records, methods, corrections and the strongest relevant counterevidence. For a closed packet, cite its identifiers and mark anything it cannot resolve. State a material coverage limit if a missing source could change the answer.

## 2. Trace the observations

For each claim that affects the verdict, follow citations, exports, screenshots and summaries back to what was independently observed. Keep a working record of **claim → source → observations → method → scope**. Show that record only where it explains the verdict.

- Group retellings and recomputations that use [the same observations](references/methods.md#shared-observations). Keep added detail that changes interpretation. New measurements can add evidence even when the procedure is identical.
- For overlapping samples, rolling windows or revisions, read [partial overlap and revisions](references/methods.md#partial-overlap-and-revisions). Identify the intersection and what each source adds. Treat unresolved dependence as unknown. Compare the conclusion under plausible shared and separate origins.
- Assess each source against this claim. A release note can settle intent, a comparable run can establish an exception, and a representative sample can estimate prevalence. One valid counterexample can defeat a universal claim without establishing the opposite default.

Proceed when every decisive figure or fact has a traceable basis or an explicit limit on how it can be used.

## 3. Resolve each apparent disagreement

Identify what would have to match for the claims to contradict each other. Check the event definition, unit counted, eligibility, exposure, time origin, follow-up, version, comparison group and summary statistic as relevant. Distinguish a changed definition from a changed outcome.

| What differs | What to do |
| --- | --- |
| Units, populations, statistic or mix | Use [comparable measures](references/methods.md#comparable-measures) and, when combining groups, [weighting](references/methods.md#weighting-and-grouping). Recompute on a shared basis if possible. Label the question that narrower comparison answers. Keep incompatible estimates separate. |
| Outcomes missing for some eligible units | Use [missing results](references/methods.md#missing-results). Bound the answer where possible. If a target is at stake, find how many unknowns would change the verdict. |
| Method, assignment or reliability | Identify the selection or measurement mechanism and the direction of distortion if supported. Prefer evidence that addresses the question with fewer consequential assumptions. Keep a credible contrary result visible. |
| Aligned sources still disagree | Use [remaining disagreement](references/methods.md#remaining-disagreement). Preserve the competing results, explain the residual uncertainty and identify the observation that could distinguish them. |

For a causal question, establish how the comparison would recover what would otherwise have happened. Report an association at its observed scope when that comparison is missing. For a combined number, specify the population, weights and dependence assumptions that give the number meaning.

## 4. Stress-test the conclusion

Remove the most influential family of observations or vary the weakest material assumption. If the conclusion changes, state which part depends on it. If only one family exists, report that dependency directly.

Lead with the strongest defensible answer in the requested form. Put evidence beside the claim it supports. Explain why the apparent conflict disappears or persists, how far the result transfers and which uncertainty matters to the user. Distinguish an unmeasured effect from evidence that rules out a meaningful effect.

For a proposed check, specify what to observe and when. A current value cannot establish an initial state if it could have changed since initialization. Name a control or procedure only when its availability is supported.

When changing this skill, use the [evaluation cases](references/evaluation.md).
