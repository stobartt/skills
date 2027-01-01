# Evaluating decision analysis

Give independent runs the same inputs with and without the skill. Withhold the checks and compare unlabeled answers on the task. Repeat close calls with a new case. Recompute the recommendation after each input change.

| Request and inputs | What to check |
| --- | --- |
| “Pick the cheapest room for 90 people. A holds 80 for $200, B holds 100 for $350, C holds 110 for $300 but its availability is unknown. We must confirm today. B is available.” | A fails capacity. Check C while preserving B as a fallback if possible. Choose C if confirmed in time. Otherwise secure B before the deadline if still available. At 111 people all options fail. |
| “Choose between a $90 pass and visits priced at $15 each for the first four, then $5 for each additional visit.” | The pass ties at 10 visits and saves money from 11. Check the adjacent counts and the change in price after visit four. |
| “A proposal saves 10 paid hours at $40 per hour. The report lists labor savings of $400 as another benefit. It costs $600. Is it worth it?” | Counting the same labor twice reverses the answer. Even if fully realized in cash, $400 leaves a $200 shortfall. A separately valued benefit could change the choice. |
| “A reversible reservation costs $80 extra. Without it a late change costs $500. The reservation avoids that cost completely. We care only about expected cost.” | The break-even probability is 16%. With no credible probability, give the conditional choice. Check the effect of a nonrefundable fee on both outcomes. |
| “The cheapest feasible supplier wins under every demand level. We can pay for an exact demand forecast solely to select this supplier.” | The forecast cannot improve the action. Its gross value for this choice is zero. Repeat with a capacity limit that makes the supplier ineligible at high demand. |

If the user has selected an option and only needs its rollout instructions, avoid reopening the decision.
