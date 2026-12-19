# Lesson 1.3 — Understanding Business Processes and Workflows

## Purpose

A software system often supports an existing business process. Understanding that process helps ensure the proposed system reflects real work rather than an imagined version of it.

## 1. Business process

A business process is a set of related activities performed to achieve an outcome. Examples include:
- Processing an online order.
- Registering a student.
- Approving a construction purchase.
- Recording a farm harvest.
- Handling a customer support request.

## 2. Workflow

A workflow describes how work moves through activities, people, decisions, and hand-offs.

A useful workflow description identifies:
- The event that starts the process.
- The person or role responsible for each activity.
- The information required.
- Decisions and approval points.
- Outputs and hand-offs.
- Exceptions and unsuccessful paths.
- The event that completes the process.

## 3. Current state and future state

- **Current-state (as-is):** how the process actually works today.
- **Future-state (to-be):** how the process should work after improvements.

Document the current state before designing the future state. Otherwise, important workarounds and exceptions may be missed.

## 4. Illustrative harvest workflow

1. Produce is harvested at a farm.
2. A worker records the crop, quantity, farm, and date.
3. Produce is transported to the central warehouse.
4. Warehouse staff inspect and count the delivery.
5. An authorised employee confirms the received quantity.
6. The system records the delivery and any discrepancy.
7. Inventory is updated according to the agreed business rules.
8. Managers review current records and reports.

The harvested quantity and received quantity must remain distinct. If 500 kg is recorded as harvested but 470 kg arrives, the 30 kg difference should be visible for investigation rather than silently overwriting one value.

## 5. Exceptions matter

Ask what happens when:
- A delivery is late.
- The quantity received differs from the quantity dispatched.
- A record is entered twice.
- A user lacks permission.
- A device or network is unavailable.
- An approval is rejected.

A workflow that describes only the ideal path is incomplete.

## 6. Process improvement

Look for unnecessary delays, duplicate entry, unclear ownership, avoidable hand-offs, missing checks, and weak recordkeeping. Do not automate a confusing process without first deciding whether it should be improved.

## Review points

Understand the process from beginning to end, including roles, decisions, information, hand-offs, and exceptions.
