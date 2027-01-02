# Hi, I'm Calvin Smith Aalbaek 👋

**AI/RAG, Workflow Automation, ERP Integration & Cloud/DevOps Engineer** · **Aarhus, Denmark (CET)** · **Trilingual Native: Danish, English & French**

I build, test, and operate production back-office software in **Python/FastAPI, strict TypeScript/React, PostgreSQL (`pgvector`), Azure Terraform, and Power Automate / Make / n8n**. I pair high-velocity AI-native development with strict deterministic verification gates — exact `Decimal` financial math, XXE-safe `defusedxml`, race-tested PostgreSQL `UNIQUE` webhook idempotency, automated RAG evaluation benchmarks, and 4-surface Playwright Chromium E2E in CI.

- 🌐 **Portfolio & Live Demos:** [smithaalbaek.dk](https://smithaalbaek.dk) (DA) · [smithaalbaek.dk/en/](https://smithaalbaek.dk/en/) (EN) · [ADR-001 Architecture Trade-Offs](https://github.com/Xemios/smithaalbaek-platform/blob/main/docs/ADR-001-architecture-tradeoffs.md)
- 📄 **1-Page Profile PDFs:** [Engineering, AI/RAG & Cloud (EN)](https://smithaalbaek.dk/Calvin-Smith-Aalbaek-Engineering-EN.pdf) · [Automation & ERP (DA)](https://smithaalbaek.dk/Calvin-Smith-Aalbaek-Automation-ERP-DA.pdf) · [General EN](https://smithaalbaek.dk/Calvin-Smith-Aalbaek-Profile-and-Projects-EN.pdf) · [General DA](https://smithaalbaek.dk/Calvin-Smith-Aalbaek-Profil-og-Projekter.pdf)
- 📬 **Contact & Hiring Options (Paid Only):** `aalbaekc@gmail.com` · [LinkedIn](https://www.linkedin.com/in/smithaalbaek/) · [smithaalbaek.dk](https://smithaalbaek.dk/en/)
  - **1) Full-Time:** Aarhus Hybrid (1–3d/wk) or EU Remote
  - **2) Paid Part-Time:** `15–25h/wk`
  - **3) Paid 1–2 Week Backlog Trial Sprint:** `15–20h` via Factofly / Worksome / CVR on a concrete backlog task
- 🧭 **Background (2021–Present):** Independent Software & Automation Engineer (Aarhus, Denmark). Multi-year self-taught background in Linux, Python/API scripting, SQL, infrastructure, and workflow automation, culminating in the production `smithaalbaek-platform` suite. Native trilingual in Danish, English, and French (raised in Scotland, France, and Denmark).

---

## Featured Live Platform — [`smithaalbaek-platform`](https://github.com/Xemios/smithaalbaek-platform)

