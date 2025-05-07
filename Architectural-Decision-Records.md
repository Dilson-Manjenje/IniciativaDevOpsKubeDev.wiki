# **Archictectural Decision Records**

## **001 Use relational store for customer survey service**

**Status:** 
Request For Comments

**Context:**
We need to simplify how we store customer survey responses. The data currently resides in a relational store, and its rigid schema requirements have become challenging as we evolve the surveys (for example, introducing different or extended surveys for our premium customers).
There are various options available to us, like the JSONB data type in PostgreSQL or document stores such as MongoDB.
