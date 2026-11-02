---
Core prio 1.1: "[[AGENTS-MASTER]]"
Core prio 2: "[[AgentOS/RUNBOOK|RUNBOOK]]"
Core prio 1.2: "[[AGENT_OS_MAP]]"
Core Prio 8: "[[doc_MOC-AI-Handoff-Architecture-2026]]"
Core prio 3: "[[process_pipeline_registry]]"
Core prio 4: "[[AgentOS/01_core/doc_MOC-Obsidian-SysA-2026|doc_MOC-Obsidian-SysA-2026]]"
Core prio 5: "[[doc_kunden-nutzer-profil]]"
Core prio 6: "[[doc_AI-Property-Standard-Proposal-2026]]"
Core prio 7: "[[doc_Core-File-Priority-Mapping-2026]]"
Core Prio 1.3: "[[AGENTS-LANDING]]"
---
# 🧠 OSAIX AgentOS

**Local-First. Privacy-Native. Revenue-Focused.**

> A production-grade, multi-agent operating system built for solo-preneurs and AI strategists who need data sovereignty, systematic automation, and measurable business outcomes — without sacrificing control.

---

## The Problem with AI Agents Today

Most teams plugging AI into their workflows hit the same wall within 90 days:

| Pain Point | Industry Reality |
|---|---|
| 🔓 **Data Leaks** | Sensitive customer data, leads, and IP flow to external cloud servers with zero visibility |
| 🌀 **Cognitive Overload** | Unstructured tools and endless context switching kill output quality and decision speed |
| 💸 **Exploding API Costs** | Long-running sessions bloat token usage — paying for the same context over and over |
| 💣 **Fragile Pipelines** | Multiple scripts writing to shared files cause race conditions, data corruption, and CRM chaos |

**AgentOS solves all four. Architecturally. Not with a prompt.**

---

## The Solution: An AI Operating System Built Around Your Data

AgentOS is a **local-first, layer-based multi-agent infrastructure** that keeps sensitive data on your hardware, automates repeatable decision workflows, and integrates production-grade governance principles into every operation.

It is not a wrapper around ChatGPT. It is the control system *behind* the AI.

---

## Architecture: 10-Layer Cognitive Stack

```text
/AgentOS/
├── 00_inbox/           ← Unfiltered input: notes, scrapes, triggers
├── 01_core/            ← System brain: policies, routing logic, hooks
├── 02_data/            ← Operational truth: SQLite DBs, KDBs, staging
├── 03_agents/          ← Specialized agent personas & orchestration roles
├── 04_logs/            ← Telemetry, session journals, hardening tickets
├── 05_sops/            ← Machine-executable Standard Operating Procedures
├── 06_outputs/         ← Deliverables: reports, client assets, audit trails
├── 07_harness/         ← Validation: health checks, fixtures, afk-watchdog
├── 08_archive/         ← Cold storage: versioned, auditable history
└── 09_system-services/ ← System integrations, symlinks to repositories & local services
```

Every layer has a single, enforced purpose. No file lands in the wrong place. Ever.

### 🏗️ Data Flow & Cognitive Architecture

```mermaid
graph TD
    Inbound[Inbound Triggers: notes, scrapes, discord] --> Inbox["00_inbox/"]
    Inbox -- "Wakeup / Cron" --> Core["01_core/ (Orchestration & RMM)"]
    Core -- "Read / Query" --> Data["02_data/ (agentOS.db, KDBs)"]
    Core -- "Model Cost Check" --> RMM["Model Routing (Local Edge vs Cloud)"]
    RMM -- "Assign Task" --> Agents["03_agents/ (SysAs persona & code)"]
    Agents -- "Single-Writer Queue" --> DBWriter["01_core/scripts/db_writer.py"]
    DBWriter -- "Commit Data" --> Data
    Agents -- "Logs & Telemetry" --> Logs["04_logs/"]
    Agents -- "Execute SOP" --> SOPs["05_sops/"]
    Agents -- "Output Assets" --> Outputs["06_outputs/"]
    Outputs -- "Mirror / Sync" --> OneDrive["OneDrive Cloud Mirror (Rsync)"]
```

