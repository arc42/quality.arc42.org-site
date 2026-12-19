---
layout: approach
title: "Undo by Design"
tags: [usable]
aka: [Reversible Actions, Soft Delete]
supported_qualities: [user-error-protection, controllability, learnability]
supported_qualities_notes:
  user-error-protection: "Users reverse a slip themselves, including the slips that a routinely clicked confirmation dialog lets through."
  controllability: "Users decide whether an operation stands for as long as its window is open."
  learnability: "People try out unfamiliar functions when a wrong step is easy to take back."
tradeoffs: [code-complexity, consistency, latency, privacy]
tradeoff_notes:
  code-complexity: "Each operation needs a hold queue, retained state, or an inverse, plus rules for concurrent edits and dependent changes. Every new feature adds a case, and an inverse that nobody tests fails exactly when a user needs it."
  consistency: "While a window is open, two versions of the truth coexist: the interface says \"sent\" or \"deleted\" before the effect is final. Every report, export, and integration needs a rule for held and soft-deleted records, or their numbers disagree with the screen."
  latency: "Holding delays the effect for everyone, including all users who never cancel. Ten seconds suit an email; an alarm, a live chat, or a stock order cannot wait, which rules out the hold mechanism there."
  privacy: "Retained copies are still personal data, so the window needs a justified length and a purge that reaches search indexes and replicas. An erasure request must bypass the window; a system that knows only soft delete confirms a deletion that has not happened."
intent: "Let users take back operations for a stated time, so mistakes stay cheap and confirmation is reserved for what cannot be undone."
mechanism: "Determine when each effect of an operation becomes final. Hold the effect until a window closes, retain the previous state for restoring, or offer a compensating operation. Show users the undo and its deadline; ask for confirmation only where none of the three works."
applicability: "Use for frequent operations whose mistakes users notice soon afterwards: sending, deleting, moving, bulk editing. Skip where an effect is physically or legally final at once, or where waiting causes harm; guard those operations with a safety interlock."
related: [safety-interlocks, saga-pattern]
related_notes:
  safety-interlocks: "Interlocks block an operation before it runs; undo reverses it afterwards. What cannot be undone needs the interlock."
  saga-pattern: "Both use compensating operations: a saga runs them by itself after a failed step, undo offers them to a person after a successful one."
related_requirements: [new-user-completes-core-tasks-without-training, compliance-to-wcag, every-data-modification-is-logged, personal-data-lifecycle-protection]
related_requirements_notes:
  new-user-completes-core-tasks-without-training: "First-time users correct a wrong step on their own instead of asking a facilitator."
  compliance-to-wcag: "The undo notice is one of the notifications a screen reader must announce, and SC 2.2.1 governs how quickly it may expire."
  every-data-modification-is-logged: "An undo enters the audit trail as a modification of its own; the entry it reverses stays."
  personal-data-lifecycle-protection: "Its 24-hour purge after an erasure request leaves no room for a 30-day restore window, so erasure needs a separate path."
permalink: /approaches/undo-by-design
---

"Are you sure?" protects poorly: users confirm by reflex and notice the mistake a second later. Undo by Design moves the safeguard to that second. For every operation it settles when effects become final, how long they stay reversible, and what data that requires. "Undo send" recalls nothing: the server holds the message for ten seconds and cancels a delivery that never started.

[Safety Interlocks](/approaches/safety-interlocks) prevent an operation beforehand; a [Saga](/approaches/saga-pattern) compensates automatically when a step fails. Undo reverses a successful operation that a person regrets.

![Three timelines compare undo mechanisms. Hold: a message waits ten seconds, undo cancels it, and the handover to the mail relay is the point of no return. Retain: a deleted product stays restorable for 30 days until the purge. Compensate: a charge is final at once, and a refund offsets it while both stay on record.](/assets/img/approaches/undo-by-design.svg)

## How It Works

- Split each operation into effects: cancelling an order frees stock, emails the customer, and starts a refund, each final at a different moment.
- **Hold** effects that leave the system: store them with a release time, like a delayed [Transactional Outbox](/approaches/transactional-outbox).
- **Retain** the previous state of internal data (version, soft-delete marker, or before-image) until the purge.
- **Compensate** effects already final with a counter-operation, such as a refund; both stay on record.
- Decide cancel or release on the server in one atomic state change, so exactly one wins.
- By default, undo reaches only the user's own changes. Apply it as a new change with a version check, so a colleague's later edit surfaces as a conflict.
- Decide whether dependent changes block the undo, follow it, or stay and are reported.
- Let users switch off or extend short windows, or offer a timer-free route such as a trash folder (WCAG SC 2.2.1).

## Failure Modes

- A webhook fires at commit: the interface says "undone", but the partner has already acted.
- The hold runs in a browser timer; closing the tab drops the message.
- Undo overwrites a colleague's newer edit.
- A restored folder returns without its links, or revives access revoked meanwhile.
- A restore collides with a product number reassigned since deletion.
- The notice vanishes before keyboard or screen-reader users reach it.

## Verification

- Round trip: undo restores every field, link, and still-valid permission for 100% of held and retained operations.
- Conflict test: undo overwrites 0 later edits by others.
- Race test: 10,000 cancels around the release moment each end cancelled or sent, never both, and the interface agrees.
- Crash test: killing the release worker loses 0 held effects; every retry reuses its idempotency key.
- Purge check: one day after expiry, 0 expired records remain in databases and search indexes.
- Production signal: under e.g. 1% of undo requests arrive too late.

## Variants and Related Tactics

- [Event Sourcing](/approaches/event-sourcing) keeps the history undo needs; reversal rules remain a design task.
- Confirmed commit, a [Dead Man's Switch](/approaches/dead-mans-switch), inverts the default: silence reverts the change.

## Example

Reversibility decisions for the back office of an online shop:

| Operation | Mechanism | Undo window | Point of no return |
|-----------|-----------|-------------|--------------------|
| Send a message to a customer | Hold | 10 seconds, adjustable to 100 | Handover to the mail relay |
| Delete a product | Retain (soft delete) | 30 days | Purge job |
| Change prices in bulk | Retain (previous prices) | 7 days | First order at a new price: undo restores the price list, not that order |
| Charge a customer | Compensate (refund) | As long as the payment provider accepts refunds | The charge itself, so confirm first |

## References

- [User Recovery and Reversal in Interactive Systems](https://doi.org/10.1145/357233.357234) — James E. Archer Jr., Richard Conway, Fred B. Schneider, ACM TOPLAS 6(1) (1984)
- [A Framework for Undoing Actions in Collaborative Systems](https://doi.org/10.1145/198425.198427) — Atul Prakash, Michael J. Knister, ACM TOCHI 1(4) (1994)
- [Never Use a Warning When You Mean Undo](https://alistapart.com/article/neveruseawarning/) — Aza Raskin, A List Apart 241 (2007)
- [WCAG 2.2, SC 2.2.1 Timing Adjustable](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html) — W3C; Level A: users can switch a time limit off, adjust it to at least ten times the default, or extend it; real-time events, essential limits, and limits over 20 hours are exempt
- [WCAG 2.2, SC 3.3.4 Error Prevention (Legal, Financial, Data)](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html) — W3C; Level AA, accepts reversible submissions as one of three options
- ISO 9241-110:2020: Interaction principles — clause 4.5 gives undo as an example of both controllability and use error robustness ([full citation](/references/#iso-9241-110))
