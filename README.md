# Derek Misler
## Full-stack engineer and front-end specialist building AI governance and agent tooling at Docker.
I work in TypeScript, React, and Go, and the work reaches past the UI: from single sign-on in Go across four repos owned by other teams to the agentic code review that runs on 100+ repositories. 15+ years shipping production systems, setting technical direction across teams. The design background never left: a BFA in graphic design still shapes how I approach typography, layout, and visual hierarchy.

---

### How To Talk To Me
- [derekmisler.com](https://derekmisler.com)
- [hello@derekmisler.com](mailto:hello@derekmisler.com)
- [linkedin.com/in/derekmisler](https://linkedin.com/in/derekmisler)

---

### Highlights
- Senior engineer at Docker working across team lines: led Gordon 2.0, Docker’s AI assistant for millions of Desktop users; sole front-end lead on AI Governance; creator of the agentic AI code review platform used by 100+ repositories; and author of the front-end monorepo’s twelve-month technical plan.
- Sole owner of Docker’s cloud-native Agent Catalog infrastructure: AWS S3 through Terraform, CI/CD, CloudFront invalidation, and Docker Hub publishing.
- Led Patreon’s migration to Next.js and a modern front-end platform, reducing LCP by 55% while preserving rollout safety and accessibility.
- First front-end engineer and later Staff-level lead at Transfix, defining web + mobile architecture, shared libraries, and engineering standards.
- Blend strong design craft (typography, layout, interaction) with 15+ years of engineering to ship inclusive, polished product surfaces reliably.

### Experience
#### Senior Software Engineer, Docker
Feb 2024 to Present. [docker.com](https://www.docker.com)

- Embedded with Docker’s AI Governance team as the sole front-end lead on one of the company’s top priorities, supporting a major enterprise contract. Ramped on an unfamiliar codebase in days, took ownership of the blocking workstream, and moved the team from behind schedule to ahead of it while coaching its junior front-end engineer.
- Without any mandate, mapped ownership across the entire docker/frontends monorepo after its framework package lost its owner, surfacing single-engineer risk on security-critical auth and IAM surfaces, then wrote a five-phase, twelve-month technical plan targeting 15 to 25 engineer-hours a week of structural debt. Leadership responded by creating a Front-end Web Platform Chapter of senior engineers from several teams, which I help run.
- Took docker-agent-action (Docker’s agentic PR review platform) zero-to-one, then to 100+ repositories, shepherding 60+ migration PRs; hardened its security (org app token, an OIDC fix for every caller repo), open-sourced it under Apache 2.0, and built self-serve onboarding so any team can adopt it without manual setup.
- Led Gordon 2.0, Docker’s AI assistant for millions of Desktop users; its performance patterns became the team’s standard. On Docker Hub, built its shared drawer, cross-subdomain sessions, and token usage limits.
- Tech lead on Docker’s agent app (Electron, monorepo, CI/CD, design system integration, test infrastructure); its shadcn + Tailwind proof of concept influenced the design system team’s choice of Radix UI, which settled a company-wide component framework debate.
- Shipped single sign-on from Docker Hub into Docker’s agent platform: a Go session reader (HMAC, AES-GCM, JWT verification) with a fallback path that cannot regress sign-in, plus infrastructure changes in four repos owned by other teams.
- Rebuilt the AI Governance network policy editor so policies at the 250-rule limit no longer freeze the page, and closed several paths that let users launch sandboxes without their org’s mandatory policies.
- Re-architected design system theming on an Emotion cache (SSR caching, dark mode flash, CSS layer order) to give every route a safe migration path, and standardized userEvent testing across every major app with a custom ESLint rule.
- Took over ownership, unblocked, and shipped Bulk Deployment for Docker Desktop, enabling enterprise IT teams to configure and distribute Docker at scale across platforms.
- Delivered secure telemetry pipelines (event schema design, CI validation, dashboards) to improve observability and product decision-making.
- Lead the front end of Desktop Insights, a cross-team admin dashboard.
- Reviewed about 468 PRs in FY2025 and mentored engineers on Desktop Insights and Docker Hub in Desktop.

<details>
<summary><b>Senior Front-End Platform Engineer, Patreon</b> (Jan 2022 to Dec 2023)</summary>

- Designed an incremental migration pattern to move features safely without blocking product delivery, enabling staged rollout and parallel work.
- Led the front-end workstream and partnered with backend platform + infrastructure teams, delivering an immediate 55% reduction in LCP (primary KR metric).
- Senior engineer on the Front-End Platform team driving a large-scale migration from a Flask/React multi-page app and in-house SSR to Next.js.
- Built rollout and reliability guardrails: percentage-based feature flags, alerting/triage workflows, and dashboards to monitor regressions.
- Drove quality and maintainability upgrades: TypeScript adoption, linting standards, and front-end documentation practices.
- Modernized testing from minimal coverage/Enzyme to React Testing Library + Cypress, including running smoke/e2e in dev and on PRs (not only at deploy time).
- Mentored junior engineers and interns; created and led “Front-End 101” onboarding for new engineers and served as a high-volume interviewer.
- Improved state and form architecture by migrating from Redux to Jotai and building accessible form/validation primitives integrated with the component library (React Hook Form).

</details>

<details>
<summary><b>Senior Engineer, then Tech Lead, Cadre</b> (Mar 2020 to Jan 2022)</summary>

- Unified decoupled SPA and third-party marketing site into cohesive Django/React app; migrated the front end to a monorepo.
- Built custom server-rendering with Webpack, React, and Node.js for marketing site.
- Led internal design system built on Base Web component library (open-source contributor).
- Mentored full-stack engineers using Agile and Shape Up methodologies.

</details>

<details>
<summary><b>Staff Full-Stack/Mobile Engineer, Transfix</b> (Jan 2016 to Mar 2020)</summary>

- First front-end engineer; established web and mobile architecture, rebuilding Android/iOS apps in React Native.
- Evolved web stack from Rails to Aurelia to React/Redux; developed REST APIs, plus an internal library for web, mobile, and shared NPM modules.
- Implemented CI/CD with CircleCI, defined linting/testing standards, and led creation of internal component library.
- Rebuilt public site from WordPress to Jade templates, later migrating to 11ty.js.
- Built a cross-functional team of engineers and designers; later worked heavily in the apps’ Java backend.

</details>

<details>
<summary><b>Web Manager, Developer, Photographer, Asheville Convention & Visitors Bureau</b> (Dec 2010 to Dec 2015)</summary>

- Primary developer for web presence; built first mobile site and responsive blog theme in .NET environment.
- Redesigned marketing site twice, evolving from ColdFusion to Node/MongoDB with custom JS templating.
- Designed and built two award-winning interactive web experiences using Node and AngularJS.

</details>

### Education
BFA, Graphic Design, Appalachian State University. Studied graphic design with a focus on web, typography, and layout. Built early front-end skills through web design courses and interactive media projects, including Flash/ActionScript game development.

### Core Skills
<dl>
  <dt>Architecture & Platform</dt>
  <dd>Front-End Architecture, Design Systems, Monorepo Architecture, Cloud-Native, REST API Design, Scalable UI Patterns, Platform DX, Performance Optimization, Distributed Systems</dd>
  <dt>Product & UX</dt>
  <dd>UI/UX Design, Responsive Design, Typography & Layout, Accessibility (WCAG), Interaction Design, Design Tokens, Visual Hierarchy</dd>
  <dt>AI & Agent Systems</dt>
  <dd>Agentic AI Development, LLM Integration, Agent Orchestration, Prompt Engineering, Agent Security & Guardrails, AI-Powered Developer Tools, Claude Code</dd>
  <dt>Quality & Delivery</dt>
  <dd>Developer Experience, Prototyping, Testing Strategy, Design Reviews, CI/CD Workflows, Observability-Driven Iteration, Production Readiness</dd>
</dl>

### Tools
<dl>
  <dt>Core Stack</dt>
  <dd>TypeScript, JavaScript, React, Next.js, Electron, Node.js, Web Components</dd>
  <dt>Platform & Infra</dt>
  <dd>Docker, Nx, Monorepos, CI/CD, GitHub Actions, Cloudflare Workers, Terraform, AWS, CloudFront, S3, Telemetry Pipelines</dd>
  <dt>AI & Agents</dt>
  <dd>OpenAI API, Claude API, Claude Code, Tool Calling, Agentic Workflows, LLM Orchestration, Prompt Engineering, Agent Security</dd>
  <dt>Dev Tooling & Quality</dt>
  <dd>Vite, Webpack, Jest, Vitest, React Testing Library, Playwright, Cypress, Storybook, Chromatic, Biome, ESLint, Prettier</dd>
  <dt>Observability & Ops</dt>
  <dd>Sigma, DataDog, Sentry, Structured Logging, Metrics & Dashboards</dd>
  <dt>Languages & Ecosystem</dt>
  <dd>Go, Python, Java, Ruby, Rails, Django, Remix, Astro, React Native, Redux Toolkit, Jotai</dd>
  <dt>Design</dt>
  <dd>Figma, Tailwind CSS, Adobe Creative Cloud, Base Web, Shadcn/UI</dd>
</dl>