---

## Core Capabilities

### 🔐 Data Sovereignty (Local-First by Design)
- All sensitive computation runs locally via **Apple Silicon GPU** (Ollama + LiteRT/Gemma 4)
- A hardened `.gitignore` ensures raw data, personal context, and credentials never leave your machine
- Three isolated Data Worlds (Private / Business / AgentOS) enforce strict separation of concerns
- DSGVO/GDPR-compliant by architecture, not by checkbox

### ⚡ Hardware-Aware Model Routing (RMM)
- The **Resource Management Module** pre-estimates token cost before every operation
- Tasks < 3,000 tokens → local edge model (zero cost)
- Complex reasoning tasks → routed to cloud fallback (Gemini / Claude)
- Real-time quota monitoring prevents surprise API bills

### 🤖 Specialized Agent Ecosystem
- **Orchestrator (OSAIX):** Master dispatcher — reads intent, assigns agents, enforces policy
- **Librarian:** Async indexing with semantic relevance scoring. Zero manual file management.
- **Autonomous Folder & Download Cleaner (`*dl-triage`):** Two-tier automated inbox triage engine. Combines Apple Vision OCR, SHA256-deduplication, spotlight-friendly human naming, and nightly cron sweeps (02:00 AM) to autonomously organize and route messy download inboxes into verified PARA taxonomy with zero cognitive load.
- **DB-Writer:** Single-writer SQLite gateway — eliminates race conditions across all databases
- **Hub-Guardian:** Self-healing watchdog that monitors and restores critical system services
- **Link-Cortex-Scanner:** Stealth-scans all directories for URL assets, builds searchable knowledge graph
- **Sales-Expert Agent:** Audits external-facing content to ensure it is technically sound and commercially sharp

### 📊 Real-Time Observability
- Standalone Vite/React dashboard: Live model status, Discord feed, semantic graph (Graphify), and pending approval queues.
- Session journals auto-generated at every closure with token metrics, model usage, and open loop detection.
- Hardening tickets (`HT-*`) auto-created for any unresolved system anomalies.

### 🔄 Recent System Updates (June 24, 2026)
- **Database Consolidation & Unified Memory:** Consolidated operational data out of legacy SQLite databases (`osairix.sqlite3`) and migrated them to the central `agentOS.db` database.
- **Single-Writer Enforcement:** Re-engineered core system workflows (including `sysa_hub_guardian.py` and `skill_workspace-audit_v1.0.py`) to log and execute exclusively via the Single-Writer database queue (`02_data/queue/incoming/` + `db-writer.sh`), eliminating concurrency conflicts.
- **Full Ingestion of 7 Core Repositories:** Completed the staged cloning, security gating (`sysa_security_gate.py`), formatting, and indexing of all 7 target repositories under the installations focus bundle:
  1. `mksglu/context-mode` (Active)
  2. `obra/superpowers` (Active)
  3. `garrytan/gstack` (Active)
  4. `affaan-m/ECC` (Active)
  5. `ComposioHQ/awesome-claude-skills` (Active)
  6. `coreyhaines31/marketingskills` (Active)
  7. `coreyhaines31/cybersecurity-skills` (Active)

### 🔄 Decoupled Three-Repository System (Architecture Blueprint)

To maintain absolute data separation, service isolation, and code clarity, AgentOS is engineered as a decoupled, multi-repository ecosystem. The code and configuration are divided into three specialized private repositories (physically isolated, functionally mapped, and securely managed):

