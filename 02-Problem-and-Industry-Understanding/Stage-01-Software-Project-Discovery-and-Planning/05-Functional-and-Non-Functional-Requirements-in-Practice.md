# Lesson 1.5 — Functional and Non-Functional Requirements in Practice

## Purpose

Requirements commonly describe either system behaviour or the quality and operating conditions expected of the system.

## 1. Functional requirements

A functional requirement describes a capability or behaviour the system must provide.

Examples:
- An authorised worker can create a harvest record.
- Warehouse staff can confirm a delivery.
- A manager can view recorded inventory.
- The system records which user created a transaction.
- A user can search for a delivery by reference.

Functional requirements often use phrases such as “the system shall allow” or “the system shall record.”

## 2. Non-functional requirements

A non-functional requirement describes a quality attribute, operating condition, or constraint on the system.

Common categories include:
- **Security:** access is restricted to authorised users.
- **Performance:** operations complete within an agreed time under defined conditions.
- **Availability:** the system is accessible for an agreed proportion of required operating time.
- **Usability:** intended users can complete tasks with suitable clarity and effort.
- **Reliability:** the system behaves consistently and handles failures appropriately.
- **Maintainability:** the system can be corrected and changed safely.
- **Compatibility:** it works with agreed devices, browsers, or environments.
- **Scalability:** it can handle expected growth.

## 3. Make quality requirements measurable

Weak: “The system must be secure.”

More useful: “Only users assigned the Warehouse role can confirm a delivery.” This can be tested.

Weak: “Reports must be quick.”

More useful: “For the agreed test dataset and operating conditions, the inventory report should load within the response-time target approved by stakeholders.”

A target is only meaningful when its measurement conditions are clear.

## 4. Both types are necessary

A system may provide every requested feature but still be unsuitable if it is unreliable, difficult to use, or insecure. Conversely, a highly available system is not useful if it does not support the required business activities.

## 5. Illustrative examples across industries

| Industry | Functional requirement | Non-functional requirement |
|---|---|---|
| Education | A lecturer records attendance | Only authorised staff can access class records |
| E-commerce | A customer places an order | Checkout meets an agreed response-time target |
| Construction | A supervisor records a site delivery | Records remain available to authorised users |
| Telecommunications | An agent records a service complaint | Customer information is protected by access controls |
| Agriculture | Staff record harvest quantities | The system preserves an audit history |

## Review points

Functional requirements describe what the system does. Non-functional requirements describe how well or under what conditions it must operate. Both should be clear and testable.
