# Module 07: Deployment & Infrastructure

> Status: 🔒 Locked (complete Module 06 to unlock)
> Estimated Time: 2 weeks
> Part: 3 — Production

---

## Learning Objectives
After completing this module you will be able to:
- [ ] Compare hosting models (VPS, PaaS, serverless, static) and choose one
- [ ] Explain the role of a reverse proxy and TLS termination
- [ ] Containerize a web app and explain why containers help
- [ ] Manage environments and configuration across the pipeline
- [ ] Describe a CI/CD pipeline from commit to production
- [ ] Deploy with zero downtime using blue-green / rolling / canary

---

## Topics

- [7.1 Hosting Models](7.1-hosting-models.md)
- [7.2 Reverse Proxy & Web Server](7.2-reverse-proxy-web-server.md)
- [7.3 Containers for Web Apps](7.3-containers-for-web-apps.md)
- [7.4 Environments & Configuration Management](7.4-environments-config-management.md)
- [7.5 CI/CD Pipelines](7.5-cicd-pipelines.md)
- [7.6 Zero-Downtime Deploys](7.6-zero-downtime-deploys.md)

---

## Exercises
*(Unlocks as each topic is covered)*

- [ ] Exercise 7.1: Choose a hosting model for a small SaaS and justify against cost/control/effort
- [ ] Exercise 7.2: Sketch where a reverse proxy sits and list three jobs it does
- [ ] Exercise 7.3: Write a minimal Dockerfile mentally for an app and explain each layer
- [ ] Exercise 7.4: Define what changes between dev, staging, and prod for one app
- [ ] Exercise 7.5: Draw a CI/CD pipeline from commit to production with the key gates
- [ ] Exercise 7.6: Pick a deploy strategy and describe rollback for it

---

## Module Assessment
- Pass when: all exercises done + you can describe a full path from commit to production
- Milestone: 🚀 Design (or run) a deploy pipeline that ships a web app with zero downtime
- Unlocks: Module 08 (Web Security)
