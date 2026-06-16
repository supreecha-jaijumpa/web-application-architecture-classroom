# Module 10: Reliability & Observability

> Status: 🔒 Locked (complete Module 09 to unlock)
> Estimated Time: 2 weeks + capstone
> Part: 4 — Putting It Together

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Add structured logging that's actually useful in production
- [ ] Define metrics and monitoring with meaningful alerts
- [ ] Explain distributed tracing and why it matters across services
- [ ] Handle errors gracefully and degrade instead of crashing
- [ ] Add health checks and apply core resilience patterns
- [ ] Pull everything together into a complete architecture (capstone)

---

## Topics

- [10.1 Logging](10.1-logging.md)
- [10.2 Metrics & Monitoring](10.2-metrics-and-monitoring.md)
- [10.3 Distributed Tracing](10.3-distributed-tracing.md)
- [10.4 Error Handling & Graceful Degradation](10.4-error-handling-graceful-degradation.md)
- [10.5 Health Checks & Resilience Patterns](10.5-health-checks-resilience.md)
- [10.6 Capstone — Design a Web App Architecture](10.6-capstone.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 10.1: Turn a plain log line into a structured log with the fields you'd want at 2am
- [ ] Exercise 10.2: Define 3 metrics and one alert (with threshold) for an endpoint
- [ ] Exercise 10.3: Explain how a trace ID would help debug a slow multi-service request
- [ ] Exercise 10.4: For one dependency failure, design a graceful fallback
- [ ] Exercise 10.5: Add liveness/readiness checks and a circuit breaker to one service
- [ ] Exercise 10.6: Complete the capstone brief below

---

## Module Assessment
- Pass when: all exercises done + capstone delivered and defended
- Milestone: 🎓 Capstone — a complete, defensible web app architecture

---

## Capstone Brief
Design the architecture for a real web application of your choice. Your deliverable (diagram + short doc) must cover:
1. **Rendering strategy** — CSR/SSR/SSG/ISR and why
2. **Backend layering** — how the server is structured
3. **Data layer** — storage choice, schema sketch, caching plan
4. **API contract** — REST/GraphQL/realtime, auth, versioning
5. **Scaling plan** — statelessness, load balancing, CDN, DB scaling
6. **Deployment** — hosting, containers, CI/CD, zero-downtime
7. **Security posture** — auth, transport, input handling, secrets
8. **Observability** — logging, metrics, alerts, resilience

Then defend your trade-offs to the mentor.
