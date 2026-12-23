# Nuttakul Suvanich (Palm)

**Full Stack Engineer | Backend Architecture, System Design & Application Security**

I build backend systems and find out how they fail before customers do. 9+ years with web applications, APIs and production systems, mostly TypeScript, NestJS and Next.js.

Lately I work on one question: **what happens to people's money when software gets no answer?**

[Work GitHub account](https://github.com/nuttakulBeanX)

## Selected work

### [Ticket Rush](https://github.com/nuttakulsv/ticket-rush)

A million simulated people want 50,000 tickets at once. Two small Node processes and one PostgreSQL sell every ticket exactly once, while a server is killed and the database crashes. Moving one lock took selling from 162 to 62,753 tickets a second. [What runs out first, and what happens then](https://github.com/nuttakulsv/ticket-rush/blob/main/docs/limits.md)

### [lost-answer](https://github.com/nuttakulsv/lost-answer)

A proxy that lets the payment provider take the money and then loses its answer, and tells you whether your app charged twice or never found out. I measured common HTTP clients with it. axios-retry, PHP curl, Guzzle and Java's `HttpURLConnection` can each turn one charge into two and report success. [The survey](https://github.com/nuttakulsv/lost-answer/blob/main/survey/README.md)

### [Tradeoff Lab](https://github.com/nuttakulsv/tradeoff-lab)

One order system built three ways, load-tested and broken on purpose, so that monolith or microservices can be argued with numbers. Lost payment answers left up to 336 customers charged without an order. A table and 75 lines brought that to zero, without a broker. [Design decisions](https://github.com/nuttakulsv/tradeoff-lab/tree/main/docs/decisions)

### [PromptPay Slip Parser](https://github.com/nuttakulsv/promptpay-slip-parser)

[![A slip image goes in, one status comes out](https://raw.githubusercontent.com/nuttakulsv/promptpay-slip-parser/main/docs/hero-en.svg)](https://github.com/nuttakulsv/promptpay-slip-parser)

A customer sends a picture of a Thai transfer slip. Did they really pay? One call reads the QR, blocks reused slips and confirms the money with a slip checking service. [Try it in the browser](https://nuttakulsv.github.io/promptpay-slip-parser/)

### [live-services](https://github.com/nuttakulsv/live-services)

Service levels, error budgets and incident records for the six public services I run. Checked on a schedule, with the raw data in the open. [Current numbers](https://github.com/nuttakulsv/live-services/tree/data)

### Writing

- [One charge became two, and nobody asked for a retry](https://github.com/nuttakulsv/lost-answer/blob/main/docs/articles/curl-charged-twice.md) ([Thai](https://github.com/nuttakulsv/lost-answer/blob/main/docs/articles/curl-charged-twice.th.md))
- In Thai: [No answer does not mean no charge](https://github.com/nuttakulsv/tradeoff-lab/blob/main/docs/articles/no-answer-is-not-no-charge.th.md)
- In Thai: [One millisecond took nine tenths of the throughput](https://github.com/nuttakulsv/tradeoff-lab/blob/main/docs/articles/one-millisecond.th.md)

### Live applications

| [CosmoDex](https://github.com/nuttakulsv/cosmodex) | [Infra Toybox](https://github.com/nuttakulsv/infra-toybox) |
| --- | --- |
| [![CosmoDex 3D astronomy explorer](https://raw.githubusercontent.com/nuttakulsv/cosmodex/main/docs/images/explore.jpg)](https://cosmodex.nuttakul-sv.workers.dev/explore/) | [![Infra Toybox architecture simulator](https://raw.githubusercontent.com/nuttakulsv/infra-toybox/main/docs/screenshot.png)](https://infra-toybox.nuttakul-sv.workers.dev/) |
| Astronomy API with over 218,000 catalog entries, 3D exploration, NASA surface maps and MCP support. Listed in [Public APIs](https://github.com/public-apis/public-apis#science--math). | System architecture simulator for capacity planning, tail latency, resource bottlenecks, scaling and failure scenarios. |
| [API documentation](https://cosmodex.nuttakul-sv.workers.dev/) · [3D explorer](https://cosmodex.nuttakul-sv.workers.dev/explore/) | [Live demo](https://infra-toybox.nuttakul-sv.workers.dev/) |

<details>
<summary><b>More projects</b>: backend, security, AI tooling, Thai developer tools</summary>

### Backend & architecture

- **[NestJS Starter Production](https://github.com/nuttakulsv/nestjs-starter-production)** — PostgreSQL, Drizzle, schema validation, authentication and structured API errors.
- **[NestJS File Processing](https://github.com/nuttakulsv/nestjs-file-processing)** — Streaming uploads, content validation, image processing, object storage and background jobs.
- **[Nest Arch Guard](https://github.com/nuttakulsv/nest-arch-guard)** — Automated checks for module dependencies, architecture boundaries and circular dependencies.
- **[Code Hotspots](https://github.com/nuttakulsv/code-hotspots)** · **[Decision Log](https://github.com/nuttakulsv/decision-log)** — Git history analysis for refactoring priorities and architecture decision records integrated with pull requests.

### Application development & AI integration

- **[Book Library Management](https://github.com/nuttakulsv/library-book-management)** — Full-stack Next.js and NestJS application with role-based access, catalog management, borrowing workflows, PostgreSQL/SQLite and Docker Compose.
- **[NestJS OpenClaw Service](https://github.com/nuttakulsv/let-go-open-claw)** — HTTP API for agent tasks, email summarization, skill execution, messaging channels and scheduled health checks.
- **[Retro Dialogue World](https://github.com/nuttakulsv/retro-dialogue-world)** — Interactive RPG prototype with streaming AI dialogue, OpenAI and Anthropic integrations, speech recognition and synthesis.

### Security & reliability

- **[VAScope](https://github.com/nuttakulsv/vascope)** — Vulnerability assessment with scanner cross-checks, CVSS, EPSS and CISA KEV prioritization, and Excel reporting.
- **[Uptime Monitor](https://github.com/nuttakulsv/uptime-monitor)** — Website monitoring for several clients, with 400 days of daily uptime and an SLO report that shows the error budget used.
- **[Incident Kit](https://github.com/nuttakulsv/incident-kit)** — Incident management, on-call rotation, alerts and status pages using GitHub Actions. [Demo](https://nuttakulsv.github.io/incident-kit/).
- **[Thai PII Scan](https://github.com/nuttakulsv/thai-pii-scan)** — Personal data detection in source code, fixtures, logs and commits.
- **[No Prod Data](https://github.com/nuttakulsv/no-prod-data)** · **[Leaky Bundle](https://github.com/nuttakulsv/leaky-bundle)** — Production data access controls for coding agents and client-side secret detection.
- **[Injection Range](https://github.com/nuttakulsv/injection-range)** · **[Phantom Deps](https://github.com/nuttakulsv/phantom-deps)** — Prompt injection evaluation for coding agents and package registry checks against nonexistent dependencies.

### Thai developer tools & open data

- **[Thai Address API](https://github.com/nuttakulsv/thai-address-api)** — Address parsing, autocomplete, postcode lookup and reverse geocoding. [Demo](https://nuttakulsv.github.io/thai-address-api/).
- **[Thai e-GP](https://github.com/nuttakulsv/thai-egp)** · **[Thai Local Spend](https://github.com/nuttakulsv/thai-local-spend)** — Public procurement data processing and expenditure visualization. [Demo](https://nuttakulsv.github.io/thai-local-spend/).
- **[Thai Speakable](https://github.com/nuttakulsv/thai-speakable)** · **[Thai Search Kit](https://github.com/nuttakulsv/thai-search-kit)** · **[Thai PDF Kit](https://github.com/nuttakulsv/thai-pdf-kit)** — Thai language support for speech, search and document rendering.
- **[ThaiProof](https://github.com/nuttakulsv/thaiproof)** — Thai language proofreading and text-quality checks for web applications, CLI workflows and CI. [Demo](https://nuttakulsv.github.io/thaiproof/).

### Additional projects

- **Engineering leadership** — [Engineering Ladder TH](https://github.com/nuttakulsv/engineering-ladder-th), a Thai engineering career framework with a [self-assessment tool](https://nuttakulsv.github.io/engineering-ladder-th/)
- **AI development tooling** — [Honest Tests](https://github.com/nuttakulsv/honest-tests), [Safe Migrations](https://github.com/nuttakulsv/safe-migrations), [Stay in Lane](https://github.com/nuttakulsv/stay-in-lane), [Was It Me](https://github.com/nuttakulsv/was-it-me), [Receipts](https://github.com/nuttakulsv/receipts), [Think Like](https://github.com/nuttakulsv/think-like)
- **Computer vision and document validation** — [OMR Sheet Detection](https://github.com/nuttakulsv/omr-sheet-detect), an OpenCV answer-sheet recognition prototype; [Thai ID Card Kit](https://github.com/nuttakulsv/thai-id-card-kit) and [Payment Card Kit](https://github.com/nuttakulsv/payment-card-kit), reference utilities with synthetic OCR test specimens.
- **Application prototypes** — [Traffic Command Hub](https://github.com/nuttakulsv/traffic-command-hub), a simulated traffic dashboard with a [live demo](https://traffic-command-hub.vercel.app/); [Admin Realm Builder](https://github.com/nuttakulsv/admin-realm-builder), a multi-site administration UI prototype.
- **Public data and API tools** — [Awesome Thai API](https://github.com/nuttakulsv/awesome-thai-api), [Data.go.th tools](https://github.com/nuttakulsv/data-go-th)
- **Public APIs** — [UnitPrice](https://github.com/nuttakulsv/unitprice), [DateClear](https://github.com/nuttakulsv/dateclear), [FairBill](https://github.com/nuttakulsv/fairbill), [ShelfDays](https://github.com/nuttakulsv/shelfdays)
- **Engineering practice** — [Staff Katas](https://github.com/nuttakulsv/staff-katas), [System Design Katas](https://github.com/nuttakulsv/system-design-katas), [Incident Katas](https://github.com/nuttakulsv/incident-katas)

</details>

## Technical skills

| Area | Technologies |
| --- | --- |
| Languages | TypeScript, JavaScript, Python, PHP, C#, Go, Java, Bash |
| Frontend | React, Next.js, Angular, Tailwind CSS |
| Backend | NestJS, Node.js, Hono, Laravel, ASP.NET / .NET, REST, OpenAPI, MCP |
| Data | PostgreSQL, SQLite, data modeling and import pipelines |
| Infrastructure | Docker, Kubernetes, GitHub Actions, Cloudflare Workers, CI/CD |
| Engineering practices | System design, modular architecture, event-driven systems, performance testing, vulnerability assessment, incident management |
| Interactive applications & computer vision | Godot, WebGL, Web Speech API, OpenCV |

## Professional experience

- **BEANS X CO., LTD.** — Full Stack Developer
  - Led project development and management across small, medium and large-scale projects.
- **Tokumi Electronics Thai Co., Ltd.** — Programmer (Jan 2017 – Apr 2023)
  - Developed and maintained production systems, ERP software and web applications, helping reduce external software development costs.
- **Thai Imagination Technology** — Programmer (Jan 2016 – Apr 2016)
  - Developed and maintained ASP.NET (C#) applications, REST APIs and JavaScript/jQuery frontends.

## Education

**Suranaree University of Technology** — Bachelor's Degree, Second Class Honours (2016)
