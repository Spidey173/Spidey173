<!-- HEADER -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,35:1e1b4b,70:311042,100:090d16&height=200&section=header&text=Pruthvi%20R&fontSize=44&fontColor=ff4d4d&fontAlignY=42&animation=fadeIn" width="100%" alt="Pruthvi R" />

  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=19&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=700&height=42&lines=%E2%9A%A1+Backend+Engineering+%7C+Distributed+Locking+%26+Outbox;%E2%8F%B3+Temporal+Hybrid+RAG+%26+Citation-Verified+AI;%F0%9F%8F%A6+5.86M+Record+Warehouse+%26+Shadow-Schema+COPY;%F0%9F%9B%A1%EF%B8%8F+DevSecOps+AST+Linter+%26+Multi-Tenant+RLS;%F0%9F%94%8D+PDF+Proofing+%26+arXiv+Research+Pipelines" alt="Typing SVG" />
  </a>

  <p align="center">
    <a href="https://pruthvi-17.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-pruthvi--17.vercel.app-ff4d4d?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
    <a href="https://pruthvi-17.vercel.app/Pruthvi_Resume.pdf"><img src="https://img.shields.io/badge/R%C3%A9sum%C3%A9-PDF%20Download-22c55e?style=for-the-badge&logo=googledocs&logoColor=white" alt="Resume" /></a>
    <a href="https://www.linkedin.com/in/pruthvir173/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="mailto:pruthvi.r0006@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  </p>

  <p align="center">
    MCA student at Jain University (CGPA 8.45/10) with three engineering internships.<br/>
    Focused on building <strong>resilient backend services, high-throughput data pipelines, and concurrency-safe web applications</strong> in Python and PostgreSQL.
  </p>

  <p align="center">
    <code>🎯 Target Roles</code>: <strong>Backend Engineer / Data Engineer</strong> (Junior / Associate / Full-Time)
  </p>
</div>

---

## 🚀 Featured Projects

