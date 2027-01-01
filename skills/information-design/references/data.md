# Showing quantitative relationships

## Fix the comparison before drawing

Identify the observation, unit, period, denominator, population and statistic. Match the measure to the question. Counts give workload. Rates compare frequency per unit of exposure. A change from 4% to 6% is 2 percentage points, or 50% relative to the starting rate. A relative change from zero is undefined.

Check duplicate records, changing group composition, unequal exposure and shifts in definitions. For compatible disjoint groups, divide total events by total exposure to get the overall rate. Equal weighting gives the mean of the group rates. If changing group sizes affect interpretation, show the group rates alongside the total and keep their numerators and denominators visible in labels or an adjacent table. [Kievit and colleagues](https://pmc.ncbi.nlm.nih.gov/articles/PMC3740239/) illustrate how aggregation can reverse an association. A subgroup difference alone cannot explain its cause.

## One dataset, different impressions

Illustrative inspection results follow. Each item was checked once.

| Workshop | Items checked | Faults | Fault rate |
| --- | ---: | ---: | ---: |
| North | 800 | 32 | 4% |
| South | 100 | 8 | 8% |
| Total | 900 | 40 | 4.44% |

- **Table.** Readers can recover the denominators and verify that the overall rate is 40/900. An unweighted average of the workshop rates would give 6%.
- **Count bars.** With a common zero, North's bar is four times as long. This answers where the repair workload lies.
- **Rate dots.** On a shared percentage scale, South's rate is twice North's. Label the denominators. A line between the two workshops would suggest an ordering or transition the data lack.

Which display to publish depends on the decision. For staffing, use counts. For comparing observed incidence, show the rates and bases. For claims about future performance, first establish what the inspections represent and how estimates vary.

## Choose the encoding

- **Magnitude and rank.** Use a common position scale for close comparisons. Length bars need a meaningful zero. A focused dot or line scale can reveal a small difference when the axis limits, baseline and absolute size remain clear. Align scales across comparable panels. A second axis can create a visual coincidence through arbitrary scaling. Prefer aligned panels or a clearly defined common index.
- **Time.** Distinguish period totals from snapshots. Preserve elapsed intervals. Leave a visible, explained gap for a lost observation. Mark estimates or interpolations separately from observations. If continuity is unwarranted, use unconnected marks. Mark definition changes at the break.
- **Distribution.** Compare spread, tails and clusters when the center alone could mislead. For small samples show individual values and repeated observations. For histograms compare common bin boundaries and check whether an apparent peak survives a reasonable change in bin width. With unequal widths use a density scale so area carries frequency. Distinguish sample sizes when normalizing.
- **Uncertainty.** If uncertainty could change the reading, show and name the relevant interval, level and quantity. Use uncertainty for the difference when comparing estimates, accounting for pairing or shared inputs. Interval overlap alone cannot establish equality. Separate a range of scenarios, variation among observations and uncertainty about an estimate. If the inputs cannot support a range, say what is unknown.

## Inspect the rendered result

Check plotted values against the source, including a zero, an extreme, a gap and a boundary where present. An automatic axis starting at the smallest positive value can shrink its bar to zero height. Confirm that this observation, a true zero and a missing period remain distinguishable in the output.

Inspect sorting, automatic aggregation, date spacing, axis limits, labels and rounding after rendering or export. Check the smallest intended view without hover or color. Supply the comparison in text and accessible values when readers need exact numbers. If only a specification was produced, identify any rendering checks still open.

## Evidence and limits

[Heer and Bostock](https://vis.stanford.edu/files/2010-MTurk-CHI.pdf) found higher accuracy for position than for angle or area in their proportion tasks. [Zacks and Tversky](https://pubmed.ncbi.nlm.nih.gov/10586582/) found that bars elicited more discrete comparisons and lines more trend descriptions. These studies concern particular judgments. [Saket and colleagues](https://arxiv.org/abs/1709.08546) compared performance across tasks, a reason to test the intended reading before choosing a chart by habit.

Practical references include ONS guidance on [axes](https://service-manual.ons.gov.uk/data-visualisation/guidance/axes-and-gridlines), [missing periods](https://service-manual.ons.gov.uk/data-visualisation/chart-types/line-chart) and [uncertainty](https://service-manual.ons.gov.uk/data-visualisation/guidance/showing-uncertainty-in-charts), [NIST on histograms](https://www.itl.nist.gov/div898/handbook/eda/section3/histogra.htm) and [research on overlapping intervals](https://pubmed.ncbi.nlm.nih.gov/15841249/).
