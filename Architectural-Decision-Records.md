## ADR-001 Use relational store for customer survey service

**Status:** Accepted

**Context:**

The Survey Service, that provides surveys to customers, needs to store the surveys results.
We can use relational (Postgres, MySQL) or document storage (MongoDb).

**Decision:**

We will use relational store for survey service

**Consequences**

We will have a structured model data for questions, options and user responses, what improve consistency, data integrity, enable complex queries for analytics and easy integration with BI tools. But will have rigid schema, difficul hard to scale horizontally.

**Governance**
 - Define Clear Data Models and Ownership (using Entity Framework Core to model entities and enforce schema alignment).
 - Enforce Referential Integrity (use foreign keys, primary keys, constraints)
 - Apply annotations and Fluent API to enforce constraints 
 - Add Soft Deletes using IsDeleted flags rather than hard deletes for auditability.
 - Use role-based access control for actions like creating or viewing survey results.


## ADR-002: Use of queues for asynchronous messaging between order and downstream services

**Status:** Accepted

**Context**

The trading service must inform downstream services, for now its the notification and analytics services, about new items available for sale and about all transactions. This can be done through synchronous messaging (using REST) or asynchronous messaging (using queues or topics).

**Decision**

We will use queues for asynchronous messaging between the trading and downstream services.

Using queues makes the system more extensible, since each queue can deliver a different kind of message. Furthermore, since the trading service is aware of any subscribers, adding a new consumer involves modifying it which improves the security of the system.

**Consequences**

Queues mean a higher degree of coupling between services. We will need to provision queuing infrastructure. It will require clustering to provide for high availability. If additional downstream services (in addition to the ones we know about) need to be notified, we will have to make modifications to the trading service.
