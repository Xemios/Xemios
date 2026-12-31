# Hi, I'm Calvin Smith Aalbaek 👋

**Workflow Automation, E-Invoicing & API/ERP Integration Builder** · Based in **Aarhus, Denmark (CET)**

I build deterministic, tested back-office software in **Python, FastAPI, Docker, and n8n** that eliminates manual typing between messy emails, OIOUBL/Peppol XML e-invoices, webshops, and ERP systems.

- 🌐 **Portfolio:** [smithaalbaek.dk](https://smithaalbaek.dk) (DA) · [smithaalbaek.dk/en/](https://smithaalbaek.dk/en/) (EN)
- 📄 **1-Page Profile PDF:** [English PDF](https://smithaalbaek.dk/Calvin-Smith-Aalbaek-Profile-and-Projects-EN.pdf) · [Danish PDF](https://smithaalbaek.dk/Calvin-Smith-Aalbaek-Profil-og-Projekter.pdf)
- 📬 **Contact:** `aalbaekc@gmail.com` · Open to **full-time remote (EU/CET)**, **hybrid in Aarhus (1–2 days/wk)**, paid part-time, or scoped automation pilots.

---

## Featured Live Platform — [`smithaalbaek-platform`](https://github.com/Xemios/smithaalbaek-platform)

[![CI — Tests & Security Checks](https://github.com/Xemios/smithaalbaek-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/Xemios/smithaalbaek-platform/actions/workflows/ci.yml)

| Live Service | What It Does | Key Engineering Details |
| --- | --- | --- |
| **[faktura.smithaalbaek.dk](https://faktura.smithaalbaek.dk)** | Audits Danish **OIOUBL 2.02 / Peppol BIS 3.0** XML invoices line by line against supplier discount agreements → e-conomic draft JSON + dispute email | Exact `Decimal` math, XXE-safe `defusedxml`, 512 KB upload cap, OpenAPI `/api/docs`, full `pytest` suite |
| **[ordre.smithaalbaek.dk](https://ordre.smithaalbaek.dk)** | Converts messy Danish B2B order emails into structured SKU/qty/delivery-date ERP drafts (`e-conomic` / `Business Central` / `Uniconta`) | Deterministic pack-multiplier & date extraction, explicit human-in-the-loop QA flags (zero silent failures) |
| **[2-Track n8n Router](https://github.com/Xemios/smithaalbaek-platform/blob/main/workflows/b2b-order-and-invoice-router.json)** | Live-executed n8n workflow calling both APIs and branching clean drafts vs. QA/dispute review holds | Zero credentials needed to import & test against live synthetic endpoints |

![Executed 2-track n8n workflow](https://raw.githubusercontent.com/Xemios/smithaalbaek-platform/main/workflows/n8n-workflow-screenshot.png)

---

## Infrastructure & Core Stack

- **Backend & Data:** Python 3.12, FastAPI, SQL (normalized read-only SQLite schemas & parameterized queries), Pydantic v2, REST/JSON/XML, `defusedxml`, `Decimal`, `pytest`, Playwright E2E
- **Automation & ERP/E-Commerce:** n8n, webhooks, OIOUBL 2.02, Peppol BIS 3.0, e-conomic, Business Central, Uniconta, Minuba, Ordrestyring, Shopify, WooCommerce, Magento 2
- **Ops & Security:** Hardened Ubuntu 24.04 VPS, Docker Compose (`read_only`, non-root, `no-new-privileges`), Caddy HTTP/3 + HSTS + strict CSP, UFW + Fail2ban + Tailscale, encrypted off-site Restic backups, GitHub Actions CI, WCAG 2.1 AA
