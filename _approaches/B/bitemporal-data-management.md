---
layout: approach
title: "Bitemporal Data Management"
tags: [suitable, reliable]
aka: [Valid Time and Transaction Time]
supported_qualities: [auditability, reproducibility, correctness, traceability]
supported_qualities_notes:
  auditability: "Auditors can see which facts the system held when it made a decision."
  reproducibility: "Retaining all input histories and the original calculation rules lets teams reproduce a decision after later corrections."
  correctness: "Late changes take effect for the period they apply to, so back pay and recalculations start from the right value."
  traceability: "Following successive versions for the same effective date reveals which correction changed a result."
tradeoffs: [code-complexity, usability, performance, privacy]
tradeoff_notes:
  code-complexity: "A correction can split one period into several rows. A join that ignores either time axis can silently double-count salaries."
  usability: "Users must distinguish a new salary from a correction to an earlier one. Forms need to show which periods an edit will affect."
  performance: "Frequent corrections accumulate historical rows. Without suitable indexes or a separate table for current versions, even everyday lookups can slow down as history grows."
  privacy: "Superseded rows keep personal data that the current view no longer shows, and erasure and retention duties apply to them as well. Database-managed history often rejects ordinary deletes, so erasure needs its own privileged and logged path."
intent: "Preserve what a system knew when it made a decision, even after a correction changes the facts for that date."
mechanism: "Give each fact a valid period and a record period. A correction closes the superseded row’s record period and inserts replacements in one transaction. A point-in-time query selects the row that covers both dates."
applicability: "Use this approach when retroactive changes affect decisions you must explain, such as payroll, insurance claims or pricing. A single time axis or an archive of issued documents and their inputs may already answer every audit question."
related: [preserve-facts-derive-interpretations, event-sourcing]
related_notes:
  preserve-facts-derive-interpretations: "Bitemporal history tracks corrections to facts, while preserving facts separately from policies lets teams revise their interpretation."
  event-sourcing: "For bitemporal queries, an event log needs effective dates and a way to map record times to log positions."
related_requirements: [every-data-modification-is-logged, reinterpret-domain-concept-from-historical-facts]
related_requirements_notes:
  every-data-modification-is-logged: "Record history preserves earlier values, while a complete audit trail requires immutable records of every creation, update and deletion."
  reinterpret-domain-concept-from-historical-facts: "Holding both dates fixed lets teams compare two policy versions against the same historical inputs."
permalink: /approaches/bitemporal-data-management
---

**When was it true? And when did we know it?** A pay rise takes effect on 1 January, but HR enters it on 12 March. Payroll must calculate the back pay and explain the original January payslip.

**Valid time** describes when a fact applies in the business. **Record time** (also called *transaction time*) describes when this system held it to be true.

![Valid time runs horizontally and record time vertically. For 31 January, payroll knew about a salary of 5,000 on 25 January (row 1). After the 12 March correction, the salary remains 5,000 before January (row 2) and rises to 5,400 from 1 January (row 3).](/assets/img/approaches/bitemporal-data-management.svg)

[Open the full-size salary diagram](/assets/img/approaches/bitemporal-data-management.svg)

## How It Works

- The business sets the effective date. The persistence layer assigns record time and prevents users from backdating it.
- Each period includes its start and excludes its end. Adjacent periods can share a boundary without counting it twice.
- A correction preserves the old value in separate rows for any unaffected periods before or after the change.
- A constraint prevents overlapping valid periods for the same employee at the same record time.
- Each payslip stores the record time used to calculate it.

## Example

On 12 March, the correction closes row 1 and inserts rows 2 and 3. The table shows record times as dates. In `[start, end)`, ∞ means the period has no known end (`NULL` in the query).

<div class="period-table-wrap" role="region" aria-label="Salary history" tabindex="0" markdown="1">

| Row | Salary | Valid period | Record period |
|----:|-------:|--------------|---------------|
| 1 | 5,000 | [<time>2025-01-01</time>, ∞) | [<time>2024-12-10</time>, <time>2026-03-12</time>) |
| 2 | 5,000 | [<time>2025-01-01</time>, <time>2026-01-01</time>) | [<time>2026-03-12</time>, ∞) |
| 3 | 5,400 | [<time>2026-01-01</time>, ∞) | [<time>2026-03-12</time>, ∞) |

</div>

Set `:valid_on` to 31 January 2026. Run the query twice with different values for `:known_at`.

- **As known on 25 January**, the query returns **5,000** (row 1), the amount on the payslip.
- **After the 12 March correction**, the same query returns **5,400** (row 3). Payroll owes **400** in back pay for January.

```sql
SELECT salary
FROM salary_history
WHERE employee_id = :employee
  AND valid_from <= :valid_on
  AND (valid_to > :valid_on
       OR valid_to IS NULL)
  AND recorded_from <= :known_at
  AND (recorded_to > :known_at
       OR recorded_to IS NULL);
```
{: .wrap-sql }

## Failure Modes

- Omitting the record-time condition returns both January salaries and counts the employee twice.
- A form defaults every change to today and prevents HR from entering the actual effective date.
- Some databases timestamp changes at transaction start. A write that commits after a report runs can then change its rerun. Use commit-aware history or a stable cutoff before any pending writes.
- Importing the source’s record time makes this system appear to know facts before it received them.
- A recalculation uses historical salaries but today’s tax rates because only salaries have a record history.

## Verification

- Choose at least 100 payslips whose inputs changed after issue. Recalculate each at its stored record time with the original rules. All results match the originals.
- Hold a salary update open across a report run, commit it, then rerun at the stored record time. Both reports match.
- A scheduled check finds zero pairs of rows per employee that overlap on both axes.
- Every attempt by a business user to backdate record time or edit a closed row fails.
- With ten times the expected corrections, p95 latency for current salary lookups stays within budget.

## Variants and Related Tactics

- SQL:2011 defines system-versioned tables for record time and application-time periods for valid time.
- [Preserve Facts, Derive Interpretations](/approaches/preserve-facts-derive-interpretations) retains the policies needed to interpret historical inputs.
- [Event Sourcing](/approaches/event-sourcing) records changes in append order. To answer “what did we know on 25 January?”, map that date to a log position and replay events with their effective dates.

## References

- [Bitemporal History](https://martinfowler.com/articles/bitemporal-history.html) — Martin Fowler (2021)
- [Temporal features in SQL:2011](https://doi.org/10.1145/2380776.2380786) — Krishna Kulkarni, Jan-Eike Michels, SIGMOD Record 41(3) (2012)
- [*Developing Time-Oriented Database Applications in SQL*](https://www2.cs.arizona.edu/~rts/tdbbook.pdf) — Richard T. Snodgrass (Morgan Kaufmann, 1999)