1. 📂 **Core System & Database Backend (`OSAIRIX-AGENTOS-system-Privat`)**
   - **Role:** Serves as the central operating system and cognitive coordinator.
   - **Assets:** Implements the 10-layer cognitive stack (Inbox, Core, Data, Agents, Logs, SOPs, Outputs, Harness, Archive, System Services).
   - **Key Tech:** Single-Writer transaction engine (SQLite queue), Resource Management Module (RMM) for local-first model routing (Apple M3 GPU + LiteRT/Ollama), and the local command center.
   - **Security:** Standardized AI-native pre-commit hooks to block secrets/credential leaks and enforce formatting.

2. 📊 **Cockpit Visualizer & Dashboard GUI (`OSAIRIX-AGENTOS-system-Gui-Privat`)**
   - **Role:** Houses the system's graphical management panel and visual analytics.
   - **Assets:** A custom Vite & React single-page application.
   - **Key Tech:** Connects locally to the backend server via a secure Server-Sent Events (SSE) log stream, presenting real-time agent telemetry, model cost metrics, pending human-in-the-loop approvals, and interactive semantic graphs.

3. 💬 **Independent Messaging & Communication Hub (`OSAIX-Kommunikation-Privat`)**
   - **Role:** Handles external messaging tunnels, chat transport routing, and gateway bridges.
   - **Assets:** Host bridges, Discord bot containers, webhooks, and inbox parsers.
   - **Key Tech:** Decouples gateway connections from the core backend. If chat platforms change APIs, rate-limit, or fail, the core system remains 100% operational, isolating external network vulnerabilities.

*Synchronization & Backup Pipeline:* All changes across these repositories are pulled, validated, and pushed concurrently using our unified one-click sync process, which automatically tags commits with distinct AI/Human identity signatures for full auditability while creating a 1:1 backup mirror on secure cloud storage.

---

## Compliance & Standards

AgentOS is designed to enterprise standards from day one:

| Standard | Implementation |
|---|---|
| **NIST AI RMF (Govern/Measure)** | Risk-Gate with AUTO/AUDIT/HUMAN approval tiers |
| **OWASP LLM Top 10** | Scan-before-import, prompt sanitisation, no blind RAG ingestion |
| **ITIL Change Management** | Staged updates, Definition of Ready/Done, session audit logs |
| **ISO/IEC 42001 (AI Governance)** | Transparent decision records, audit trails, identity enforcement |

---

## Who This Is Built For

**AI Strategists & Solo-Preneurs** who run complex, multi-tool workflows and need a system that scales without adding headcount.

**Engineering Leads** evaluating local AI infrastructure for compliance-sensitive environments.

**Hiring Managers** looking for candidates with hands-on, production-grade AI systems architecture experience.

---

## Results & ROI

- **Sales prototypes** generated in < 60 seconds via Screenshot-to-UI pipeline
- **Zero data-leak incidents** — 100% local processing for sensitive operations
- **API cost reduction** through hardware-aware routing (up to 80% of tasks handled locally at zero cost)
- **Autonomous overnight operations** with afk-heartbeat monitoring and automatic error-ticketing

---

## 📬 Work With BlubMa

I build AI infrastructure that generates measurable business outcomes. My core motto is **"Ich bin Multi"** (or **"Ich bin 2-3"**) — acting as a capacity multiplier by designing cognitive assistance systems that deliver immediate ROI.

If you are:
- Evaluating local-first agentic infrastructure (data sovereignty, DSGVO compliance).
- Building automated sales-enablement and B2B hunting pipelines (+225% performance increase).
- Implementing structured ITIL-compliant AI governance.
- Looking for a strategic AI architect with a human-centric approach (Wirtschaftspsychologie) — let's connect.

**→ [Reach out via LinkedIn](https://linkedin.com/in/benjaminmast)** or explore the project documentation in this repository.

**→ Business context:** [umsatz-ki-architekten.com](https://umsatz-ki-architekten.com)
**→ Public GitHub:** [github.com/BlubMa/OSAIRIX-AGENTOS-system-Public](https://github.com/BlubMa/OSAIRIX-AGENTOS-system-Public)

---

<sub>Built by BlubMa · Maintained by OSAIX · Powered by Antigravity AI · Local-First · Privacy-Native</sub>
