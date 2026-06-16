# Web Application Architecture Classroom

Your personal Web App Architecture learning workspace — powered by an adaptive AI mentor.

---

## What this classroom covers

How modern web applications are built and put together — from the browser, through the network, into the backend, the data layer, and out to production. You will learn how a request flows end to end, how each layer is structured, and how to make the right architecture trade-offs for performance, scale, and security.

---

## Quick Start

New here? Two steps to get going:

**Step 1 — Initialize your classroom**

Type `/init-classroom` in the chat. The mentor will walk you through setting up your profile, entry point, and first week plan — all in one guided flow.

**Step 2 — Start and end every session**

Type `/start` to begin each session. When you are done, type `/done` — the mentor will save your progress, update your streak, and prepare a summary for next time.

That is it — come back next session and type `/start` again to keep your momentum going.

---

## Commands

| Command            | Description                                               |
| ------------------ | --------------------------------------------------------- |
| `/init-classroom`  | First-time setup — guided profile, entry point, week plan |
| `/start`           | Begin session — greet + last summary + what's next        |
| `/done`            | End session — update progress files and sign off          |
| `/teach`           | Teach current topic with real example + guiding questions |
| `/teach [topic]`   | Teach a specific topic e.g. `/teach CSR vs SSR`           |
| `/next`            | Advance to next topic (checks unlock criteria first)      |
| `/exercise`        | Give today's exercise for current topic                   |
| `/check`           | Review and score what I just wrote above                  |
| `/submit-hw`       | Submit homework — mentor reviews and scores it            |
| `/progress`        | Show module progress table and streak                     |
| `/commit`          | Save today's session to git                               |

---

## Folder Structure

```
web-application-architecture/
├── README.md               ← You are here
├── CLAUDE.md               ← Mentor rules (do not edit)
├── me.md                   ← Your profile — fill this in first!
├── CURRENT.md              ← Session snapshot (auto-updated by mentor)
├── corrections.md          ← Misconceptions the mentor has corrected
│
├── plan/
│   ├── roadmap.md          ← Full learning path with your entry point
│   └── this-week.md        ← Your plan for this week
│
├── progress/
│   ├── log.md              ← Session-by-session history
│   ├── streaks.md          ← Streak tracker + milestone badges
│   └── log-archive.md      ← Older sessions (archived here)
│
├── notes/
│   └── journal.md          ← Your post-session reflections
│
├── modules/                ← Learning content by topic
│   ├── 01-foundations/                ← What is a web app, request lifecycle, tiers
│   ├── 02-frontend-architecture/      ← Browser, rendering (CSR/SSR/SSG), SPA, state
│   ├── 03-backend-architecture/       ← App servers, layered/MVC, sessions, jobs
│   ├── 04-data-layer/                 ← Databases, ORM, caching, object storage
│   ├── 05-apis-and-communication/     ← REST, GraphQL, WebSockets, auth
│   ├── 06-scaling-and-performance/    ← Load balancing, caching layers, CDN, statelessness
│   ├── 07-deployment-and-infrastructure/ ← Hosting, reverse proxy, containers, CI/CD
│   ├── 08-web-security/               ← OWASP Top 10, TLS, CORS, CSP, auth security
│   ├── 09-architecture-patterns/      ← Monolith, microservices, serverless, JAMstack, BFF
│   └── 10-reliability-observability/  ← Logging, monitoring, resilience, capstone
│
├── exercises/              ← Practice exercises (daily + weekly)
├── assessments/            ← Quizzes and design challenges
└── projects/              ← Mini projects and capstone
```

---

## Learning Path

```
Part 1 → The big picture: how a web app fits together (Modules 1–2)
Part 2 → The layers: backend, data, APIs (Modules 3–5)
Part 3 → Production: scale, deploy, secure (Modules 6–8)
Part 4 → Putting it together: patterns + reliability + capstone (Modules 9–10)
```

See [plan/roadmap.md](plan/roadmap.md) for the full plan, your adaptive entry point, and what you can skip based on your background.

---

## Tips

- Study 1–2 hours per session, 3–5 sessions per week
- Always start with `/start` and end with `/done`
- Every module has an exercise — do it before moving on
- Keep a real web app open in your browser and inspect it as you learn (DevTools → Network tab is your friend)
- Don't skip the journal — 5 bullet points after each session is enough
- If something is confusing, just ask in chat
- The mentor teaches in your preferred language (set in `me.md`)
