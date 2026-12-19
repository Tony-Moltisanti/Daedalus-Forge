# Lesson 1.8 — Turning Requirements into Actionable Development Work

## Purpose

Requirements explain what is needed. Development work breaks that need into manageable pieces that a team can design, build, test, and review.

## 1. From need to work item

A common chain is:

Business problem → objective → requirement → user story or work item → tasks → implementation → tests.

Each step should remain connected to the original need.

## 2. User stories

A common user-story format is:

“As a [type of user], I want [capability], so that [benefit].”

Example:

“As a warehouse employee, I want to confirm the quantity received for a delivery, so that inventory reflects what actually arrived.”

A user story is a concise expression of a need, not a complete specification by itself.

## 3. Acceptance criteria

Acceptance criteria describe conditions that must be satisfied for the work item to be accepted.

Example:
- An authorised warehouse employee can open a pending delivery.
- The employee can enter the received quantity.
- The system records who confirmed it and when.
- The system preserves the originally recorded harvested or dispatched quantity.
- An unauthorised user cannot confirm the delivery.

Criteria should be specific enough to guide implementation and testing.

## 4. Break work into tasks

For the delivery-confirmation story, tasks might include:
1. Confirm the delivery data fields and business rules.
2. Design the relevant data structure.
3. Implement the confirmation operation.
4. Enforce role permissions.
5. Record confirmation metadata.
6. Add automated tests.
7. Review and document the behaviour.

Tasks should be small enough to estimate and review.

## 5. Definition of done

A team may define completion to require implementation, code review, tests, acceptance criteria, documentation, and any required security checks. “Code written” does not automatically mean “work finished.”

## 6. Traceability

Keep links between the original requirement, story, tasks, tests, and release. This makes it easier to assess changes and demonstrate that the delivered system addresses the agreed need.

## Review points

Turn validated requirements into user-centred work items, add testable acceptance criteria, break work into manageable tasks, and preserve traceability.
