# Decision analysis methods

## Eligibility and dominance

Define the test for each mandatory requirement before comparing advantages. Exclude options that fail. Treat unverified eligibility as conditional on a named check before commitment. Assess workarounds with their added cost and lead time. An infeasible status quo can still serve as the baseline. [NASA Systems Engineering Handbook §6.8](https://www.nasa.gov/reference/6-8-decision-analysis/), [HM Treasury Green Book, chapter 5](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026#generating-options-and-longlist-appraisal).

A feasible option dominates another when it is at least as good on every material consequence and better on at least one. Check consequences outside the comparison matrix, including cost and exit obligations. Under uncertainty, prune only when dominance holds across plausible joint conditions. [Government Analysis Function guide to MCDA, checking for dominance](https://analysisfunction.civilservice.gov.uk/policy-store/an-introductory-guide-to-mcda/).

## Trade-offs and overlap

Compare in original units where possible. If relevant outcomes are equivalent, compare costs over a common horizon. If a single incremental benefit determines the choice, ask whether that gain is worth the added cost, or show the premium at which the decision owner would be indifferent. [HM Treasury Green Book, chapter 6](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026#shortlist-appraisal).

Count each valued consequence once. For example, support hours and the dollar cost of those same hours describe one labor cost. If the same change also affects response time, retain that effect when it matters independently and its value is absent from the cost. Inspect what each measure captures when measures move together. [Government Analysis Function guide to MCDA, treatment of cost](https://analysisfunction.civilservice.gov.uk/policy-store/an-introductory-guide-to-mcda/).

Use additive multicriteria decision analysis only when the criteria can compensate for one another and trade-offs hold across performance levels on other criteria. Estimate performance in observable units, then elicit the decision owner's value for specific changes. Anchor value scales in concrete outcomes with meaningful intervals. Set weights by comparing the value of each swing from the least to the most desirable level. If the value of faster delivery depends on the reliability achieved, compare the combinations directly or use a joint criterion. HM Treasury limits MCDA to longlist appraisal in its economic case process. The model assumptions apply across domains. [Government Analysis Function guide to MCDA](https://analysisfunction.civilservice.gov.uk/policy-store/an-introductory-guide-to-mcda/), [HM Treasury supplementary guidance on MCDA](https://www.gov.uk/government/publications/green-book-supplementary-guidance-multi-criteria-decision-analysis/use-of-multi-criteria-decision-analysis-in-options-appraisal-of-economic-cases).

## Switching values and scenarios

Find where leading options tie or eligibility changes. Compare each threshold with the supported input range and check what wins on either side. Vary one input at a time to isolate changes in estimates or preferences. Use joint scenarios when linked inputs move together or several changes can flip the choice. Apply the same external conditions to all options and propagate each option's dependencies. Compare downside with the decision owner's tolerance. Treat scenario counts as coverage of the modeled conditions. Give a conditional choice if the ranking changes and probabilities lack support. [HM Treasury Green Book, sensitivity analysis](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026#sensitivity-analysis-and-switching-values), [GAO Cost Estimating Guide, chapter 11](https://www.gao.gov/assets/gao-20-195g.pdf#page=149), [RAND Colorado River Basin study, chapter 2](https://www.rand.org/content/dam/rand/pubs/research_reports/RR200/RR242/RAND_RR242.pdf#page=43).

### When several choices remain defensible

Two reasonable ways to protect against downside can disagree. Minimizing worst-case cost protects a budget. Minimizing maximum regret protects against the largest avoidable loss relative to the best feasible action in each scenario. With costs, subtract the lowest cost in each scenario from every option's cost there, then compare each option's largest difference. Use the actual decision maker's objective or give the conditional choice. [RAND on alternative decision criteria](https://www.rand.org/content/dam/rand/pubs/monographs/2005/RAND_MG360.pdf#page=51).

For example, one contract costs 2 or 10 across two scenarios. Another costs 7 in either. The fixed contract limits the largest bill to 7, but can cost 5 more than necessary. The variable contract limits the largest overpayment to 3, but exposes the buyer to a bill of 10. A hard ceiling of 8 rules out the variable contract if it must hold in both scenarios.

## Reversibility and information

Compare committing, staging and waiting with their costs of delay, exit and switching. A staged choice needs an observable trigger and enough lead time to act on it. In RAND's Colorado River Basin study, one simulated portfolio added measures near 1,100 ft of Lake Mead elevation. The illustrated adaptive run stayed above the 1,000 ft failure threshold. Triggering at 1,000 ft would leave zero warning margin against that threshold. Set the margin from local dynamics and lead times. [HM Treasury Green Book, risk and uncertainty](https://www.gov.uk/government/publications/the-green-book--2/the-green-book-2026#risk-and-uncertainty), [RAND Colorado River Basin study, figure 3.7](https://www.rand.org/content/dam/rand/pubs/research_reports/RR200/RR242/RAND_RR242.pdf#page=60).

Identify the action each possible check result would support and whether the result arrives before commitment. A check has zero gross decision value when the same action is best for every result. With sparse evidence, rule out checks whose cost exceeds a credible upper bound on the loss they could avert.

With defensible probabilities and a common value scale, the expected value of perfect information (EVPI) is the expected value of choosing with the true state known minus the best expected value available today. It bounds the gross value of an imperfect test for the same decision. For expected value of sample information (EVSI), average the best conditional expected value over possible test results, then subtract the best expected value without the test. Compare this gain with the full cost of collecting the information and waiting for it. [Value of information methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC7373630/), [USGS study on two-step adaptive management](https://pubs.usgs.gov/publication/70189119).

## Illustrative build-or-buy decision

Full data export is mandatory. A 75% price and 25% export score could rank a plan that fails export above a compliant plan, 75 versus 62.5 with price scores of 100 and 50 and export scores of 0 and 100. Exclude the failing plan.

Assume the two feasible options have equivalent service outcomes. For `n` jobs in one year, Build costs `$12,000 + $0.01 × n` and Buy costs `$2,000 + $0.06 × n`. At 200,000 jobs the costs tie. Buy is cheaper below that volume and Build is cheaper above it.

| Annual jobs | Assumed probability | Build | Buy |
| ---: | ---: | ---: | ---: |
| 100,000 | 60% | $13,000 | $8,000 |
| 300,000 | 40% | $15,000 | $20,000 |

If the high-volume tariff drops to $0.04 per job, Buy costs $14,000 in the high state and wins in both modeled states. At the original tariff, Buy has the lower expected cost at $12,800 versus $13,800 for Build. With perfect advance information, buying at low demand and building at high demand would cost $10,800 on average (`0.6 × $8,000 + 0.4 × $15,000`), so EVPI is $2,000.

Suppose a pilot classifies each demand state correctly 80% of the time. The expected-cost policy builds on a high signal and buys on a low signal. Switching from Buy after a high signal saves `0.4 × 0.8 × $5,000` in true highs and costs `0.6 × 0.2 × $5,000` in false highs. EVSI is $1,000, so a pilot and delay costing more than $1,000 exceed its modeled benefit.
