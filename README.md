<!-- HEADER -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,35:1e1b4b,70:311042,100:090d16&height=200&section=header&text=Pruthvi%20R&fontSize=44&fontColor=ff4d4d&fontAlignY=42&animation=fadeIn" width="100%" alt="Pruthvi R" />

  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=19&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&height=42&lines=%E2%9A%A1+Async+FastAPI%2C+PostgreSQL+Atomic+Locks+%26+Idempotency;%F0%9F%93%8A+DuckDB+%26+ZSTD+Parquet+Multi-Tenant+Analytics;%F0%9F%9B%A1%EF%B8%8F+GitHub+PR+Security+Scanning%2C+Bandit+AST+%26+Ollama;%F0%9F%A7%A0+pgvector+Hybrid+RAG+%26+Citation+Verification;%F0%9F%8F%A6+Shadow-Schema+Bulk+COPY+%26+SCD+Type+2+Warehouses" alt="Typing SVG" />
  </a>

  <p align="center">
    <a href="https://pruthvir.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-pruthvir.vercel.app-ff4d4d?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
    <a href="https://pruthvir.vercel.app/Pruthvi_Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF%20Download-22c55e?style=for-the-badge&logo=googledocs&logoColor=white" alt="Resume" /></a>
    <a href="https://www.linkedin.com/in/pruthvir173/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="mailto:pruthvi.r0006@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  </p>

  <p align="center">
    MCA student at Jain University (CGPA 8.45/10) with three engineering internships.<br/>
    Focused on building <strong>resilient backend services, high-throughput PostgreSQL data pipelines, and grounded AI systems</strong> in Python and TypeScript.
  </p>

  <p align="center">
    <code>🎯 Target Roles</code>: <strong>Backend Engineer / Data Engineer / AI Systems Engineer</strong> (Junior / Associate / Full-Time)
  </p>
</div>

---

## 🚀 Featured Projects