[![CI — Tests, SAST, IaC & Browser E2E](https://github.com/Xemios/smithaalbaek-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Xemios/smithaalbaek-platform/actions/workflows/ci.yml)

```mermaid
flowchart LR
    U["Browser / Webhook Sender"] -->|"HTTPS HTTP/3 + HSTS + Strict CSP"| C["Caddy Reverse Proxy"]
    C -->|"smithaalbaek.dk"| W["Static Portfolio & 1-Page PDFs (DA / EN)"]
    C -->|"hub.smithaalbaek.dk /*"| UI["ops-hub-ui (React 19 + Strict TS)"]
    C -->|"hub.smithaalbaek.dk /api/*"| API["ops-hub-api (FastAPI, OTel, Prometheus)"]
    C -->|"faktura.smithaalbaek.dk"| F["faktura-auditor (FastAPI, Decimal, SQLite RO)"]
    C -->|"ordre.smithaalbaek.dk"| O["ordre-parser (FastAPI, QA Engine, SQLite RO)"]
    API -->|"SQLAlchemy 2.0 + psycopg3 + Alembic"| PG[("PostgreSQL 16 + pgvector + tsvector GIN")]
    F & O -->|"Draft-First vs. Approval Hold"| WF["Power Automate / Make / n8n"]
    WF -->|"HMAC-SHA256 + X-Idempotency-Key"| API
    H["Hardened Ubuntu 24.04 VPS"] -.->|"Nightly Encrypted Restic + pg_dump"| B["Off-Site Encrypted Backup"]
```

| Live Service / Blueprint | What It Does | Key Engineering Details |
| --- | --- | --- |
| **[hub.smithaalbaek.dk](https://hub.smithaalbaek.dk/?lang=en)** · [OpenAPI](https://hub.smithaalbaek.dk/api/docs) | Unified **Operations, Hybrid RAG & Idempotent Webhook Hub** (bilingual DA/EN) | Strict **TypeScript + React 19**, **FastAPI**, **PostgreSQL 16 + `pgvector` HNSW + Alembic**, multilingual INT8 ONNX embeddings (`fastembed`) + `tsvector` RRF (`k=60`) + 28-case CI eval harness (`28/28`, `98.6%` P@3, `1.000` MRR), HMAC-SHA256 webhooks + DB `UNIQUE` idempotency + DLQ replay, Prometheus/OpenTelemetry |
| **[faktura.smithaalbaek.dk](https://faktura.smithaalbaek.dk/?lang=en)** · [FR](https://faktura.smithaalbaek.dk/?lang=fr) · [OpenAPI](https://faktura.smithaalbaek.dk/api/docs) | Trilingual (`DA / EN / FR`) audit of **OIOUBL 2.02 / Peppol BIS 3.0** XML & French **Factur-X (CII & PDF/A-3)** `<Invoice>` / `<CreditNote>` → e-conomic draft JSON schema + DA/EN/FR dispute email | Exact `Decimal` math (declared VAT/TVA incl. 25% DK & 20% FR, zero floating-point/LLM drift), XXE-safe `defusedxml`, `PRAGMA query_only = ON` SQLite catalog, 512 KB upload cap |
| **[ordre.smithaalbaek.dk](https://ordre.smithaalbaek.dk/?lang=en)** · [OpenAPI](https://ordre.smithaalbaek.dk/api/docs) | Bilingual (`DA / EN`) parser converting messy DA/EN/FR B2B order emails (incl. EAN-13 & export pack multipliers) into draft connectors/schemas (`e-conomic` / `Business Central` / `Uniconta`) | Deterministic SKU/EAN, pack-multiplier & week-date extraction, explicit human-in-the-loop QA flags (zero silent failures) |
| **[Workflows, ADR & Cloud IaC](https://github.com/Xemios/smithaalbaek-platform)** | Executed **n8n**, **Microsoft Power Automate**, and **Make.com** blueprints + validated **Azure Terraform**, **Kubernetes/Helm**, & **Prometheus/Grafana** IaC | Production hardened Docker/Caddy/Ubuntu stack (`cap_drop: [ALL]`), schema-validated `azurerm` Container Apps + private VNet Postgres 16 & K8s 1.30 `kubeconform` manifests, 6-job DevSecOps CI (`154` automated tests: `150` unit/DB/UI + `4/4` Playwright E2E, `ruff`/`bandit` SAST) |

![Executed 2-track n8n workflow](https://raw.githubusercontent.com/Xemios/smithaalbaek-platform/main/workflows/n8n-workflow-screenshot.png)

---

## Selected Open-Source Contributions

- **[`dreamshiftdev/dreamshift#9380`](https://github.com/dreamshiftdev/dreamshift/pull/9380) (Merged)** — Fixed expired `resets_at` live-usage windows overwriting active rate-limit blocks (`kit/lib/limits.mjs`, `watch.mjs` + regression test).
- **[`dreamshiftdev/dreamshift#9387`](https://github.com/dreamshiftdev/dreamshift/pull/9387) (Merged)** — Stopped Slack DM sub-thread replies from spawning duplicate `D1:<thread_ts>` Inbox conversations on sync (`kit/lib/inboxsync.mjs` + regression test).
- **[`dreamshiftdev/dreamshift#9388`](https://github.com/dreamshiftdev/dreamshift/pull/9388) (Merged)** — Ignored signed-out and duplicate (`ready: false`) account slots when folding multi-account provider `limitedUntil` rate-limit status (`server/routes/accounts.ts` + regression test).
- **[`dreamshiftdev/dreamshift#9398`](https://github.com/dreamshiftdev/dreamshift/pull/9398) (Open)** — Allowed chats on a removed secondary provider account to switch to the remaining provider of the same agent instead of `400`ing (`server/routes/tasks.ts` + regression test).
- **[`dreamshiftdev/dreamshift#9399`](https://github.com/dreamshiftdev/dreamshift/pull/9399) (Open)** — Registered a fresh OAuth client when a connector URL or auth server token endpoint changed instead of reusing stale credentials (`kit/lib/gateway.mjs` + regression test).
- **[`akretion/factur-x#118`](https://github.com/akretion/factur-x/pull/118) (Open)** — Wired `check_schematron` & `saxon_server_url` in `parse_ubl_cii_xml()` across UN/CEFACT CII & UBL 2.1 e-invoices.
- **[`delmalih/n8n-nodes-pennylane#2`](https://github.com/delmalih/n8n-nodes-pennylane/pull/2) (Open)** — Fixed issue `#1` + 11 sibling `fixedCollection` UI/runtime bugs across 10 French Pennylane accounting resources for n8n.

---

## Core Technical Stack

- **Application, Data & AI:** Python 3.12, FastAPI, TypeScript (strict), React 19, Vite, Tailwind CSS, PostgreSQL 16 (`pgvector` HNSW + `tsvector` GIN), multilingual INT8 ONNX embeddings (`fastembed`), SQLAlchemy 2.0, Alembic, SQLite (read-only SQL), Hybrid RAG (RRF `k=60` & deterministic CI evals), Pydantic v2, `defusedxml`, `Decimal`
- **Cloud IaC, SRE & Security:** Production Docker Compose + hardened Ubuntu 24.04 + Caddy HTTP/3 + HSTS + strict CSP (`cap_drop: [ALL]`), validated Terraform (Microsoft Azure) & Kubernetes/Helm IaC (`NetworkPolicy`, HPA, PDB, non-root `readOnlyRootFilesystem`), Prometheus, OpenTelemetry, Grafana, encrypted Restic + `pg_dump` backups
- **Quality, E-Invoicing & Automation:** `pytest`, `Vitest` + React Testing Library, Playwright Chromium E2E, `ruff` & `bandit` SAST, GitHub Actions CI/CD, WCAG 2.1 AA, Microsoft Power Automate, Make.com, n8n, OIOUBL 2.02 / Peppol BIS 3.0 / Factur-X (CII & PDF/A-3), draft connectors/schemas for e-conomic, Business Central, Uniconta, Shopify
