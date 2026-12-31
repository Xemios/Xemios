# Hi, I'm Calvin Smith Aalbaek 👋

**AI/RAG, Workflow Automation, ERP Integration & Cloud/DevOps Builder** · Based in **Aarhus, Denmark (CET)**

I design, build, test, and operate deterministic back-office software in **Python/FastAPI, strict TypeScript/React, PostgreSQL (`pgvector`), Docker, Azure Terraform, and Power Automate / Make / n8n** — turning messy emails, OIOUBL/Peppol XML e-invoices, operational knowledge, and webhooks into reliable ERP workflows.

- 🌐 **Portfolio:** [smithaalbaek.dk](https://smithaalbaek.dk) (DA) · [smithaalbaek.dk/en/](https://smithaalbaek.dk/en/) (EN)
- 📄 **1-Page Profile PDF:** [English PDF](https://smithaalbaek.dk/Calvin-Smith-Aalbaek-Profile-and-Projects-EN.pdf) · [Danish PDF](https://smithaalbaek.dk/Calvin-Smith-Aalbaek-Profil-og-Projekter.pdf)
- 📬 **Contact:** `aalbaekc@gmail.com` · Open to **full-time remote (EU/CET)**, **hybrid in Aarhus (1–2 days/wk)**, paid part-time, or scoped automation pilots.

---

## Featured Live Platform — [`smithaalbaek-platform`](https://github.com/Xemios/smithaalbaek-platform)

[![CI — Tests, SAST, IaC & Browser E2E](https://github.com/Xemios/smithaalbaek-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Xemios/smithaalbaek-platform/actions/workflows/ci.yml)

| Live Service / Blueprint | What It Does | Key Engineering Details |
| --- | --- | --- |
| **[hub.smithaalbaek.dk](https://hub.smithaalbaek.dk)** | Unified **Operations, Hybrid RAG & Idempotent Webhook Hub** (bilingual DA/EN) | Strict **TypeScript + React 19**, **FastAPI**, **PostgreSQL 16 + `pgvector` + Alembic**, Hybrid `tsvector`/HNSW RRF RAG + 22-case eval harness (`100%` P@3, `0.974` MRR), HMAC-SHA256 webhooks + DB `UNIQUE` idempotency + DLQ replay, Prometheus/OpenTelemetry |
| **[faktura.smithaalbaek.dk](https://faktura.smithaalbaek.dk)** | Audits Danish **OIOUBL 2.02 / Peppol BIS 3.0** XML invoices line by line against supplier discount agreements → e-conomic draft JSON + dispute email | Exact `Decimal` math, XXE-safe `defusedxml`, read-only SQLite SQL agreement catalog, 512 KB upload cap, OpenAPI `/api/docs` |
| **[ordre.smithaalbaek.dk](https://ordre.smithaalbaek.dk)** | Converts messy Danish B2B order emails into structured SKU/qty/delivery-date ERP drafts (`e-conomic` / `Business Central` / `Uniconta`) | Deterministic pack-multiplier & week-date extraction, explicit human-in-the-loop QA flags (zero silent failures) |
| **[Workflows & Cloud IaC](https://github.com/Xemios/smithaalbaek-platform)** | Executed **n8n**, **Microsoft Power Automate**, and **Make.com** blueprints + **Azure Terraform**, **Kubernetes/Helm**, & **Prometheus/Grafana** | Modular `azurerm` Container Apps + private VNet Postgres 16, K8s 1.30 `kubeconform` manifests, 6-job DevSecOps CI (`122` unit/UI tests + `4/4` Playwright E2E + `ruff`/`bandit` SAST) |

![Executed 2-track n8n workflow](https://raw.githubusercontent.com/Xemios/smithaalbaek-platform/main/workflows/n8n-workflow-screenshot.png)

---

## Core Technical Stack

- **Application, Data & AI:** Python 3.12, FastAPI, TypeScript (strict), React 19, Vite, Tailwind CSS, PostgreSQL 16 (`pgvector` HNSW + `tsvector` GIN), SQLAlchemy 2.0, Alembic, SQLite (read-only SQL), Hybrid RAG (RRF & automated evals), Pydantic v2, `defusedxml`, `Decimal`
- **Cloud IaC, SRE & Security:** Terraform (Microsoft Azure), Kubernetes & Helm (`NetworkPolicy`, HPA, PDB, non-root `readOnlyRootFilesystem`), Docker Compose, hardened Ubuntu 24.04, Caddy HTTP/3 + HSTS + strict CSP, Prometheus, OpenTelemetry, Grafana, encrypted Restic off-site backups
- **Quality & Enterprise Automation:** `pytest`, `Vitest` + React Testing Library, Playwright Chromium E2E, `ruff` & `bandit` SAST, GitHub Actions CI/CD, WCAG 2.1 AA, Microsoft Power Automate, Make.com, n8n, OIOUBL 2.02 / Peppol BIS 3.0, e-conomic, Business Central, Uniconta, Shopify
