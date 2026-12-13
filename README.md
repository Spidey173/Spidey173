<!-- HEADER -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,35:1e1b4b,70:311042,100:090d16&height=200&section=header&text=Pruthvi%20R&fontSize=44&fontColor=ff4d4d&fontAlignY=42&animation=fadeIn" width="100%" alt="Pruthvi R" />

  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=19&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=720&height=42&lines=%E2%9A%A1+Async+FastAPI%2C+PostgreSQL+Atomic+Locks+%26+Idempotency;%F0%9F%A7%A0+pgvector+Hybrid+RAG+%26+Citation+Verification;%F0%9F%9B%A1%EF%B8%8F+DevSecOps+AST+Linting+%26+Durable+Webhooks;%F0%9F%8F%A6+5.86M+Row+Warehouses+%26+Shadow-Schema+Bulk+COPY;%E2%8F%B3+SCD+Type+2+Temporal+Modeling+%26+PDF+Auditing" alt="Typing SVG" />
  </a>

  <p align="center">
    <a href="https://pruthvi-17.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-pruthvi--17.vercel.app-ff4d4d?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
    <a href="https://pruthvi-17.vercel.app/Pruthvi_Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF%20Download-22c55e?style=for-the-badge&logo=googledocs&logoColor=white" alt="Resume" /></a>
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

### 📝 [Ryuu — Citation-Verified Hybrid RAG Workspace](https://github.com/Spidey173/Ryuu)
*Citation-verified AI Markdown workspace built with FastAPI, SQLAlchemy 2.0, PostgreSQL 16 (`pgvector` HNSW + `tsvector` GIN), Redis 7, FastEmbed, React 18, TypeScript, and CodeMirror 6.*
* **Problem**: Dense-only vector search misses exact technical identifiers, hallucinates on out-of-scope questions, and corrupts search indexes during rapid concurrent note edits.
* **Engineering**: Hybrid `pgvector` HNSW + native `tsvector` GIN search fused with Reciprocal Rank Fusion (`k=60`) and similarity gating, inline `[Chunk: id]` entailment checking (`ClaimVerifier`), atomic SQL Optimistic Concurrency Control (`HTTP 409` 3-way merge modal), lease-fenced `SKIP LOCKED` outbox worker, detached-session SSE streaming, and Redis Lua trusted-proxy rate limiting.
* **Testing & Proof**: **0.9713 Recall@3 · 0.9828 MRR · 1.0000 Negative Rejection** on `rag_realistic_corpus.json` (`fastembed` + `--postgres`); **84%+ backend CI coverage** (Postgres + `pgvector`), strict `mypy`, **11 Vitest tests**, and Playwright E2E OCC tests.
* 🌐 **Links**: [Live Interactive Demo](https://ryuu17.vercel.app/) · [RAG Evals](https://ryuu17.vercel.app/evals) · [Analytics Dashboard](https://ryuu17.vercel.app/dashboard) · [GitHub Repo](https://github.com/Spidey173/Ryuu)

---

### ⚡ [Darkrai — DevSecOps Webhook Processor & AST Linter](https://github.com/Spidey173/Darkrai)
*Durable GitHub webhook processor, Python AST security linter, and real-time Next.js 15 observability console built with FastAPI, PostgreSQL 16, Redis 7, SQLAlchemy, and Alembic.*
* **Problem**: Synchronous webhook handlers drop events under traffic spikes, execute duplicate PR/Slack actions, and suffer high false-positive rates in regex-based scanners.
* **Engineering**: Raw-byte `X-Hub-Signature-256` verification, delivery-ID deduplication, PostgreSQL-persisted Redis queue with worker lease heartbeats, backpressure shedding, tenant-scoped DLQ replay, Redis Pub/Sub live event streaming, and a Python **AST security linter** mapped to PR diff lines (evaluated against Bandit).
* **Testing & Proof**: **111 collected backend Pytests** (SQLite + live PostgreSQL 16 / Redis 7 CI) + **30 frontend Vitest tests** across 7 suites, Ruff, TypeScript, and ESLint in CI.
* 🌐 **Links**: [Live Interactive Sandbox](https://darkrai-demo.vercel.app/) · [Observability Console](https://darkrai-demo.vercel.app/dashboard?demo=1) · [GitHub Repo](https://github.com/Spidey173/Darkrai)

---

## 🛠️ More Projects

| Project | Focus | Key Highlights | Verified Testing | Links |
| :--- | :--- | :--- | :--- | :--- |
| **🏦 LedgerFlow** | Banking ETL & PostgreSQL 16 Warehouse | Topological 10-table validation (`Decimal` math, cross-chunk PK dedup, DLQ quarantine), shadow-schema bulk `COPY` (`ALTER SCHEMA RENAME` atomic `0.25s` swap), `pipeline_runs` lineage, and RBAC FastAPI analytics API. | **686k rows/s** `COPY` (5.86M rows in `17.20s`), **100% fault recall**, **219 Pytests** | [Live](https://ledgerflow-etl.vercel.app/) · [Code](https://github.com/Spidey173/LedgerFlow) |
| **⏳ Chronos** | Temporal Warehouse & SCD Type 2 Engine | Set-based PostgreSQL 16 SCD Type 2 merge (`MIN(effective_date)`), `TIMESTAMPTZ` + `EXCLUDE USING gist` overlap protection, `pg_advisory_xact_lock` batch claiming, streaming `COPY`, `psycopg_pool`, and Alembic migrations. | **235k rows/s** streaming `COPY` (2.89× faster), **73 tests · 91.66% cov** | [Live](https://chronos17.vercel.app/) · [Code](https://github.com/Spidey173/Chronos) |
| **🔍 Prism** | PDF Proofing & Semantic Audit | 4 deterministic rules (`same_metric_conflict`, `sum_mismatch`, `percent_mismatch`, `date_order`), `FastEmbed` + `pgvector` + NumPy cosine ranking, verdict cache, JWT multi-tenancy, async `AuditJob` worker, and optional OCR. | **1.000 Precision / 0.867 F1** live eval, **175 Pytests + 9 Web tests** | [Live](https://prism17.vercel.app/) · [Code](https://github.com/Spidey173/Prism) |

---

## 🧰 Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,fastapi,postgres,redis,docker,nextjs,react,ts,tailwind,git,githubactions&theme=dark" alt="Tech Stack Icons" />
  </a>
</p>

* **Backend & APIs**: Python (3.10–3.12), FastAPI (Sync & Async), SQLAlchemy 2.0, Alembic, Pydantic v2, `psycopg 3` / `psycopg_pool`, Redis 7 (Lua locks, rate limiting, Pub/Sub, Streams), JWT / Argon2id
* **Data Engineering**: PostgreSQL 16/17 (Shadow-Schema Bulk `COPY` ~686k rows/s, Set-Based SCD Type 2, `btree_gist` Exclusion Constraints, `pg_advisory_xact_lock`, `FOR UPDATE SKIP LOCKED` Outbox), `Decimal` Financial Math, Pandas
* **Retrieval & Document AI**: `pgvector` (HNSW), Native `tsvector` GIN FTS + RRF, FastEmbed ONNX (`bge-small-en-v1.5`), PyMuPDF, `pysbd`, Tesseract OCR, Python AST Analysis, Claim & Citation Verification
* **Frontend & Quality**: Next.js 15, React 18/19, TypeScript, CodeMirror 6, TanStack Query, Chart.js, Docker Compose, Pytest (**700+ automated tests across repositories**), Testcontainers, Vitest, Playwright, Ruff, Black, Mypy, GitHub Actions CI/CD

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
