## **001 Use relational store for customer survey service**

**Status:** 
Request For Comments

**Context:**
We need to simplify how we store customer survey responses. The data currently resides in a relational store, and its rigid schema requirements have become challenging as we evolve the surveys (for example, introducing different or extended surveys for our premium customers).
There are various options available to us, like the JSONB data type in PostgreSQL or document stores such as MongoDB.



## 002: Use of queues for asynchronous messaging between order and downstream services

**Status:** Accepted

**Context**

The trading service must inform downstream services, for now its the notification and analytics services, about new items available for sale and about all transactions. This can be done through synchronous messaging (using REST) or asynchronous messaging (using queues or topics).

**Decision **

We will use queues for asynchronous messaging between the trading and downstream services.

Using queues makes the system more extensible, since each queue can deliver a different kind of message. Furthermore, since the trading service is aware of any subscribers, adding a new consumer involves modifying it which improves the security of the system.

**Consequences **

Queues mean a higher degree of coupling between services. We will need to provision queuing infrastructure. It will require clustering to provide for high availability. If additional downstream services (in addition to the ones we know about) need to be notified, we will have to make modifications to the trading service.
