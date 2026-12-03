<div align="center">

<img src="assets/banner.svg" width="100%" alt="Taras Trach, Backend and Product Engineer: TypeScript, Node.js, NestJS, AWS" />

<img src="assets/typing.svg" alt="REST APIs on NestJS and PostgreSQL · Queues, billing and integrations · React Native apps in both stores · LLM features with guardrails" />

<br/>

<a href="https://www.linkedin.com/in/taras-trach/"><img src="assets/badge-linkedin.svg" alt="LinkedIn: taras-trach" /></a>&nbsp;
<a href="mailto:tarastrach11@gmail.com"><img src="assets/badge-email.svg" alt="Email: tarastrach11@gmail.com" /></a>&nbsp;
<img src="assets/badge-remote.svg" alt="Open to remote" />

</div>

## About

- Engineer who takes products from the first commit to production and the app stores. 7 years in development, 4 in product teams.
- At **VURV Health**, a US health benefits platform, I built and run the backend (211 REST endpoints, 14 integrations), the React Native app and the AWS infrastructure, and shipped LLM features with budget and safety guardrails.
- Before that: backend developer on an accounting SaaS (Fastify, NestJS) and on 6+ client projects (Node.js, NestJS, Firebase, PostgreSQL), including a CRM for a finance-broker platform.
- What I care about: clear domain boundaries, idempotent jobs, tests that catch real regressions, docs people actually read.
- Most of my work lives in private repositories. The activity below is its public footprint.

## What I build

| | |
|---|---|
| **Backend** | NestJS and PostgreSQL from the first commit: admin and mobile REST APIs, migrations, BullMQ queues, end-to-end tests on a real database |
| **Integrations** | Healthcare vendor APIs behind one sync engine and decision service; Stripe billing with idempotent webhooks and weekly reconciliation |
| **Mobile** | React Native (Expo) app built from scratch: 43 screens, releases in the App Store and Google Play |
| **AI** | Support chat with read-only tools and natural-language analytics over a fixed query catalog, guarded by daily budgets, read-only transactions and an LLM evaluation set |
| **Cloud** | AWS (EC2, RDS, S3, IAM) managed with Terraform and GitHub Actions |

## Own projects

- **[nexus-digest](https://github.com/TarasTrach/nexus-digest)**: a Telegram news digest pipeline (NestJS, Prisma, PostgreSQL with pgvector, BullMQ, Gemini and Claude). It ingests channels, removes ads and duplicates, ranks stories and writes a daily digest. Includes a read-only MCP server with four tools, tested through a real MCP client.
- **CRM for a small services team** (NestJS, Next.js, PostgreSQL, Telegram bot and Mini App). Replaced a legacy system. The public service is isolated by network policy, a host firewall and hardened containers.
- **AI mail-triage service** with a prompt-injection-resistant design: untrusted text in tagged blocks, tool-less model calls, a fail-closed JSON contract and sandboxed attachment processing.
- **Home server** on Debian and Docker Compose: 23 containers, VPN-only access, passkey single sign-on, push-to-deploy on a self-hosted runner.

## Stack

<div align="center">

<img src="assets/stack-core.svg" alt="TypeScript, Node.js, NestJS, PostgreSQL, Redis, Prisma, MongoDB, React, Next.js, Express" />
<br/>
<img src="assets/stack-tools.svg" alt="AWS, Terraform, Docker, GitHub Actions, Firebase, Jest, Linux, Bash, Git" />

</div>

| | |
|---|---|
| **Backend** | TypeScript, Node.js, NestJS, Fastify, Express, REST, OpenAPI, WebSocket |
| **Data and queues** | PostgreSQL, TypeORM, Prisma, Redis, BullMQ, Firestore, MongoDB |
| **Mobile and frontend** | React Native, Expo, React, Next.js |
| **AI** | LLM features with tool use, guardrails and cost budgets, evaluation sets, agent workflows |
| **Cloud and delivery** | AWS (EC2, RDS, S3, IAM), Terraform, Docker, GitHub Actions |
| **Integrations** | Stripe, SendGrid, Twilio, OIDC, HMAC-signed APIs |
| **Testing** | Jest, end-to-end tests on a real database |

## Activity

<img src="assets/stats.svg" width="100%" alt="GitHub activity: contributions, streaks and monthly activity, refreshed daily" />

<img src="assets/footer.svg" width="100%" alt="" />
