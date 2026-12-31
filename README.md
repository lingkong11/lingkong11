<div align="center">
  <img src="https://avatars.githubusercontent.com/u/125730904?v=4" width="160" height="160" alt="Lion" style="border-radius: 50%;" />

  <h1>Hi, I'm Lion 👋</h1>

  <p>
    <em>Java backend engineer — building distributed systems and enterprise software,<br>
    now shipping AI-powered products.</em>
  </p>

  <p>
    <a href="https://dm.lingkong.eu.org"><img src="https://img.shields.io/badge/Website-dm.lingkong.eu.org-35E0FF?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
    <a href="mailto:lingkong1104@gmail.com"><img src="https://img.shields.io/badge/Email-lingkong1104@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
    <a href="https://github.com/lingkong11"><img src="https://img.shields.io/badge/GitHub-lingkong11-181717?style=flat-square&logo=github" alt="GitHub"></a>
  </p>

  <img src="https://img.shields.io/badge/Open%20to-Remote%20full--time%20%26%20international%20collaborations-8B5CFF?style=flat-square" alt="Open to opportunities">
</div>

---

## 👨‍💻 About Me

I'm a software engineer specialized in **Java, Spring Boot, microservices, distributed systems and enterprise application development**.

Currently expanding into **AI-powered applications, Agent systems and full-stack SaaS product development**.

<details>
<summary>中文简介</summary>

专注 **Java、Spring Boot、微服务、分布式系统与企业级应用开发**；目前正在向 **AI 应用、Agent 系统与全栈 SaaS 产品** 拓展。
</details>

---

## 🎯 Core Competencies

| | Competency | What I bring |
| --- | :--- | :--- |
| 🏗️ | **Backend Architecture & Engineering** | Enterprise-grade Java services designed for clarity, reliability and scale |
| 🌐 | **Distributed Systems & Microservices** | Service boundaries, messaging, caching, consistency and resilience |
| 🗄️ | **Database Design & Performance Optimization** | Schema modeling, indexing and query tuning for production workloads |
| 🤖 | **Enterprise AI Integration** | Bringing LLM / Agent capabilities into existing enterprise systems |
| 🚀 | **End-to-end Product Delivery** | From requirement analysis to design, build, ship and iterate |

---

## 🛠️ Tech Stack

<table>
  <tr>
    <td valign="top" width="50%">
      <h3>Backend</h3>
      <p>
        <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
        <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
        <img src="https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Cloud" />
        <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS" />
      </p>
      <h3>Database &amp; Cache</h3>
      <p>
        <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
        <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
        <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
        <img src="https://img.shields.io/badge/RocketMQ-D25A2D?style=flat-square" alt="RocketMQ" />
      </p>
      <h3>DevOps</h3>
      <p>
        <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
        <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
        <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
      </p>
    </td>
    <td valign="top" width="50%">
      <h3>Frontend</h3>
      <p>
        <img src="https://img.shields.io/badge/Vue3-4FC08D?style=flat-square&logo=vue.js&logoColor=white" alt="Vue3" />
        <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
        <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      </p>
      <h3>AI &amp; Agents</h3>
      <p>
        <img src="https://img.shields.io/badge/Spring_AI_Alibaba-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring AI Alibaba" />
        <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />
        <img src="https://img.shields.io/badge/RAG-8B5CFF?style=flat-square" alt="RAG" />
        <img src="https://img.shields.io/badge/MCP-FF4ECD?style=flat-square" alt="MCP" />
      </p>
    </td>
  </tr>
</table>

---

## 🚀 Featured Projects

### 🏗️ [order-platform](https://github.com/lingkong11/order-platform) — Enterprise Backend Architecture

> Java 21 · Spring Boot 3.3 · Spring Cloud Alibaba · Gateway · OpenFeign · MyBatis-Plus · MySQL 8 · Redis 7 · RocketMQ 5

Five-module order-domain microservice system (gateway / order / inventory / payment / common), built around **reliability and scale under concurrency** — and documented as a runnable textbook (every mechanism: scenario → problem → alternatives → implementation → measured verification → limits):

- **Idempotent order creation** — `Idempotency-Key` deduplicated by a unique index; 32 threads / same key → exactly 1 order
- **No overselling** — Redis Lua pre-deduction + conditional SQL, Redis-down degradation, hot-SKU bucketing (4 buckets × 10 stock, 50 threads → exactly 10), reconciliation job + diff table
- **Payments & refunds** — HMAC-SHA256 callback signature + amount check, partial/full refunds with `refunded_amount` conditional update (20 threads × 100 cents → exactly 10 succeed), `REFUNDED` + restock rules
- **Messaging** — Transactional Outbox + consumer idempotency, exponential backoff, `DEAD` marking, fault-injection tests
- **Pricing** — pure `PriceCalculator` (tiers, coupons, largest-remainder allocation), price snapshot, coupon CAS redemption (20 threads / same coupon → 1 order)
- **Traffic & observability** — Sentinel in-process rate limit (429), Micrometer/Prometheus metrics, `X-Trace-Id` MDC + Feign propagation, in-process benchmark (single-thread ~310–357 ops/s on H2)
- **Data scale** — cursor (seek) pagination, order archive job (`t_order_archive`, same-tx insert-select + delete), shard router (`O<shard>-<snowflake>`), design doc `docs/sharding.md`
- **238 tests** (incl. H2 real-transaction concurrency/fault-injection tests and 18 ArchUnit rules) · **SDD** (`openspec/specs` + archived changes) · 14 case studies (`docs/cases/C1–C14`) · `docs/DESIGN.md`, `docs/COLA-SPEC.md`

