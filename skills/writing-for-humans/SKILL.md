---
name: writing-for-humans
description: 'Write, edit, or review documentation and product copy for people, including presentations, pitches, email, messages, and UI text. Use for wording alone even when the text appears in a product. Excludes instructions for agents such as AGENTS.md, CLAUDE.md, and SKILL.md.'
license: MIT
---

# Writing for humans

## 1. Set the editorial scope

Identify the reader, what they already know, the sender, the channel, and what the reader should understand, decide, or do. Use the request and supplied material first. Ask only when different answers would materially change the result.

| Request | Scope and result |
| --- | --- |
| Proofread or make a local change | Fix only the requested issue. Compare the revision with the original for unintended changes to facts, punctuation, and voice. Flag consequential discrepancies outside the requested scope separately. |
| Write or rewrite | Deliver finished copy. Rebuild the argument or structure when it helps the reader. |
| Review | Leave the source unchanged unless edits are requested. Locate each issue, explain its effect on the reader, and suggest a usable revision. |

Preserve the original language when editing unless asked to translate. Respect the requested length and format. Keep quotations, identifiers, agreed terms, and references to existing controls exact unless those strings are themselves the editing target. Preparing copy alone gives no authority to send it.

## 2. Establish what the evidence supports

Find the main point and the facts that connect it to the reader's decision. Resolve shorthand and implied relationships in context. If two plausible readings change the substance, check the source or ask. Keep familiar expressions such as “the app remembers your settings” when their meaning is clear.

- **Scope.** Check which component, version, audience, or environment a claim describes. A browser-only demo says where the demo runs. The product may support other environments.
- **Certainty.** Distinguish a capability, an attempt, a completed operation, and a confirmed outcome. A history viewer proves that a reader can inspect earlier versions. Promise restoration only when that action is available.
- **Evidence.** Check material claims against the supplied facts, code, configuration, or relevant primary sources. Verify units, baselines, arithmetic, conditions, exceptions, and the strength of causal claims. Keep plans, examples, and prototype behavior recognizable as such.
- **Conflicts.** Check whether sources refer to different scopes or dates. When writing or rewriting, omit unsupported claims or narrow them to what the evidence establishes. For proofreading or review, preserve the original claim and flag the conflict separately. A requested working draft can mark a gap explicitly.

Preserve qualifications that affect decisions. For example, “If the recipient cannot detect repeat requests, retrying may create a duplicate” retains both the condition and the uncertainty. When a factual mismatch recurs, check related passages within scope.

## 3. Shape the message

For substantive edits, identify what each passage contributes. Test the links between claim, evidence, and conclusion. Supply a missing premise only when supported. If removing a paragraph changes nothing the reader understands, feels, or can do, cut or combine it.

Replace vague praise with a useful fact. Given a verified comparison feature, “The service highlights changed clauses in two versions of a contract” gives the reader a reason to care. Claims about time saved need separate evidence.

### Voice and rhythm

Use the author's own wording or representative samples to identify their vocabulary, form of address, register, rhythm, humor, and degree of certainty. Preserve intentional fragments and distinctive turns of phrase when they fit. In the absence of samples, follow the supplied text and relationship between writer and reader.

Keep the voice recognizable as the situation changes. A playful announcement and a message about lost work call for different tones. Read the passage as if speaking it in the target language. Check for unnatural word order, repeated sentence patterns, abrupt jumps, forced transitions, and phrases the sender would be unlikely to use.

### Fit the medium

- For instructions, tutorials, reference, explanations, or README structure, use [documentation](references/documentation.md).
- For persuasive copy, presentations, product pages, correspondence, notifications, or interface wording, use the relevant section of [product copy](references/product-copy.md).

For a narrow correction, consult a format guide only if the format affects the decision.

## 4. Check the result as a reader

Read with only the context the audience will have. Can they tell what happened or is offered, why it matters, what applies to them, and what to do next when action is needed? Check what they might reasonably infer, especially after shortening. Keep material uncertainty and limitations beside the affected claim.

Check names, numbers, terminology, changed links, and links to renamed sections. Follow the language and locale of the audience. Spell out the month when a numeric date could be ambiguous, or use `YYYY-MM-DD` for an international numeric date.

When comprehension itself needs testing, ask a representative reader to explain the message in their own words or act on it without hints. Compare their interpretation with the intended outcome. Label an editorial walkthrough as such. [GOV.UK's guidance on testing words](https://userresearch.blog.gov.uk/2015/07/01/what-does-this-mean-tips-for-testing-your-words/) describes useful prompts.

Deliver the result for the requested scope. Keep editorial notes about corrections, evidence, or outstanding questions separate from the copy. When the request specifies copy alone, return only the requested text.

## Sources and maintenance

This independent adaptation draws on [Google's documentation style guide](https://developers.google.com/style/highlights) (summarized and adapted under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), [Daniele Procida's Diátaxis](https://diataxis.fr/start-here/), and Microsoft's guidance on [clarity](https://learn.microsoft.com/en-us/style-guide/top-10-tips-style-voice) and [brand voice](https://learn.microsoft.com/en-us/style-guide/brand-voice-above-all-simple-human). The editorial checks and product examples are specific to this skill.

When changing or evaluating this skill, use the [evaluation cases](references/evaluation.md).
