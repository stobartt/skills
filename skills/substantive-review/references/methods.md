# Testing fitness for purpose

## Choosing a test

Find the easiest way a weak artifact could pass its own test. Change the task just enough to separate that shortcut from genuine success.

| Intended outcome | What could look successful | More revealing check |
| --- | --- | --- |
| A reader can explain a concept | They repeat the example verbatim | Give a fresh case where a plausible misconception predicts another answer. Ask what determines the answer. |
| An operator completes a procedure | The final screen says “Done” | Compare the actual end state with the promise. Interrupt the step that transfers responsibility and check what can be recovered. |
| A proposal solves the stated problem | Every requested component is present | Trace how one component changes the bottleneck. Compare the outcome if the component were removed. |
| A report supports a conclusion | The figures reconcile within the report | Check the eligible population and upstream exclusions against an independent record. Ask what would reverse the conclusion. |
| A skill improves decisions | Its output follows the prescribed format | Give independent runs the same unfamiliar request with and without the skill. Hide the expected answer and identities. Compare consequential choices and regressions. |

Use the row that exposes the relevant failure. A narrow question may need just one decisive example. [NASA on validation](https://www.nasa.gov/reference/5-4-product-validation/) emphasizes intended use under relevant conditions. The [AQuA Book](https://www.gov.uk/guidance/the-aqua-book) separates conformity to a specification from suitability for use and scales assurance to the stakes.

## Trace the missing dependency

An [independent review of England's school funding formula](https://www.gov.uk/government/publications/national-funding-formula-nff-2024-to-2025-independent-review) describes a mismatch in identifiers after two new local authorities replaced one. Pupil counts for the new authorities were missing from an upstream affordability calculation. Detailed checks concentrated on published outputs. Inspecting only their formatting and internal consistency would leave the missing population undetected.

The transferable check is to reconstruct the expected set independently. For a migration guide, compare the items promised for transfer with the source inventory and destination records, including excluded types. A log of successful transfers alone cannot reveal items never queued.

## Worked review of a procedure

An illustrative archive promises that a reader can recover every annotation after moving an album. The guide says “Export the album, import it, compare page counts, then discard the old copy.” The export specification includes pages and captions. Handwritten annotations live in a separate layer excluded from this export.

**Finding.** The page-count check can pass with every annotation missing. One annotated page is enough to demonstrate the failure. Discarding the original then removes the recovery path if it was the only copy.

**Recommendation.** Keep the count check for missing pages. Before disposal, use a supported path for the annotation layer and verify that the notes reopen on the right pages. If the destination cannot preserve the layer, retain a readable original and narrow the migration promise. Adding a warning alone leaves the promised recovery unsupported.

**What could overturn it.** A verified sidecar transfer and restore step in the companion instructions could close the gap. A screenshot showing one caption after import would leave it open. If the specification were unavailable, report the unverified dependency and a discriminating check instead of asserting data loss.

## Limits of inspection

Choose a perspective that changes what you can observe. The author sees input validation. The recipient may be the only one who can verify delivery. [Basili and colleagues](https://www.cs.umd.edu/~mvz/handouts/emp_pbr.pdf) reported improved team coverage in a requirements inspection experiment. [Lanubile and colleagues](https://collab.di.uniba.it/fabio/wp-content/uploads/sites/5/2014/05/metrics2004_LanubileEtAl.pdf) compared scenarios with focused checklists that already shared a perspective and found no clear added detection benefit from the extra guidance. These comparisons support trying a distinct perspective where it exposes a blind spot. They give no general guarantee for a longer checklist or a simulated reviewer.

Separate what the artifact permits from what people actually do. When comprehension is decisive, observe representative participants attempting a credible task without giving away the solution. Compare the resulting state with the intended outcome even when participants report success. See GOV.UK's guidance on [usability tasks](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing) and [measuring completion](https://www.gov.uk/service-manual/measuring-success/usability-benchmarking-a-website-or-whole-service).
