# Module 03: Backend Architecture

> Status: 🔒 Locked (complete Module 02 to unlock)
> Estimated Time: 2 weeks
> Part: 2 — The Layers

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Explain what a web/application server does when a request arrives
- [ ] Structure backend code into clear layers (controller / service / repository)
- [ ] Describe routing and the role of middleware
- [ ] Choose between server sessions and tokens for managing user state
- [ ] Decide what work should be done in the background vs in the request
- [ ] Manage configuration cleanly across environments

---

## Topics

- [3.1 The Web / Application Server](3.1-web-application-server.md)
- [3.2 Layered Architecture & MVC](3.2-layered-architecture-mvc.md)
- [3.3 Routing & Middleware](3.3-routing-and-middleware.md)
- [3.4 Sessions vs Tokens](3.4-sessions-vs-tokens.md)
- [3.5 Background Jobs & Async Work](3.5-background-jobs-async-work.md)
- [3.6 Configuration & Environments](3.6-configuration-and-environments.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 3.1: Describe what your backend does between receiving a request and sending a response
- [ ] Exercise 3.2: Take one endpoint and split it into controller, service, and repository responsibilities
- [ ] Exercise 3.3: List the middleware a login request should pass through, in order
- [ ] Exercise 3.4: Compare sessions vs JWT for a given app and pick one with reasons
- [ ] Exercise 3.5: Identify one task that should move out of the request into a background job
- [ ] Exercise 3.6: Draw how config differs across dev / staging / prod for one app

---

## Module Assessment
- Pass when: all exercises done + you can defend a layered design for one endpoint
- Milestone: Design the backend layering for a small feature (e.g. "place an order") end to end
- Unlocks: Module 04 (Data Layer)
