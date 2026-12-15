---
layout: approach
title: "Bitemporal Data Management"
tags: [suitable, reliable]
aka: [Valid Time and Transaction Time]
supported_qualities: [auditability, reproducibility, correctness, traceability]
supported_qualities_notes:
  auditability: "An auditor sees what the system knew at any past moment, not only what it knows today."
  reproducibility: "Re-running a calculation at its original record time returns the original inputs, even after later corrections."
  correctness: "Late changes take effect for the period they apply to, so back pay and recalculations start from the right value."
  traceability: "Record periods show in which order values for the same date replaced each other, so a changed result leads back to its correction."
tradeoffs: [code-complexity, usability, performance, privacy]
tradeoff_notes:
  code-complexity: "Every read needs a point on both axes, and one correction can split a period into several rows. Joins between bitemporal tables must align both periods. A forgotten condition still returns plausible rows, so the error surfaces in totals rather than as a failure."
  usability: "Every edit raises the question whether the old value was wrong or has changed, and from which date. Users who think in one date per record need training and a form that separates corrections from changes."
  performance: "Corrections add rows and remove none, so frequently corrected entities accumulate versions that every query has to filter. Without indexes covering both periods, or a separate table for currently believed rows, everyday lookups slow down as history grows."
  privacy: "Superseded rows keep personal data that the current view no longer shows, and erasure and retention duties apply to them as well. Database-managed history often rejects ordinary deletes, so erasure needs its own privileged and logged path."
intent: "Record when a fact applied and when the system learned of it, so late corrections never erase what past decisions were based on."
mechanism: "Give each row two periods: valid time, set by the business, and record time, assigned by the database. A correction closes the record period of the superseded row and inserts replacements; business values are never overwritten. Queries fix one point on each axis."
applicability: "Use where facts change retroactively and past decisions must stay explainable: payroll, insurance, pricing, tax. Skip when corrections never arrive late, when one time axis suffices, or when archiving each issued document with its inputs answers every audit question."
related: [preserve-facts-derive-interpretations, event-sourcing]
related_notes:
  preserve-facts-derive-interpretations: "Bitemporal data handles facts that turn out wrong or late; preserving facts handles interpretations that change while the facts stand."
  event-sourcing: "An event log supplies record time through its append order; answering bitemporal questions also requires an effective date on each event."
related_requirements: [every-data-modification-is-logged, reinterpret-domain-concept-from-historical-facts]
related_requirements_notes:
  every-data-modification-is-logged: "Record time preserves every superseded value and when it was replaced; the audit trail still has to add who changed it and why."
  reinterpret-domain-concept-from-historical-facts: "Running both interpretations at the same record time keeps later corrections out, so every difference stems from the interpretation."
permalink: /approaches/bitemporal-data-management
---

A pay rise takes effect in January, but HR enters it on 12 March. Payroll faces two questions: what do we owe for January, and what did we know when we issued the January payslip? A table with one time axis can answer only one of them.

Bitemporal data management stores both axes. **Valid time** states when a fact applies in the business. **Record time** (*transaction time* in the literature) states when this system held it to be true.

![Valid time runs horizontally, record time vertically. Until 12 March, row 1 records a salary of 5,000 for all dates. From 12 March on, row 2 records 5,000 for dates before 1 January and row 3 records 5,400 from 1 January. Two queries for 31 January return 5,000 as known on 25 January and 5,400 as known today, a difference of 400 back pay.](/assets/img/approaches/bitemporal-data-management.svg)

## How It Works

- Half-open periods, `[from, to)`, meet without gap or overlap.
- The business sets valid time, past or future. Only the database sets record time.
- A correction runs in one transaction. An extra row keeps the old value for valid dates the correction leaves untouched.
- A database constraint rejects overlapping valid periods per key among currently believed rows.
- Each payslip, quote, or report stores the record time it was calculated with.
- Views or a repository default to "valid now, as known now".

## Example

On 12 March the raise closes row 1 and inserts rows 2 and 3 (record time shortened to dates):

| row | salary | valid from | valid to | recorded from | recorded to |
|----:|-------:|------------|------------|------------|------------|
| 1 | 5,000 | 2025-01-01 | open | 2024-12-10 | 2026-03-12 |
| 2 | 5,000 | 2025-01-01 | 2026-01-01 | 2026-03-12 | open |
| 3 | 5,400 | 2026-01-01 | open | 2026-03-12 | open |

```sql
-- :valid_on = 2026-01-31, :known_at = 2026-01-25  -> row 1: 5,000 (January payslip)
-- :valid_on = 2026-01-31, :known_at = now         -> row 3: 5,400 (400 back pay for January)
SELECT salary
FROM   salary_history
WHERE  employee_id   = :employee
  AND  valid_from    <= :valid_on AND (valid_to    > :valid_on OR valid_to    IS NULL)
  AND  recorded_from <= :known_at AND (recorded_to > :known_at OR recorded_to IS NULL);
```

## Failure Modes

- A query omits the record-time condition, finds both 5,000 and 5,400 for January, and counts the employee twice.
- The entry form asks for one date only. Corrections become changes from today, and earlier dates keep the wrong value.
- Many databases stamp rows with the transaction's start time. A transaction that begins before a report and commits after it changes the report's rerun. Reading behind the oldest open write transaction prevents this.
- An import copies the source's record time, and the history claims knowledge this system lacked.
- Salaries are bitemporal but tax rates are not, so a recalculated payslip mixes past and present.

## Verification

- Recalculate at least 100 payslips with inputs corrected after issue, each at its stored record time: 100% match the originals.
- Hold a write transaction open across a report run, commit, and rerun the report at its stored record time: identical results.
- A scheduled check finds 0 row pairs per key that overlap in both periods.
- Application accounts fail in 100% of attempts to set record time or change a closed row.
- With ten times the expected corrections loaded, p95 latency of the current-value lookup stays within budget.

## Variants and Related Tactics

- SQL:2011 covers record time with system-versioned tables and valid time with application-time periods. Many databases implement only one; constraints and triggers supply the other.
- [Preserve Facts, Derive Interpretations](/approaches/preserve-facts-derive-interpretations) complements this tactic: record time returns a past decision's inputs, retained policy versions its rules.
- [Event Sourcing](/approaches/event-sourcing) decides how state is stored, not which times a fact carries. Its events still need an effective date.

## References

- [Bitemporal History](https://martinfowler.com/articles/bitemporal-history.html) — Martin Fowler (2021)
- [Temporal features in SQL:2011](https://doi.org/10.1145/2380776.2380786) — Krishna Kulkarni, Jan-Eike Michels, SIGMOD Record 41(3) (2012)
- [*Developing Time-Oriented Database Applications in SQL*](https://www2.cs.arizona.edu/~rts/tdbbook.pdf) — Richard T. Snodgrass (Morgan Kaufmann, 1999)
