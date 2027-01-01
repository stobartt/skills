---
name: decision-analysis
description: 'Recommend among alternatives under constraints, competing priorities or uncertainty. Use for trade-offs, break-even points, sensitivity to assumptions, or whether a pilot or more information is worth its cost. Skip simple lookups and decisions already fixed by the user.'
license: MIT
---

# Decision analysis

## 1. Frame the choice

Identify the action, who bears its consequences, the objective, horizon, last useful decision time and what is irrevocable. Separate supplied facts, preferences and assumptions. Use the user's priorities. Where they are missing, make the trade-off explicit enough to choose without inventing a preference.

Keep the offered choices. Include continuing as is, waiting or a staged commitment when genuinely available and capable of changing the recommendation. Use a common baseline, scope and unit of service. A baseline can be useful for measuring change even if it is no longer feasible.

## 2. Establish feasibility

For each binding requirement, decide **met**, **failed**, or **unverified** at its stated scope. A guarantee must hold in every covered case. A cap on failure probability applies to the distribution. A typical outcome alone establishes neither. For an unknown that could block commitment, identify the necessary check or give a conditional recommendation.

Compare feasible actions. If none qualify, state what blocks them and the smallest defensible change to reopen the choice, leaving relaxation to the owner. For workarounds or apparently dominated options use [eligibility and dominance](references/methods.md#eligibility-and-dominance). Check whether the ranking holds across the relevant conditions before dropping an option.

## 3. Compare consequences

Account for differences that can affect the decision. Include transition, ongoing use, failure, recovery and exit where material. Match the actual billing or capacity period. Show the incremental difference between the leading alternatives, including what the cheaper one gives up.

- When outcomes differ in kind, show the exchange in concrete units. For overlapping criteria or numerical scores, use [trade-offs and overlap](references/methods.md#trade-offs-and-overlap). Apply weights only to defined changes backed by the decision maker's values. Keep noncompensable requirements outside the score.
- With unreliable probabilities, compare plausible joint scenarios. If limiting the largest loss and limiting avoidable overpayment could favor different options, compare [downside criteria](references/methods.md#when-several-choices-remain-defensible). For an expected-value objective, weight outcomes using supported probabilities or show how the choice varies across a plausible range.

## 4. Find where the recommendation changes

Vary the uncertain input most likely to reverse the choice. Check feasibility and preference separately. Use [switching values and scenarios](references/methods.md#switching-values-and-scenarios) for linked assumptions or multiple thresholds.

Split discontinuous rules at each step, cap or expiry. Within each valid region, check ties and which option wins on both sides. For discrete inputs test adjacent allowed values and endpoints. Report a robust choice when no plausible change matters. If precision is unsupported, give a range or observable condition.

For a staged or reversible choice, compare the cost and timing of changing course. If waiting, a trial or a forecast could inform an action, use [reversibility and information](references/methods.md#reversibility-and-information). See the [worked example](references/methods.md#illustrative-build-or-buy-decision) for an imperfect forecast.

## 5. Answer the decision question

For a comparison or threshold alone, give the requested result with enough reasoning to check it. For a recommendation, lead with the action and the decisive difference. If priorities are open and the user wants your judgment, state which objective you would favor and why, then show what would favor the alternative. State any conditions to verify before commitment and when to switch. Ask only if a missing constraint or preference prevents a useful answer.

When changing this skill, use the [evaluation cases](references/evaluation.md).
