# x-twemea-fleet-ai-showcase
X.TWEMEA — Unified AI Fleet Management, GPS Hardware Provisioning, Fuel &amp; Theft Intelligence, and Workshop ERP Platform supporting 200+ tracker protocols.
# X.TWEMEA — Enterprise AI Fleet Telematics & Workshop ERP Platform

> **Live SaaS Portal:** [https://twemea.com](https://twemea.com)  
> **Architecture:** Multi-Tenant Fleet Intelligence, RAG AI Copilot, GPS Hardware Provisioning & Workshop ERP  
> **Quality Assurance:** 333+ Automated Pytest Integration & Unit Tests

---

## Executive Summary
**X.TWEMEA** is a multi-tenant, enterprise-grade Fleet Intelligence and Workshop ERP platform built to manage **100,000+ GPS tracking devices** in real time. It replaces six fragmented operational tools—GPS tracking, fuel spreadsheets, workshop job registers, regulatory compliance diaries, driver dispatch apps, and BI reporting—with one unified, AI-powered command center.

---

## System Architecture

```text
┌─────────────────────────┐      GPRS / TCP (200+ Protocols)      ┌──────────────────────────┐
│  Vehicle GPS Hardware   │ ────────────────────────────────────► │   Traccar GPS Engine     │
│ (Teltonika/Concox/Coban)│ ◄──── Remote Commands (Engine Cut) ── │  (Socket & SMS Gateway)  │
└─────────────────────────┘                                       └────────────┬─────────────┘
                                                                               │
                                                                               ▼
┌─────────────────────────┐      REST / SSE Streaming API         ┌──────────────────────────┐
│  Multi-Tenant Web UI &  │ ◄───────────────────────────────────► │  FastAPI + Async SQLA    │
│  Android Driver App     │                                       │  PostgreSQL (Multi-DB)   │
└─────────────────────────┘                                       └────────────┬─────────────┘
                                                                               │
                                                                               ▼
                                                                  ┌──────────────────────────┐
                                                                  │   RAG AI Fleet Copilot   │
                                                                  │ (Live Telemetry + Charts)│
                                                                  └──────────────────────────┘
```

---

## Core Engineering & Product Modules

### 1. Enterprise GPS Device Provisioning & Remote Command Center
* **Zero-Touch Onboarding Wizard:** Automatically generates exact Server IP, TCP/UDP Protocol Ports (`5023`, `5027`, `5001`, `5013`, `5004`), and carrier-specific SIM APN/GPRS SMS commands (**Teltonika, Concox/GT06, Coban, Sinotrack, Queclink**).
* **Live Handshake Verification:** Real-time telemetry check confirming initial GPRS packet arrival, GPS lock, and ignition state.
* **Remote Hardware Control:** Tenant-scoped dispatch of `engineStop` (immobilizer), `engineResume`, `positionSingle`, `rebootDevice`, and custom server-redirect commands via Traccar.

### 2. RAG AI Fleet Copilot & In-Chat Action Cards
* **Live Telemetry Grounding:** Queries real-time fleet health, idling fuel waste, overspeeding alerts, and maintenance status in natural language.
* **Interactive Visualizations:** Dynamically renders Chart.js bar, line, and doughnut charts inside streaming AI responses.
* **One-Click Job Dispatch:** Emits structured action cards inside chat bubbles so managers can assign and dispatch real workshop/delivery jobs without switching views.
* **Abuse & Tenant Protection:** Per-IP sliding-window rate limiting on public endpoints and strict `scope_key` session isolation.

### 3. Multi-Tenant Security, Persistent Sessions & Governance
* **Strict Tenant Scoping:** Organization-level device filtering (`assigned_device_ids`) with cross-tenant IMEI hijack prevention.
* **7-Day Persistent Sessions:** Hybrid memory + PostgreSQL session store (`portal_sessions`) that survives server restarts and supports explicit token revocation.
* **Immutable Audit Trail:** Role-scoped activity log (`portal_audit_logs`) tracking logins, logouts, device provisioning, remote commands, driver unassignments, and work-order updates.

### 4. 7-Tab Enterprise Reports & Daily Fleet Digest
* **12-Endpoint BI Reporting Engine:** Covers 12-month maintenance cost trends, job status distribution, labour vs. parts cost breakdown, technician KPIs, low-stock inventory alerts, and vehicle downtime.
* **Executive Daily Digest:** 1-click printable / PDF morning briefing summarizing fleet health %, moving/idle/offline breakdown, top 24h alert offenders, and urgent jobs.

---

## Tech Stack
* **Backend:** Python 3.14, FastAPI, Async SQLAlchemy, PostgreSQL, Uvicorn
* **GPS & Telemetry:** Traccar Engine (TCP/UDP GPRS ingestion & command gateway)
* **AI / LLM:** Groq LLM API with Server-Sent Events (SSE) streaming & SQL RAG context
* **Frontend:** Modular Vanilla JS, HTML5, CSS3, Chart.js, Leaflet Maps, Lucide Icons
* **Testing & DevOps:** Pytest (`333+` automated tests), Git, AWS EC2 (Linux / Systemd)

---

## Request a Live Demo
Interested in deploying **X.TWEMEA** for your fleet or reviewing a live sandbox walkthrough?
* **Live Platform:** [https://twemea.com](https://twemea.com)
* **Demo Access:** Contact the author for a scoped Fleet Manager sandbox account.