### 🤖 [ai-personal-assistant](https://github.com/lingkong11/ai-personal-assistant) — AI Personal Assistant

> Java 21 · Spring Boot 3.4 · Spring AI Alibaba (DashScope / Qwen) · PostgreSQL · Vue 3 · MinIO · Apache Tika

An AI assistant with an **Agent layer** on top of a RAG knowledge base:

- **Tool calling** — knowledge-base search, notes, time, calculator; multi-turn conversations persisted
- **Provider fallback** — brains tried in `@Order` and degrade automatically; with no API key a `MockAgentBrain` answers while still calling the same tools, so the app always boots
- **RAG** — document ingestion (Tika), embeddings, retrieval-augmented answers with source traces
- **Observable tool calling** — every answer returns `steps` (tool, args, result, latency) and `sources` (matched chunks); multi-turn memory (last 10 turns) persisted per user
- **67 tests** (incl. ArchUnit rules and an H2 full-context smoke test, all green **without any API key**) · **SDD** (`openspec/`) · case studies `docs/cases/C1–C3` · `docs/DESIGN.md`, `docs/ARCH-SPEC.md`

### 💼 [resume-builder](https://github.com/lingkong11/resume-builder) — Full-stack Multi-tenant SaaS

> Java 17 · Spring Boot 3.2 · Spring Security + JWT · MySQL 8 · Vue 3 · Vite · Tailwind · Docker

A resume tool turned into a **multi-tenant SaaS**:

- **Tenancy** — `Organization` / `OrganizationMember`, `X-Organization-Id` header resolved by `TenantFilter` into a ThreadLocal `TenantContext` (cleared in `finally`); no header = personal workspace
- **RBAC** — OWNER / ADMIN / MEMBER / VIEWER with an explicit permission matrix; quota-403 and "not found" semantics to avoid leaking cross-tenant resources
- **Plans & quotas** — FREE / PRO / ENTERPRISE limits enforced in the service layer (HTTP 402), downgrade blocked when usage exceeds the target plan; **concurrent-safe** via organization row lock (24 threads on FREE plan → exactly 5 resumes; 10 concurrent member adds → exactly 2)
- **Product** — 9 templates, AI resume optimization / scoring, interview questions, share links, PDF import
- **151 tests** — MockMvc end-to-end tenant flow, H2 concurrency tests, ArchUnit rules · **SDD** (`openspec/`) · case studies `docs/cases/C1–C4` · `docs/DESIGN.md`, `docs/ARCH-SPEC.md`

<details>
<summary>More projects</summary>

| Project | Description | Tech |
| --- | --- | --- |
| [**ai-prompt-generator**](https://github.com/lingkong11/ai-prompt-generator) | AI prompt generator — DeepSeek LLM + local template engines | Java · Spring Boot · Vue3 |
| [**edgeever**](https://github.com/lingkong11/edgeever) | AI-native note-taking app — an Evernote / Obsidian alternative | TypeScript |
| [**tesol-acadmy**](https://github.com/lingkong11/tesol-acadmy) | Online English learning platform — MVP with full delivery docs | Vue3 · NestJS · Prisma · PostgreSQL |
| [**personal-site**](https://github.com/lingkong11/personal-site) | Personal site — bilingual, dark/light theme, zero-build static site | HTML · CSS · JavaScript |

</details>

---

## 🎯 Career Objective

> **Open to remote full-time opportunities and long-term international collaborations.**

---

## 📫 Connect With Me

<p>
  <a href="https://dm.lingkong.eu.org">🌐 dm.lingkong.eu.org</a> ·
  <a href="mailto:lingkong1104@gmail.com">📧 lingkong1104@gmail.com</a> ·
  <a href="https://github.com/lingkong11">🐙 github.com/lingkong11</a>
</p>

---

<div align="center">
  <img src="https://komarev.com/ghpvc/?username=lingkong11&color=35E0FF&style=flat-square&label=Profile+Views" alt="Profile Views" />
</div>

<!--

██╗     ███████╗██╗  ██╗██╗   ██╗███╗   ██╗
██║     ██╔════╝╚██╗██╔╝██║   ██║████╗  ██║
██║     █████╗   ╚███╔╝ ██║   ██║██╔██╗ ██║
██║     ██╔══╝   ██╔██╗ ██║   ██║██║╚██╗██║
███████╗███████╗██╔╝ ██╗╚██████╔╝██║ ╚████║
╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═══╝

Thanks for visiting! Feel free to explore my repos.

-->