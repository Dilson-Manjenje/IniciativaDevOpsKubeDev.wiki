**Status** Accepted

**Context**

The trading service must inform downstream services (namely the notification and analytics services, for now) about new items available for sale and about all transactions. This can be done through synchronous messaging (using REST) or asynchronous messaging (using queues or topics).

**Decision**
We will use queues for asynchronous messaging between the trading and downstream services.

Using queues makes the system more extensible, since each queue can deliver a different kind of message.
Furthermore, since the trading service is aware of any subscribers, adding a new consumer involves
modifying it which improves the security of the system.

**Consequences**
Queues mean a higher degree of coupling between services.
We will need to provision queuing infrastructure. It will require clustering to provide for high availability.
If additional downstream services (in addition to the ones we know about) need to be notified, we will have to
make modifications to the trading service.
