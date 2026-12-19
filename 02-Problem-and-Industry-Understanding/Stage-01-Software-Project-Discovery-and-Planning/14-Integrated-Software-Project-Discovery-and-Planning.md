# Lesson 1.14 — Integrated Software Project Discovery and Planning

## Purpose

This lesson brings together the Stage 1 discovery and planning concepts in one illustrative project. It demonstrates how a business problem can be investigated and translated into a proposed, reviewable project.

## 1. Case study: agricultural harvest and warehouse tracking

An agricultural company operates several farms and a central warehouse. Workers record harvests in notebooks. Managers receive information through calls and messages. Warehouse delivery records are delayed, making inventory difficult to monitor.

### Problem statement

The company lacks a reliable centralised process for recording harvested produce and warehouse deliveries. Inventory is difficult to monitor, reporting is delayed, and management decisions are affected.

This statement describes the problem without prematurely prescribing a specific application.

## 2. Business objectives

The proposed project aims to:
- Improve harvest record accuracy.
- Improve visibility of recorded inventory.
- Reduce delays in recording deliveries.
- Give authorised managers access to current recorded information.
- Support management reporting.

Possible success measures must be validated with stakeholders. Illustrative proposed targets include:
- At least 98% of sampled harvest records match verified source records.
- Authorised managers can view current recorded inventory.
- At least 90% of deliveries are recorded within 15 minutes of arrival.
- Managers can generate agreed inventory reports when needed.

These are proposed targets, not evidence of achieved results.

## 3. Stakeholders and users

| Group | Main concern or need |
|---|---|
| Farm workers | Record harvest information clearly |
| Warehouse staff | Inspect and confirm delivered quantities |
| Farm managers | Monitor activity and discrepancies |
| Management | Review inventory and reports |
| IT/support | Maintain access, reliability, and support |
| Customers | May be affected by stock availability and fulfilment |

The project team should validate these needs with the relevant people.

## 4. Current and proposed workflow

The current process uses notebooks, calls, and messages, with delays in centralising information.

A proposed future workflow is:
1. Produce is harvested.
2. A worker records the crop, farm, quantity, and date.
3. Produce is transported to the warehouse.
4. Warehouse staff inspect and count the delivery.
5. An authorised employee confirms the received quantity.
6. The system preserves the harvest and received quantities separately.
7. Inventory is updated according to approved rules.
8. Managers review inventory and reports.

### Important data distinction

If 500 kg is recorded as harvested and 470 kg is received, the system should preserve both values. The 30 kg difference should be available for investigation. Do not silently replace the original quantity with the received quantity.

## 5. Functional requirements

- **FR-001:** The system shall allow an authorised worker to record a harvest.
- **FR-002:** A harvest record shall include the farm, crop, quantity, and date.
- **FR-003:** The system shall allow authorised warehouse staff to record received deliveries.
- **FR-004:** The system shall preserve harvested and received quantities as separate values.
- **FR-005:** The system shall allow authorised managers to view recorded inventory.
- **FR-006:** The system shall identify the user who created or updated a record.

These requirements are illustrative and should be reviewed and refined with stakeholders.

## 6. Business rule, constraint, and assumption

- **Business rule:** a delivery must be confirmed by an authorised warehouse employee before its received quantity is added to available inventory.
- **Constraint:** the stated maximum project budget is ₦15 million.
- **Assumption:** all farm locations have reliable internet access. This is unverified and must be investigated.

## 7. Scope and MVP

### Proposed MVP

- Harvest records.
- Warehouse delivery records.
- Separate harvested and received quantities.
- Inventory view.
- Basic reports.
- Role-based access.

### Deferred possibilities

- AI crop prediction.
- Supplier management.
- Advanced financial reporting.
- External logistics integrations.

The MVP should still meet agreed security, reliability, usability, and legal requirements.

## 8. Example user story and acceptance criteria

**User story**

“As a warehouse employee, I want to confirm the quantity received for a delivery so that the inventory record reflects what physically arrived.”

**Acceptance criteria**
- An authorised warehouse employee can view a pending delivery.
- The employee can enter and submit the received quantity.
- The system records who confirmed it and when.
- The original harvest or dispatched quantity remains unchanged.
- An unauthorised user cannot confirm the delivery.
- A discrepancy remains visible for appropriate review.

## 9. Backlog and development tasks

A possible first backlog includes:
1. Create and review harvest records.
2. View pending deliveries.
3. Confirm received quantities.
4. Preserve discrepancy information.
5. Display inventory to authorised managers.
6. Produce basic inventory reports.

Each item should have acceptance criteria and be broken into design, implementation, testing, and documentation tasks.

## 10. Feasibility and viability

Assess:
- Technical feasibility: devices, connectivity, hosting, skills, and integration needs.
- Financial feasibility: development, infrastructure, training, support, and ongoing costs.
- Operational feasibility: user readiness, workflow fit, and support arrangements.
- Schedule feasibility: realistic delivery and approval timelines.
- Legal feasibility: applicable privacy, employment, financial, and sector obligations.
- Viability: whether the expected long-term benefits justify total cost and effort.

The connectivity assumption is a key item to validate before deciding on an online-only approach.

## 11. Risks and mitigations

| Risk | Possible response |
|---|---|
| Unreliable connectivity | Test connectivity at each site; assess offline or alternative workflows |
| Incorrect data entry | Use validation, clear field labels, training, and review |
| Unauthorised changes | Apply role-based access and retain an audit history |
| Low user adoption | Involve users in discovery and test the workflow |
| Scope growth | Use an agreed MVP and change-control process |
| Delayed delivery confirmation | Clarify ownership, notifications, and escalation |

## 12. Communication and project records

Maintain appropriate records such as:
- Project brief and problem statement.
- Stakeholder register.
- Current and future process descriptions.
- Requirements and traceability.
- Business rules, constraints, and assumptions.
- Scope and MVP.
- Backlog and acceptance criteria.
- Feasibility assessment.
- Risk register.
- Communication plan.
- Decisions and approval records.

## 13. Approval and next steps

Before development begins, stakeholders should review and approve the problem, objectives, requirements, scope, priorities, constraints, assumptions, and proposed success measures.

Approval does not mean that every detail is permanently fixed. It establishes a shared baseline from which controlled learning and change can occur.

## Stage 1 completion summary

This integrated case demonstrates the discovery and planning sequence:
1. Understand the problem and opportunity.
2. Identify stakeholders and users.
3. Understand the business process.
4. Gather and analyse requirements.
5. Distinguish functional and non-functional requirements.
6. Identify business rules, constraints, and assumptions.
7. Define scope and MVP.
8. Turn requirements into development work.
9. Plan iteratively.
10. Assess feasibility and viability.
11. Communicate and collaborate.
12. Document decisions and requirements.
13. Obtain stakeholder review and approval.

The purpose of discovery and planning is not to create paperwork for its own sake. It is to reduce misunderstanding and give the team a defensible basis for building the right solution.
