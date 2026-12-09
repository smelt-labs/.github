<div align="center">
  <!-- Ganti URL src dengan path logo setelah di-upload ke folder assets/ di repo .github -->
  <img src="./smelt-labs-logo.jpeg" alt="smelt-labs logo" width="140" />
  <h1>smelt-labs</h1>
  <p><strong>Refining open-source architectures into production-grade engineering systems.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Focus-System_Architecture-F97316?style=flat-square" alt="Focus" />
    <img src="https://img.shields.io/badge/Approach-First--Principles_Rewrite-334155?style=flat-square" alt="Approach" />
    <img src="https://img.shields.io/badge/Status-Active_Foundry-10B981?style=flat-square" alt="Status" />
  </p>
</div>

---

### 🔥 Engineering Philosophy

**smelt-labs** is an independent software engineering foundry dedicated to deconstructing established open-source tools and rebuilding them from the ground up. Rather than creating superficial UI clones, every project in this organization focuses on:

* **Architectural Re-engineering:** Rebuilding core workflows using modern backend stacks, strict typing, and clean domain boundaries.
* **Production Hardening:** Implementing concurrency control (database locking, idempotency), rate limiting, and asynchronous worker queues.
* **Observability & Benchmarking:** Documenting system design decisions, ERD schemas, and load-testing metrics for every service.

---

### 🧪 Active Alloys (Project Directory)

Each repository is codenamed after a metallurgical element or alloy reflecting its architectural role:

| Codename | Core Function | Original Inspiration | Primary Stack |
| :--- | :--- | :--- | :--- |
| **[`titanium`](https://github.com/smelt-labs/titanium)** | Headless Commerce & Strict Inventory Locking Engine | MedusaJS / Bagisto | Laravel, PostgreSQL, Redis |
| **[`cobalt`](https://github.com/smelt-labs/cobalt)** | Multi-Tenant AI Document RAG & Async Ingestion Pipeline | PrivateGPT / Khoj | Python, LlamaIndex, Redis |
| **[`mercury`](https://github.com/smelt-labs/mercury)** | Distributed Appointment & Timezone Scheduling Engine | Cal.com | Laravel, Filament, Redis |
| **[`tungsten`](https://github.com/smelt-labs/tungsten)** | Dynamic Schema Form Builder & Real-Time Analytics | Formbricks | Rust (Axum), PostgreSQL (JSONB), React |
| **[`beacon`](https://github.com/smelt-labs/beacon)** | Low-Footprint Uptime Monitoring & Incident Alerting | Uptime Kuma | Rust (Axum), SQLite (SQLx), React |
| **[`prism`](https://github.com/smelt-labs/prism)** | Privacy-First, Cookie-Free Web Analytics Engine | Umami | Rust (Axum), PostgreSQL, React |

---

### 📐 Standard Repository Blueprint

Every project forged inside **smelt-labs** adheres to a uniform engineering standard:

1. **System Architecture & ERD:** Visualized data models and request lifecycle diagrams inside `/docs`.
2. **Containerized Environment:** Multi-stage `Dockerfile` and `docker-compose.yml` for single-command local spin-up.
3. **Automated Verification:** CI pipelines running unit/integration tests and static analysis on every pull request.
4. **Load & Benchmark Reports:** Reproducible `k6` stress-test scripts measuring p95 latency and throughput.

---

<div align="center">
  <sub>Maintained by <strong>Muhammad Ridho Isdi</strong> — Built for deep technical exploration and system design mastery.</sub>
</div>
