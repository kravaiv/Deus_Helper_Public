# DEUS HELPER: AGENTIC PERSONAL AI ASSISTANT & HYBRID ORCHESTRATION ARCHITECTURE
> **Portable Git-Versioned Agent Control Plane, Hybrid VPS/Desktop Execution (`2-in-1`), Context-Safe Automation Pipelines & Team Scaling Blueprint**

[![Specification](https://img.shields.io/badge/Specification-IEEE%201016%20Conventions-purple.svg)]()
[![Agent Runtime](https://img.shields.io/badge/Agent-Claude%20Code%20%2B%20MCP-purple.svg)]()
[![Knowledge Base](https://img.shields.io/badge/SSOT-Notion%20MCP%20(5%20Databases)-black.svg)]()
[![Storage](https://img.shields.io/badge/Media-Google%20Drive%20%2B%20Calendar-blue.svg)]()
[![Network](https://img.shields.io/badge/Mesh-Tailscale%20Encrypted%202--in--1-green.svg)]()
[![Pipelines](https://img.shields.io/badge/Pipelines-Python%203.12%20%2B%20unittest-yellow.svg)]()

---

> [!NOTE]
> **Repository Scope & Architectural Showcase**:
> This repository serves as a **System Architecture & Agentic AI Engineering Showcase** presenting the control plane, MCP governance, context-window-safe hybrid automation pipelines, human-in-the-loop safety boundaries, and multi-user team scaling blueprint of **Deus Helper**.
> Production configurations, personal skills, Notion workspace IDs, and private automation scripts are maintained in a private repository.

---

## 1. Executive Summary

**Deus Helper** is a portable, Git-versioned personal AI assistant and operations orchestrator built on `Claude Code`, `Model Context Protocol (MCP)` servers, `Notion`, `Google Drive`, and `Google Calendar`.

Rather than relying on fragile web-UI chat histories or uploading raw binary directories into LLM context windows, the system treats **agent instructions, permissions, and modular skills as versioned code** and pairs LLM reasoning with deterministic Python pre-processing pipelines:
- **Hybrid `2-in-1` Execution Topology:** Separates always-on cloud orchestration (`Server-24/7` Ubuntu VPS) from on-demand desktop execution (`My-PC` Windows workstation) over an encrypted `Tailscale` mesh, controllable remotely from mobile devices.
- **Context-Safe Bulk File Indexing (500+ Files):** Two-stage hybrid pipeline (`scripts/sort_files.py`) extracts local metadata and bounded text snippets in Python before LLM classification, preventing context overflow and supporting full rollback.
- **Cost-Bounded Nightly Messenger Triage:** Cursor-tracked (`last_processed_ts`) WhatsApp SQLite scanner (`scripts/scan_whatsapp_nightly.py`) with deterministic noise filtering, deduplication, and contact-graph resolution.
- **Deterministic Media-to-Deck Compiler:** Compiles structured JSON specifications and raw photo directories into compressed, EXIF-corrected `.pptx` and `.pdf` presentations (`scripts/build_presentation.py`).
- **Zero-Lock-In Disaster Recovery:** Automated nightly export of all 5 `Notion` relational databases into Git-versioned Markdown and JSON (`scripts/backup_notion.py`).

---

## 2. Hybrid `2-in-1` System Topology

```mermaid
graph TD
    subgraph Mobile ["Mobile & Remote Control"]
        Phone["Android / Remote Voice & Chat Control"]
    end

    subgraph VPS ["Server-24/7 (Ubuntu Linux VPS)"]
        ClaudeVPS["Claude Code + CLAUDE.md + Modular Skills"]
        Systemd["systemd Timers / Cron Jobs"]
        PyPipelines["Python Pipelines (Digest, Nightly Triage, PPTX, Backup)"]
        WABridge["Messenger MCP Bridge (Local SQLite Cursor)"]
    end

    subgraph Desktop ["My-PC (Windows Workstation via Tailscale)"]
        ClaudePC["Local Agent Node"]
        Allowlist["Whitelisted App Launcher & CLI Print"]
        FileIndexer["2-Stage File Indexer (500+ Files)"]
    end

    subgraph Cloud ["Single Source of Truth (MCP Connected)"]
        Notion["Notion (5 Relational Databases via MCP)"]
        GDrive["Google Drive (Heavy Media & Presentations)"]
        GCal["Google Calendar (Deadlines & Push Alerts)"]
        Git["Private GitHub (Skills, Code & Nightly Notion Mirror)"]
    end

    Phone -->|Remote Control| ClaudeVPS
    Phone -->|Tailscale + RDP/RustDesk| Desktop
    ClaudeVPS --> Notion
    ClaudeVPS --> GDrive
    ClaudeVPS --> GCal
    Systemd --> PyPipelines
    PyPipelines --> WABridge
    PyPipelines --> Notion
    PyPipelines --> Git
    ClaudePC --> FileIndexer
    ClaudePC --> Allowlist
    ClaudeVPS <-->|Tailscale Mesh| Desktop
```

---

## 3. Core AI-Engineering Capabilities

1. **Git-Versioned Agent Control Plane:** System behavior (`CLAUDE.md`), tool/command allowlists (`.claude/settings.json`), and domain skills (`inbox-triage`, `planner-forecast`, `presentation-builder`, `pc-operator`) live in Git so agent behavior never resets across client updates.
2. **Binary Offloading Architecture:** Heavy photos, raw documents, and compiled `.pptx` decks are stored exclusively on `Google Drive` (`Company_Projects/<Slug>/{01_Photo, 02_Docs, 03_Presentations}`), keeping `Notion` and `Git` fast and lightweight via URL references.
3. **Human-in-the-Loop Safety Gates:** Outbound messages, file moves, and destructive deletions strictly require explicit operator confirmation; `.env` and secret files are blocked from agent reads.
4. **Realistic Engineering Boundaries:** Explicitly separates tasks suited for LLMs (triage, synthesis, structured planning) from tasks requiring deterministic local execution (file hashing, EXIF compression, cursor tracking, and local motion detection instead of 24/7 LLM video-stream token burn).

---

## 4. Specifications & Documentation Index

- **[System Architecture Specification](ARCHITECTURE.md)** — Portable agent control plane, `2-in-1` node responsibilities, 5-database Notion ER schema, and Drive offloading hierarchy.
- **[Automation & Hybrid Pipelines](AUTOMATION_AND_PIPELINES.md)** — Engineering deep-dive into the 500+ file 2-stage sorter, nightly messenger triage, `.pptx` compiler, morning digest, and self-diagnostics.
- **[Security, Boundaries & Team Scaling](SECURITY_AND_SCALING.md)** — Allowlist governance, realistic AI boundary analysis, Notion-to-Git disaster recovery, and Stage 2 team scaling (`Claude Team` + `Remote MCP`).
