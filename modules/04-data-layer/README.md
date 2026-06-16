# Module 04: Data Layer

> Status: 🔒 Locked (complete Module 03 to unlock)
> Estimated Time: 2 weeks
> Part: 2 — The Layers

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Choose between SQL and NoSQL storage for a web app feature
- [ ] Model data sensibly for the access patterns of a web app
- [ ] Explain what an ORM / data access layer gives you and its risks
- [ ] Describe connection pooling and transactions and why they matter
- [ ] Add caching to the data layer using the right pattern
- [ ] Handle file uploads and serve large assets via object storage

---

## Topics

- [4.1 Choosing Storage — SQL vs NoSQL](4.1-sql-vs-nosql.md)
- [4.2 Data Modeling for Web Apps](4.2-data-modeling.md)
- [4.3 The ORM & Data Access Layer](4.3-orm-and-data-access.md)
- [4.4 Connection Pooling & Transactions](4.4-connection-pooling-transactions.md)
- [4.5 Caching the Data Layer](4.5-caching-the-data-layer.md)
- [4.6 Files & Object Storage](4.6-files-and-object-storage.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 4.1: For two features, choose SQL or NoSQL and justify against the access pattern
- [ ] Exercise 4.2: Model the tables/collections for a small feature including relationships
- [ ] Exercise 4.3: Spot an N+1 query risk in a sample and describe the fix
- [ ] Exercise 4.4: Explain what would happen without a connection pool under load
- [ ] Exercise 4.5: Apply cache-aside to one read-heavy endpoint and define its invalidation
- [ ] Exercise 4.6: Design an upload flow using signed URLs to object storage

---

## Module Assessment
- Pass when: all exercises done + you can design a feature's data layer with a caching plan
- Milestone: Produce a data design (schema + caching + storage) for one feature
- Unlocks: Module 05 (APIs & Communication)
