# Web Application Architecture — Roadmap

A practical path from "I can build a page" to "I can design how a whole web application fits together." Every module ends with a hands-on exercise; the classroom ends with a capstone.

---

## The Four Parts

```
Part 1 — The Big Picture        Modules 1–2   (how a web app fits together; the browser side)
Part 2 — The Layers             Modules 3–5   (backend, data, the API contract between them)
Part 3 — Production              Modules 6–8   (scale it, ship it, secure it)
Part 4 — Putting It Together     Modules 9–10  (patterns, reliability, capstone)
```

---

## Modules

| # | Module | Part | What you'll be able to do |
|---|--------|------|---------------------------|
| 01 | Foundations | 1 | Explain what a web app is and trace a request from click to response |
| 02 | Frontend Architecture | 1 | Choose a rendering strategy (CSR/SSR/SSG) and structure a frontend |
| 03 | Backend Architecture | 2 | Structure a backend into layers and handle sessions, routing, and jobs |
| 04 | Data Layer | 2 | Pick storage, model data, add caching, and manage state in the data tier |
| 05 | APIs & Communication | 2 | Design the API contract (REST/GraphQL/realtime) and secure it |
| 06 | Scaling & Performance | 3 | Make an app stateless and scale it with load balancing, caching, and CDN |
| 07 | Deployment & Infrastructure | 3 | Take a web app from laptop to production with containers and CI/CD |
| 08 | Web Security | 3 | Defend against the OWASP Top 10 and secure auth, transport, and the browser |
| 09 | Architecture Patterns | 4 | Choose between monolith, microservices, serverless, and JAMstack with reasons |
| 10 | Reliability & Observability | 4 | Add logging, monitoring, and resilience — then ship the capstone |

---

## Adaptive Entry Point

Your starting module is chosen from your `me.md` self-assessment during `/init-classroom`.

| If your scores look like… | Start at | You can skim |
|---------------------------|----------|--------------|
| New to web dev overall (most areas 0–3) | Module 01 | nothing — do it all |
| Comfortable frontend, fuzzy backend (Frontend 5+, Backend ≤3) | Module 03 | Modules 01–02 (review only) |
| Solid full-stack dev, weak on architecture (most 5+, Architecture ≤3) | Module 06 | Modules 01–05 (review only) |
| Senior dev moving toward architect (most 6+) | Module 09 | Modules 01–08 (reference as needed) |

> The entry point is a starting line, not a wall. The mentor will pull in earlier topics whenever a gap shows up.

---

## How a module works
1. `/teach` each topic — concept, real example, guiding questions
2. `/exercise` after each topic — apply it
3. One weekly homework — a real slice of a web app
4. `/next` checks the unlock criteria before advancing

---

## Capstone
Design (and, to the depth your goal needs, build) the architecture for a real web application of your choice: rendering strategy, backend layering, data + caching, API contract, scaling plan, deployment pipeline, security posture, and an observability plan. Defend your trade-offs to the mentor.
