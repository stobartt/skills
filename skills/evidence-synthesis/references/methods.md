# Evidence synthesis methods

## Shared observations

Assess dependence for each claim. Two reports may reuse transaction logs for a volume estimate, and one may add its own interviews about why people leave. Look for dataset identifiers, coverage dates, upstream feeds and sample characteristics when citations leave the relationship unclear. Treat summaries of the same observations as one contribution to the shared claim. Use the best documented measurement for the value and companion reports for methods, caveats or corrections. [W3C provenance model](https://www.w3.org/TR/prov-dm/#component2) · [Cochrane on multiple reports](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-05)

A rerun checks whether the computation can be reproduced. A reanalysis of the same data with a different defensible method checks sensitivity to analytical choices when both estimate the same quantity. Newly collected observations can corroborate a result. Check whether their instruments, sampling or data pipeline can still introduce shared errors. [National Academies on reproducibility and replication](https://www.nationalacademies.org/read/25303/chapter/2) · [Many Analysts, One Data Set](https://journals.sagepub.com/doi/10.1177/2515245917747646)

## Partial overlap and revisions

For counts and rates, match units under a common definition and count each eligible unit once. With two overlapping reports, subtract the shared eligible units and shared successes from their respective sums. With three or more, deduplicate individual records or account for higher-order intersections. Subtracting all pairwise overlaps removes a unit present in three reports three times, so add the triple intersection back. If overlap is unresolved, keep estimates separate and bound the combined result where possible.

Summary estimates from partly shared observations can have correlated errors. Use a model that accounts for their dependence when the inputs support it. [Cochrane on shared comparison groups](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-23)

Distinguish the period a result describes from its release date. A correction replaces a result within its stated scope. A release that only appends a period adds observations and reuses the earlier records. For changes over time, use a consistent release or a documented way to align releases. The U.S. Census Bureau revises the full postcensal series within each vintage. An analysis of the revisions themselves needs the relevant old and new vintages. [Census Bureau data guidance](https://www.census.gov/programs-surveys/popest/guidance.html)

### Browser performance example

Counting PageSpeed Insights field results and Chrome UX Report (CrUX) API results as two confirmations gives the underlying Chrome data extra weight. Match the page or origin, device class and collection dates before comparing them. Two 28-day windows ending one day apart share 27 calendar days. The number of shared observations depends on actual record coverage. PageSpeed Insights can fall back to origin data for a sparse page. Use its Lighthouse result to diagnose the tested scenario and its field result to characterize eligible Chrome experiences at the reported scope. [Google API comparison](https://developers.google.com/codelabs/chrome-web-vitals-psi-crux) · [CrUX API](https://developer.chrome.com/docs/crux/api) · [PageSpeed Insights field and lab data](https://developers.google.com/speed/docs/insights/v5/about)

## Comparable measures

Recover what was measured, the unit, numerator, denominator, eligibility rules, period, version and statistic. The same label can conceal different implementations. Server logs miss requests that never reach the server. Synthetic probes observe the conditions they exercise. A specification establishes the stated contract, and an observed result supports actual behavior under the measured conditions. Recompute on a common basis when the components allow it. Qualify a comparison based on a shared subset by naming that subset. Check that the samples or settings cover the conditions that matter before extending a finding to a new population or deployment. [ONS dimensions of quality](https://www.ons.gov.uk/methodology/methodologytopicsandstatisticalconcepts/qualityinofficialstatistics/qualitydefined) · [Google SRE on indicator specifications and measurement](https://sre.google/workbook/implementing-slos/) · [National Academies on generalizability](https://www.nationalacademies.org/read/25303/chapter/6)

## Weighting and grouping

For an overall observed rate across disjoint groups using the same definition, divide the total successes by the total eligible units. Equal weights describe the mean of group rates. When populations have different mixes, examine comparable strata for differences masked or reversed by the aggregate. To compare rates at a common mix, use a defined target distribution and data for its strata. Estimate a pooled percentile from observations or compatible distribution summaries such as histograms. [NIST on weighted means](https://www.itl.nist.gov/div898/software/dataplot/refman2/ch2/weigmean.pdf) · [Stata on direct standardization](https://www.stata.com/manuals/svydirectstandardization.pdf) · [Prometheus on aggregation and quantiles](https://prometheus.io/docs/practices/histograms/)

Pool estimates for a defined common quantity or a meaningful average across settings. Precision weights reflect estimated variability. Assess measurement bias and applicability separately, including for large samples. If a pooled result hides differences by setting, version or population, state the findings for those groups. Treat explanations discovered through subgroup comparisons as hypotheses until checked. [Cochrane on weighting and heterogeneity](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-10)

## Missing results

Check whether expected units, runs or outcomes are absent and whether their availability could depend on their values. Count zero only for observations that could have registered the event. When eligible counts and outcome limits are known, compute bounds by giving missing outcomes their lowest and highest possible values. State any assumptions used to narrow the bounds. When coverage is uncertain, describe what the source observed and which groups it may have missed. [Cochrane on missing evidence](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-13) · [Manski on identification with missing data](https://doi.org/10.1016/j.ijar.2004.10.006)

### Support ticket example

A dashboard reports 45 of 50 priority tickets resolved within 24 hours. An all-ticket export for the same period includes those 50 and reports 180 timely resolutions among 300 known outcomes, with 20 outcomes missing. Treating 90% and 60% as conflicting findings overlooks the nested denominators. Among the remaining known outcomes, the rate is `(180 − 45) / (300 − 50) = 54%`. Across all 320 tickets the rate ranges from `180 / 320 = 56.25%` to `200 / 320 = 62.5%`. Exceeding 60% requires at least 13 of the missing outcomes to be timely resolutions.

## Remaining disagreement

Compare aligned effect estimates directly. If one clears a statistical threshold and the other falls short, quantify uncertainty in their difference where possible, accounting for shared data. Keep sampling uncertainty distinct from plausible changes in coverage, methods or overlap. Recheck the conclusion under the assumptions that could change it and identify which observation would resolve a material disagreement. [Gelman and Stern on comparing estimates](https://sites.stat.columbia.edu/gelman/surveys.course/GelmanStern2006.pdf) · [Cochrane on sensitivity analysis](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-12)