### 🛒 [DailyDrop — Async Quick-Commerce Platform](https://github.com/Spidey173/Dailydrop)
*Asynchronous full-stack quick-commerce platform built with FastAPI, SQLAlchemy 2.0 (`AsyncSession` + `asyncpg`), Alembic, Pydantic v2, and PostgreSQL 16.*
* **Problem**: Flash-sale checkout bursts cause overselling race conditions, database deadlocks, and duplicate orders on client retries.
* **Engineering**: Deadlock-free, sorted-product-ID PostgreSQL atomic stock updates (`UPDATE ... WHERE stock >= :qty RETURNING stock`), authoritative server-side `Decimal` pricing, PostgreSQL-backed `Idempotency-Key` isolation (`409 Conflict` cross-user guard), Argon2id + JWT / HttpOnly cookie auth with CSRF protection, forward-only order state machine (`FOR UPDATE` row locking + stock restoration on cancel), and Cash on Delivery checkout.
* **Testing & Proof**: **23 async integration tests** against real PostgreSQL 16 via Testcontainers (**90.46% coverage**, `>= 80%` CI gate) + **3 JS unit tests** (`node --test`), Alembic migration round-trips, Ruff, Black, and Mypy in CI.
* 🌐 **Links**: [Live Storefront](https://dailydrop-store.vercel.app/) · [Catalog & Login](https://dailydrop-store.vercel.app/login) · [GitHub Repo](https://github.com/Spidey173/Dailydrop)

---

### 📊 [Kyubi — Multi-Tenant CSV Analytics & Dashboard Platform](https://github.com/Spidey173/Kyubi)
*Multi-tenant, role-governed CSV analytics and workflow platform built with FastAPI, PostgreSQL 16, SQLAlchemy 2.x, Alembic (13 migrations), DuckDB, ZSTD Parquet, and React 18.*
* **Problem**: Ad-hoc spreadsheet analysis breaks multi-tenant isolation, mutates raw uploads destructively, and loses dashboard state under concurrent team edits.
* **Engineering**: 4-stage streaming CSV-to-ZSTD Parquet ingestion with automated type inference, DuckDB profiling and 18 data-quality rules, non-destructive cleaning runs, parameterized DuckDB filter ASTs, composite-FK workspace/project RBAC, CAS-locked (`409`) 12-widget Chart.js dashboards with immutable revisions, formula-safe CSV/XLSX/PDF exports, and capability sharing links.
* **Testing & Proof**: **175 backend Pytests** + **73 frontend Vitest tests** across 16 suites, Ruff (`S101`), ESLint (`--max-warnings 0`), and PostgreSQL 16 Alembic migration CI.
* 🌐 **Links**: [Live Demo](https://kyubi17.vercel.app/) · [GitHub Repo](https://github.com/Spidey173/Kyubi)

---

### 🛡️ [Nichirin AI — GitHub PR Security Scanner & Local AI Review](https://github.com/Spidey173/Nichirin)
*Automated GitHub Pull Request security scanner and local Ollama AI code review platform built with FastAPI, PostgreSQL 16, Alembic, Bandit AST, React 18, and TypeScript.*
* **Problem**: Manual PR security reviews miss subtle Python anti-patterns and leak proprietary code when teams depend solely on external cloud LLMs.
* **Engineering**: Direct PR URL scanning and `HMAC-SHA256` signed GitHub webhooks staging changed `.py` files in traversal-safe temp directories (`shell=False`) for isolated Bandit AST + custom `NR001–NR005` checks, bounded `P0–P4` risk scoring, local Ollama (`qwen2.5-coder:7b`) reviews with deterministic static fallback, interactive PR follow-up chat, and a 5-page React 18 + TypeScript workbench.
* **Testing & Proof**: **32 backend Pytests** + **14 frontend Vitest tests**, Ruff, `py_compile`, TypeScript typecheck, and PostgreSQL 16 migration CI.
* 🌐 **Links**: [Live Demo](https://nichirin17.vercel.app/) · [GitHub Repo](https://github.com/Spidey173/Nichirin)

---

### 📝 [Ryuu — Citation-Verified Hybrid RAG Workspace](https://github.com/Spidey173/Ryuu)
*Citation-verified AI Markdown workspace built with FastAPI, SQLAlchemy 2.0, PostgreSQL 16 (`pgvector` HNSW + `tsvector` GIN), Redis 7, FastEmbed, React 18, TypeScript, and CodeMirror 6.*
* **Problem**: Dense-only vector search misses exact technical identifiers, hallucinates on out-of-scope questions, and corrupts search indexes during rapid concurrent note edits.
* **Engineering**: Hybrid `pgvector` HNSW + native `tsvector` GIN search fused with Reciprocal Rank Fusion (`k=60`) and similarity gating, inline `[Chunk: id]` entailment checking (`ClaimVerifier`), atomic SQL Optimistic Concurrency Control (`HTTP 409` 3-way merge modal), lease-fenced `SKIP LOCKED` outbox worker, detached-session SSE streaming, and Redis Lua trusted-proxy rate limiting.
* **Testing & Proof**: **0.9713 Recall@3 · 0.9828 MRR · 1.0000 Negative Rejection** on `rag_realistic_corpus.json` (`fastembed` + `--postgres`); **84%+ backend CI coverage** (Postgres + `pgvector`), strict `mypy`, **11 Vitest tests**, and Playwright E2E OCC tests.
* 🌐 **Links**: [Live Interactive Demo](https://ryuu17.vercel.app/) · [RAG Evals](https://ryuu17.vercel.app/evals) · [Analytics Dashboard](https://ryuu17.vercel.app/dashboard) · [GitHub Repo](https://github.com/Spidey173/Ryuu)

---

## 🛠️ More Projects

| Project | Focus | Key Highlights | Verified Testing | Links |
| :--- | :--- | :--- | :--- | :--- |
| **⚡ Darkrai** | DevSecOps Webhook Processor & AST Linter | Raw-byte `X-Hub-Signature-256` verification, delivery-ID deduplication, PostgreSQL-persisted Redis queue with worker lease heartbeats, DLQ replay, and Python AST linter. | **111 Pytests + 30 Vitest tests** | [Live](https://darkrai-demo.vercel.app/) · [Code](https://github.com/Spidey173/Darkrai) |
| **🏦 LedgerFlow** | Banking ETL & PostgreSQL 16 Warehouse | Topological 10-table validation (`Decimal` math, cross-chunk PK dedup, DLQ quarantine), shadow-schema bulk `COPY` (`ALTER SCHEMA RENAME` atomic `0.25s` swap), and RBAC FastAPI API. | **686k rows/s** `COPY` (5.86M rows), **219 Pytests** | [Live](https://ledgerflow-etl.vercel.app/) · [Code](https://github.com/Spidey173/LedgerFlow) |
| **⏳ Chronos** | Temporal Warehouse & SCD Type 2 Engine | Set-based PostgreSQL 16 SCD Type 2 merge (`MIN(effective_date)`), `TIMESTAMPTZ` + `EXCLUDE USING gist` overlap protection, `pg_advisory_xact_lock`, and streaming `COPY`. | **235k rows/s** streaming `COPY`, **73 tests · 91.66% cov** | [Live](https://chronos17.vercel.app/) · [Code](https://github.com/Spidey173/Chronos) |

---

## 🧰 Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,fastapi,postgres,redis,docker,nextjs,react,ts,tailwind,git,githubactions&theme=dark" alt="Tech Stack Icons" />
  </a>
</p>

* **Backend & APIs**: Python (3.10–3.12), FastAPI (Sync & Async), SQLAlchemy 2.0, Alembic, Pydantic v2, `psycopg 3` / `psycopg_pool`, Redis 7 (Lua locks, rate limiting, Pub/Sub, Streams), JWT / Argon2id
* **Data Engineering**: DuckDB, ZSTD Parquet, PostgreSQL 16/17 (Shadow-Schema Bulk `COPY` ~686k rows/s, Set-Based SCD Type 2, `btree_gist` Exclusion Constraints, `pg_advisory_xact_lock`, `FOR UPDATE SKIP LOCKED` Outbox), `Decimal` Financial Math, Pandas
* **Security & AI Systems**: Bandit AST + custom Python AST rules, Local Ollama LLM integration + static fallback, `pgvector` (HNSW), Native `tsvector` GIN FTS + RRF, FastEmbed ONNX (`bge-small-en-v1.5`), Claim & Citation Verification
* **Frontend & Quality**: React 18/19, Next.js 15, TypeScript, CodeMirror 6, TanStack Query, Chart.js, Docker Compose, Pytest, Testcontainers, Vitest, Playwright, Ruff, Black, Mypy, GitHub Actions CI/CD

---

## 💼 Experience

* **Software Engineer Intern · ElinaAI** *(Aug 2026 – Sep 2026 · Remote)*
  * Built and styled appointment scheduling and patient tracking components using React.js and modern JavaScript.
  * Integrated front-end components with backend Python REST APIs to fetch and update clinic records.
  * Leveraged modern developer workflows (GitHub Copilot, Claude) to accelerate code drafting and test authoring under senior guidance.

* **Artificial Intelligence Intern · Coresium** *(Apr 2026 – May 2026 · Remote)*
  * Created automated workflows using n8n and REST endpoints to connect internal tools and eliminate repetitive manual entry.
  * Wrote automated Python validation scripts to inspect data formatting and catch schema errors before downstream ingestion.
  * Collaborated with team members to monitor and document production pipelines across daily operations.

* **Python Backend & Full-Stack Intern · PyGenicArc** *(Feb 2025 – May 2025 · Chitradurga)*
  * Co-led an intern team developing DailyDrop (e-commerce platform), modularizing core logic into catalog, order, and payment services.
  * Designed normalized PostgreSQL schemas with connection pooling and configured CI pipelines executing automated Pytests.

---

## 🎓 Education

* **Master of Computer Applications (MCA)** — Jain University, Bengaluru *(2025–2027)* | **CGPA: 8.45 / 10**
* **Bachelor of Computer Applications (BCA)** — Davangere University, Chitradurga *(2022–2025)* | **CGPA: 8.07 / 10**

---

## 📊 GitHub Activity

<table align="center" width="100%">
  <tr>
    <td align="center" width="50%">
      <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Spidey173&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&text_color=E2E8F0" alt="Top Languages" />
    </td>
    <td align="center" width="50%">
      <img src="https://streak-stats.demolab.com?user=Spidey173&theme=tokyonight&hide_border=true&background=0D1117&ring=38BDF8&fire=F43F5E&currStreakLabel=38BDF8" alt="GitHub Streak" />
    </td>
  </tr>
</table>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,50:1e1b4b,100:090d16&height=80&section=footer" width="100%" />
</div>
