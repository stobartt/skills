# Representing rules and relationships

## One policy, four readings

An illustrative studio rents booths. Solo costs $9 per hour for one person. Duo costs $15 per hour for one or two people. A cancellation at least 24 hours before the booking earns a full refund except on a promotional booking. A studio closure always earns a full refund. Other cancellations earn none.

### Text for a one-off answer

“Book Solo at $9 per hour if you're alone or Duo at $15 per hour for two. If the studio closes, you'll get a full refund on any booking. Otherwise only regular bookings canceled at least 24 hours ahead qualify for a refund.”

For a pair asking about a single visit, this answers both immediate questions. It hides the fact that a single visitor can also book Duo. A request to list all eligible options needs that fact.

### Table for repeated comparison

| People | Eligible booths and hourly price | Cheapest |
| --- | --- | --- |
| 1 | Solo $9, Duo $15 | Solo |
| 2 | Duo $15 | Duo |

For a refund lookup, a separate table isolates the conditions that actually affect the answer.

| Reason | Promotional | Regular |
| --- | --- | --- |
| Studio closure, any notice | Full | Full |
| Other cancellation, at least 24 hours ahead | None | Full |
| Other cancellation, less than 24 hours ahead | None | None |

A single cross-product of party size, booth, promotion and notice would repeat the same policy. Separating the lookups removes a false suggestion that booth choice affects refunds.

### Diagram for dependencies

```text
Party size → eligible booths → compare hourly prices → cheapest eligible booth

Studio closure ─┐
Promotion ──────┼→ refund rule → full refund or none
Notice ─────────┘
```

Arrows mean “is an input to.” The diagram locates which facts each decision needs. It leaves out prices and precedence, so a person settling a refund needs the rule or table as well. If a graphic carries essential meaning, include that meaning in its text equivalent.

### Tree for one case at a time

1. How many people? For one, Solo is cheapest. For two, choose Duo. A larger party has no single qualifying booth under these terms.
2. Was the booking canceled because the studio closed?
   - Yes → refund in full.
   - No → was it a promotional booking?
     - Yes → no refund.
     - No → refund in full for at least 24 hours' notice. Otherwise give no refund.

If the studio closes one hour before arrival, even a promotional booking qualifies for a full refund. If a customer cancels a promotional booking while the studio stays open, the refund is zero. A regular customer canceling exactly 24 hours ahead qualifies. Starting with an unconditional “promotional bookings are final” would give a wrong answer in the first case.

## When a tree breaks down

- **Overlapping entitlements.** If fees accumulate, a tree that stops at the first match can drop valid charges. List applicable charges separately and state how they combine. For exclusive outcomes, test for gaps and overlaps. This distinction draws on [OMG decision table hit policies](https://www.omg.org/spec/DMN/1.4/PDF#page=82). A formal notation is optional.
- **Multiple parents.** An exhibit can belong to a period and a region. A single hierarchy hides one way in. Choose the most useful route and cross-link the other, or use a matrix for lookup across both dimensions.
- **Parallel work.** “After clearance and packing, dispatch” requires both results. A simple sequence can invent a dependency between clearance and packing. Give each activity an owner, label the join as “both required” and trace a delay on either side.
- **Causal claims.** “Demand increased after the campaign” supports a timeline. A causal arrow adds a claim about what produced the increase. Show a proposed mechanism with an explicit status and the evidence or test that would distinguish it from a competing explanation.

## Evidence and limits

[Larkin and Simon](https://doi.org/10.1111/j.1551-6708.1987.tb00863.x) modeled how grouping related facts spatially changes the effort required for particular inferences. The comparisons above are design judgments based on that mechanism. [GOV.UK's eligibility pattern](https://design-system.service.gov.uk/patterns/check-a-service-is-suitable/) uses guided questions for complex conditions and keeps simple rules on the start page. A staffed desk doing repeated comparisons may favor a table over that guided journey.

For an accessible table, preserve row and column associations in the target format. If the medium loses those associations, split the table or use labeled records. See [W3C on tables](https://www.w3.org/WAI/tutorials/tables/) and [complex images](https://www.w3.org/WAI/tutorials/images/complex/).
