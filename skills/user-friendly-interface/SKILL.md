---
name: user-friendly-interface
description: 'Research, design, review, or implement product interfaces when the task involves a UX decision about workflow, screen hierarchy, interaction, accessibility, or adaptation across devices. Wording alone or an exact mechanical edit rarely needs this workflow.'
license: MIT
---

# User-friendly interface

## 1. Set the scope and evidence

Identify who is doing the work, their goal, what they know, how often they do it, and the environment and inputs that matter. Establish what counts as success. For a small fix, limit the investigation to the affected interaction and its dependencies. Use existing evidence before asking about gaps that could change the decision.

| Mode | Result and completion criterion |
| --- | --- |
| Research | Answer the question with evidence, implications for the product, and limits of transfer. |
| Review | Report located observations, consequences, proposed corrections, verification methods, and unverified behavior. Leave the product unchanged. |
| Design | Show how someone reaches and recognizes the intended outcome, including relevant states, tradeoffs, and unresolved assumptions. |
| Implementation | Exercise the changed scenario and affected states against the original problem. Report unverified outcomes separately if execution is limited. |

Choose the mode for each requested result. When the product is available, inspect the rendered interface and walk through the affected task. Capture the starting state for comparison. In a review, keep interactions with live data read-only. Confine actions with side effects to designated test data or an isolated copy where those effects are contained. Identify transitions that cannot be tested safely.

With screenshots, assess visible conditions in the captured states. With code or specifications, distinguish described behavior from what was observed in use. Label behavioral inferences as hypotheses. Request further access only when a required conclusion or change depends on it.

## 2. Choose the work the interface should support

Describe the situation, decision or action, information needed, and intended result. Separate demonstrated problems from preferences. A request for less empty space may reflect scattered controls. A request for softer color may concern saturation, area, or contrast. Identify what the person wants to preserve.

When the solution is open, ask which work the product could remove, reuse, or safely automate. For a recurring form, compare prefilled values with an empty form. Identify what may be stale, who must verify it, and how they can correct it. Preserve explicit product constraints.

For a consequential choice, compare plausible approaches on the same task and data. Weigh first-use comprehension, repeated effort, risk and recovery, accessibility, and likely scale where they affect the choice. State the tradeoff that decides it and what evidence would change the recommendation. A local fix can follow an established pattern directly.

When borrowing a pattern, consult the [source map](references/sources.md). Match tasks, content volume, frequency, and devices. Identify the mechanism that helps, its limits, and how to check it here. Distinguish observed convenience from claims about retention. Prefer designs that reduce effort while preserving control.

## 3. Compose the screen

Choose the primary working area, its controls, supporting context, and global navigation. Give each prominent region a role. Decide what should attract attention first, what it should communicate, and where the reader should look next. Keep labels, values, help, errors, and actions close to the objects they describe.

For a substantial change, state the observable relationships and states the design must preserve before implementation. Use them to compare the rendered result with the starting point.

For behavior-only changes, go directly to [interaction and recovery](#4-resolve-behavior-and-recovery). For visible changes or visual review, consult the affected relationships below.

| Decision | Reference |
| --- | --- |
| Task structure and alternative layouts | [Choosing a composition](references/patterns.md) |
| Attention, type, visual character, and balance | [Visual hierarchy](references/composition.md#visual-hierarchy) |
| Region widths, whitespace, density, and control grouping | [Proportion and density](references/composition.md#proportion-and-density) |
| Containers, dividers, outlines, and floating layers | [Surfaces and boundaries](references/composition.md#surfaces-and-boundaries) |
| Palettes, themes, action emphasis, and workspace identity | [Color and identity](references/composition.md#color-and-identity) |
| Control shape, adjacent states, and optical alignment | [Component geometry and states](references/composition.md#component-geometry-and-states) |
| Shared headers, content insets, and adjoining panes | [Composition seams](references/composition.md#composition-seams) |
| Equivalent tasks and the same object in different hosts | [Consistency across screens](references/composition.md#consistency-across-screens) |

## 4. Resolve behavior and recovery

For each action, check when it applies, which object it affects, what changes, and how the person recognizes the result. Make navigation, selection, and changes to records distinguishable before interaction. Give location, selection, completion, and unread state their own meanings. A nested action must leave its containing row's action untouched.

When an action would have no effect, show the current state or omit the redundant shortcut. Keep a disabled action when discovery or a stable location helps, and explain what enables it. A validation action may need to stay available to explain missing input. If a target disappears, preserve a logical focus destination and the position of neighboring targets.

Provide feedback near the operation. Make dynamic status messages available to assistive technology without moving focus. Distinguish first use, no data, no matches, partial results, and permissions when relevant. Retain recoverable input. Match confirmation and recovery to the consequences. Decide what survives dismissal, navigation, return, and restart. Keep draft saving and applying or sharing changes distinct.

| Situation | Decisions to resolve |
| --- | --- |
| Filtering, paging, moving, or removing records | [Collections and queues](references/patterns.md#collections-and-queues) covers list, count, selection, detail, and action scope. |
| Validation, staged edits, and partial imports | [Forms and settings](references/patterns.md#forms-and-settings) covers corrections, cancellation, and retry scope. |
| Pending operations, lost responses, stale data, and concurrent edits | [Asynchronous changes](references/patterns.md#asynchronous-changes) covers what may be claimed and how to recover. |
| Editors, diagrams, conversations, and side panels | [Workspaces](references/patterns.md#workspaces-and-supporting-panes) covers editing, draft ownership, and continuity. |
| Home screens, metrics, and reports | [Overviews](references/patterns.md#overviews-and-home-screens) covers entry points, comparisons, and data scope. |
| Menus, overlays, and dialogs | [Layers](references/patterns.md#layers-and-progressive-disclosure) covers placement, focus, and dismissal. |
| Search, multiple views, file management, and repeated work | [Familiar interaction patterns](references/patterns.md#familiar-interaction-patterns) connects mechanisms to tasks. |

Keep the target under the pointer during changes. Motion should explain continuity and allow interruption, including during closing. Respect reduced-motion preferences. Keep reading in the primary flow unless independent scrolling supports the task. Make continuation discoverable and leave the last item and focused controls reachable.

## 5. Adapt to the environment

Use the space available after persistent navigation and supporting panes. Reorder or sequence panels while retaining selection, input, and return position. Check long content, localization, reading direction, text enlargement, safe areas, and the on-screen keyboard.

Follow [input conventions](references/patterns.md#adapting-size-and-input) and the target platform's accessibility requirements. Give controls meaningful names, roles, and exposed states. Provide visible focus, adequate targets, access to truncated values, and alternatives to hover and color-only cues. Measure contrast against actual adjacent colors and states. Distinguish essential control boundaries and meaningful graphics from decorative separators.

## 6. Verify the requested outcome

For review or implementation, use the relevant [review checks](references/review.md) with representative content, inputs, and display conditions. For pending work, dismissal, or navigation, include [interruption and resumption](references/review.md#interruption-and-resumption). Inspect shared components in their actual hosts at the same scale. For implementation, correct causes at the responsible boundary and repeat the affected checks.

When evaluating actual usability or comparing designs with participants, use [task observation](references/review.md#task-observation). Report expert judgments, tested behavior, and participant findings separately. A proposal can be complete while its effectiveness remains a hypothesis.

When changing or evaluating this skill, use the [evaluation cases](references/evaluation.md). Keep product-specific decisions with their product.