### 🏦 [LedgerFlow — Banking Data Pipeline & PostgreSQL 16 Warehouse](https://github.com/Spidey173/LedgerFlow)
*End-to-end banking ETL pipeline, PostgreSQL 16 warehouse, and RBAC-protected FastAPI analytics service across 10 relational tables.*
* **Problem**: Full-refresh loads across millions of financial rows block concurrent readers, while float rounding and unvalidated rows corrupt ledger balances.
* **Engineering**: Topological 10-table validation with exact `decimal.Decimal` monetary math, audited Dead Letter Queue (`data/bad_records/`), shadow-schema bulk `COPY` (`warehouse_build` ➔ PK/index/FK validation ➔ atomic `0.25s` `ALTER SCHEMA RENAME` swap), `public.pipeline_runs` lineage, and `make demo` Docker stack.
* **Testing & Proof**: **686k rows/s** median `COPY` rate loading **5.86M rows** (`74.11s` median end-to-end / `17.20s` DB load — 6.2x faster than `DELETE`/`INSERT` baseline); **100% fault recall with 0 false positives** in deterministic fault injection; **221 collected Pytests** (unit + live PostgreSQL 16 CI).
* 🌐 **Links**: [Live Dashboard](https://ledgerflow17.vercel.app/) · [DLQ Audit Report](https://ledgerflow17.vercel.app/audit-report) · [Swagger Docs](https://ledgerflow17.vercel.app/docs) · [GitHub Repo](https://github.com/Spidey173/LedgerFlow)

---

### 🛒 [DailyDrop — Quick-Commerce Web Platform](https://github.com/Spidey173/Dailydrop)
*Full-stack quick-commerce platform built with Flask 3, PostgreSQL 16, Redis, RQ workers, and MailHog.*
* **Problem**: Flash-sale checkout bursts cause overselling race conditions, deadlocks, and dropped post-payment confirmations/refunds.
* **Engineering**: Sorted product-ID lock ordering with **Redis Lua fast-reject** and authoritative PostgreSQL atomic `UPDATE ... WHERE stock >= %s` guards, server-side `Decimal` cart reconciliation, Razorpay constant-time HMAC-SHA256 verification, and a **transactional outbox** (`outbox_events` + `FOR UPDATE SKIP LOCKED` relay ➔ RQ worker ➔ SMTP).
* **Testing & Proof**: **221 collected Pytests** (ephemeral PostgreSQL 16 + Redis 7 via Testcontainers, `>= 67%` CI coverage gate) + **9 JS unit tests** (`node --test`), Ruff, Black, Mypy, and `pip-audit` in CI.
* 🌐 **Links**: [GitHub Repo](https://github.com/Spidey173/Dailydrop)

---

### ⏱️ [Chronexa — Temporal Workplace-Memory Search & Assistant](https://github.com/Spidey173/Chronexa)
*Point-in-time workplace memory search engine and approval-gated action assistant built with FastAPI, SQLAlchemy, Alembic, FastEmbed, FAISS, and BM25.*
* **Problem**: Standard RAG pipelines leak future facts into historical queries, and unconstrained LLM tool calls risk unapproved side-effects.
* **Engineering**: Pre-retrieval temporal gate (`timestamp <= as_of` and deletion filtering), dual-stream **FastEmbed ONNX + FAISS** dense retrieval fused with **BM25** via Reciprocal Rank Fusion ($k=60$) and cross-encoder reranking, plus allowlisted dry-run action proposals with atomic `409`-safe operator approval and `audit_log` persistence.
* **Testing & Proof**: **86.8% Holdout Top-10 retrieval** (`n=100`, MRR `0.683`, **0.0% future leakage**); **12/12 action schema accuracy**; **129 Python tests** (`mypy`-checked across all `src/` modules).
* 🌐 **Links**: [Live Web UI](https://chronexa17.vercel.app/) · [API Health](https://chronexa-api.vercel.app/health) · [GitHub Repo](https://github.com/Spidey173/Chronexa)

---

## 🛠️ More Projects

| Project | Focus | Key Highlights | Verified Testing | Links |
| :--- | :--- | :--- | :--- | :--- |
| **📝 Peblo** | Citation-Verified AI Workspace | FastAPI + PostgreSQL 16 (`pgvector` HNSW + `tsvector` GIN) + Redis + React 18 / CodeMirror 6. Atomic SQL **OCC** (`409` conflict merge), lease-fenced `SKIP LOCKED` outbox, Redis Lua rate limiter, and inline `[Chunk: id]` claim verification. | **82 Python tests** + RAG golden-set evals | [Code](https://github.com/Spidey173/Peblo) |
| **💸 Raijin** | Async Financial CSV Pipeline | FastAPI + Celery + Redis + PostgreSQL 16. Reference-backed deduplication, currency-aware **MAD anomaly scoring**, tenant-aware JWT/bcrypt ownership checks, and schema-validated AI summaries with PII redaction. | **73 collected Pytests** (88.38% app coverage) | [Code](https://github.com/Spidey173/Raijin) |
| **🏥 CareDex** | Multi-Tenant Clinic EHR SaaS | Modular DDD FastAPI + PostgreSQL 16 + Next.js 15. Forced **Row-Level Security (RLS)** on 25 tables, `btree_gist` exclusion constraints preventing double-booking, Argon2id auth, and integer-cents billing. | **113 Python tests** + Playwright E2E | [Code](https://github.com/Spidey173/Apples) |
| **🔍 Prism** | PDF Proofing & Audit | FastAPI + PostgreSQL 17 (`pgvector`) + PyMuPDF + FastEmbed + Next.js 15. Detects metric conflicts, table sum errors, percentage mismatches, reversed dates, and semantic contradictions with page-level highlights. | **91 collected Pytests** + 10-PDF eval harness | [Code](https://github.com/Spidey173/Prism) |
| **📑 Veridocs** | Document Q&A & Comparison | FastAPI + PostgreSQL 16 (`pgvector`) + Redis + RQ + FastEmbed + Next.js 16. Inline `[N]` page citations, claim-level grounding checks, invoice anomaly extraction, and contract redline comparison. | **90 collected Pytests** | [Code](https://github.com/Spidey173/Veridocs) |
| **⚡ Darkrai** | DevSecOps & AST Linter | Durable GitHub webhook processor (HMAC-SHA256, PostgreSQL + Redis queue + lease heartbeats + DLQ), Python **AST security linter** (benchmarked vs. Bandit on 108 OSS files), and Slack/PR triage. | **65 Pytests** | [Live](https://darkrai17.vercel.app/) • [Code](https://github.com/Spidey173/Darkrai) |
| **📚 Akari** | arXiv Research CLI | Python CLI turning arXiv queries/IDs into section-cited briefings & grounded Q&A (`PyMuPDF` + ar5iv fallback, ChromaDB + `rank-bm25` hybrid retrieval, SQLite cache, Gemini/Groq/Ollama). | **58 Pytests** (`100%` Hit@3, `0.917` MRR offline eval) | [Code](https://github.com/Spidey173/Akari) |
| **🏬 Senbon** | Retail Data Lakehouse | Medallion pipeline with **dbt Core 1.8** (SCD Type 2 snapshots, Kimball star schema), **DuckDB 1.1**, **Apache Airflow 2.9**, Great Expectations DLQ, MinIO S3 Parquet, and PostgreSQL 16. | **35 Python tests** | [Code](https://github.com/Spidey173/Senbon) |
| **💻 Ember** | Coding Practice Platform | Next.js 15 + Neon Serverless Postgres + Drizzle ORM + Better Auth. In-browser Pyodide, Web Worker JS, and `sql.js` runners across **264+ algorithm** and **160+ SQL** problems. | Live Production | [Live](https://ember17.vercel.app/) • [Code](https://github.com/Spidey173/Yooyooo) |

---

## 🧰 Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,fastapi,flask,postgres,redis,docker,aws,nextjs,ts,react,tailwind,git,githubactions&theme=dark" alt="Tech Stack Icons" />
  </a>
</p>

* **Backend & APIs**: Python (3.10–3.12), FastAPI, Flask 3, SQLAlchemy 2.0, Alembic, Pydantic v2, Celery, Redis (Lua locks, RQ, rate limiting), Argon2id / JWT
* **Data Engineering**: PostgreSQL 16/17 (Shadow-Schema `COPY` ~686k rows/s, RLS, `btree_gist`, `SKIP LOCKED` Outbox), DuckDB 1.1, dbt Core 1.8, Apache Airflow 2.9, Great Expectations, MinIO / S3
* **Retrieval & Document AI**: `pgvector` (HNSW), FAISS, ChromaDB, FastEmbed ONNX (`bge-small-en-v1.5`), BM25 + RRF, PyMuPDF, RapidOCR, Claim & Citation Verification
* **Frontend & Tooling**: Next.js 15/16, React 18/19, TypeScript, TanStack Query, Drizzle ORM, Docker Compose, Pytest (**1,100+ tests across repositories**), Testcontainers, Ruff, Mypy, GitHub Actions CI/CD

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
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Spidey173&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&text_color=E2E8F0" alt="Top Languages" />
    </td>
    <td align="center" width="50%">
      <img src="https://streak-stats.demolab.com?user=Spidey173&theme=tokyonight&hide_border=true&background=0D1117&ring=38BDF8&fire=F43F5E&currStreakLabel=38BDF8" alt="GitHub Streak" />
    </td>
  </tr>
</table>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090d16,50:1e1b4b,100:090d16&height=80&section=footer" width="100%" />
</div>
