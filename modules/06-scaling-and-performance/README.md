# Module 06: Scaling & Performance

> Status: 🔒 Locked (complete Module 05 to unlock)
> Estimated Time: 2 weeks
> Part: 3 — Production

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Explain why statelessness is the key to horizontal scaling
- [ ] Compare vertical and horizontal scaling and pick appropriately
- [ ] Describe load balancing strategies and health checks
- [ ] Place caching at the right layer (browser → CDN → app → DB)
- [ ] Use a CDN to serve static and cacheable content
- [ ] Apply read replicas and understand sharding at a basic level
- [ ] Diagnose and improve Core Web Vitals

---

## Topics

- [6.1 Statelessness & Why It Matters](6.1-statelessness.md)
- [6.2 Vertical vs Horizontal Scaling](6.2-vertical-vs-horizontal-scaling.md)
- [6.3 Load Balancing](6.3-load-balancing.md)
- [6.4 Caching Layers](6.4-caching-layers.md)
- [6.5 CDN & Static Asset Delivery](6.5-cdn-static-delivery.md)
- [6.6 Database Scaling](6.6-database-scaling.md)
- [6.7 Web Performance Optimization](6.7-web-performance-optimization.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 6.1: Find one piece of in-memory server state and explain why it breaks horizontal scaling
- [ ] Exercise 6.2: For a sudden traffic spike, choose vertical or horizontal scaling and justify
- [ ] Exercise 6.3: Pick a load-balancing algorithm for an app and define its health check
- [ ] Exercise 6.4: Map a request and mark every layer a cache could live at
- [ ] Exercise 6.5: Decide what to put on a CDN for one site and set cache headers
- [ ] Exercise 6.6: Identify a read-heavy workload and add read replicas; note the consistency cost
- [ ] Exercise 6.7: Measure a page's Core Web Vitals and propose two fixes

---

## Module Assessment
- Pass when: all exercises done + you can present a scaling plan with caching layers
- Milestone: 🚀 Produce a scaling + caching architecture for an app expecting 10× traffic
- Unlocks: Module 07 (Deployment & Infrastructure)
