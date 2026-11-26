# System Architecture Specification (Deus Helper)
> **Structured following IEEE 1016 SDD conventions**

---

## 1. Portable Agent Control Plane

Unlike stateless chat wrappers, **Deus Helper** implements a deterministic, version-controlled control plane:

| Layer | Artifact | Architectural Responsibility |
|---|---|---|
| **Behavioral Contract** | `CLAUDE.md` | Defines Single Source of Truth boundaries, binary offloading rules, safety invariants, and concise response contracts. |
| **Capability Allowlist** | `.claude/settings.json` | Restricts permitted shell commands, MCP tools, and filesystem scopes. |
| **Modular Skills** | `.claude/skills/` | Task-specific runbooks: `inbox-triage`, `planner-forecast`, `presentation-builder`, `pc-operator`. |
| **Execution Scripts** | `scripts/*.py` | Deterministic Python utilities handling heavy I/O, image compression, cursor tracking, and API batching outside LLM token budgets. |

---

## 2. Hybrid `2-in-1` Node Architecture

### 2.1. `Server-24/7` (Ubuntu Linux VPS)
- **Availability:** Continuous `systemd`-managed background execution.
- **Responsibilities:** `Notion MCP` & `Google Calendar MCP` orchestration, nightly messenger ingestion (`scan_whatsapp_nightly.py`), morning operational digests (`morning_digest.py`), `.pptx` compilation, and nightly Notion-to-Git backups (`backup_notion.py`).

### 2.2. `My-PC` (Windows Workstation)
- **Availability:** On-demand when powered on and unlocked.
- **Responsibilities:** Local bulk file indexing/sorting (`sort_files.py`), allowlisted desktop application launching (`pc_launcher.py` + `config/apps.example.json`), CLI document printing, and encrypted remote screen access via `Tailscale` mesh + RDP/RustDesk.

---

## 3. Single Source of Truth: 5-Database Notion ER Schema

All operational state lives in 5 linked `Notion` databases managed via official `Notion MCP`:

```mermaid
erDiagram
    PROJECTS ||--o{ TASKS : "Project Relation"
    PROJECTS ||--o{ KNOWLEDGE : "Optional Project Link"
    PROJECTS ||--o{ CONTACTS : "Project Association"

    INBOX {
        string Name "Title"
        text Raw_Text "Voice / Chat / Nightly Transcript"
        enum Status "New, Processed, Archived"
        enum Source "Voice, Chat, WhatsApp_Nightly, Manual"
        string External_Ref "Phone / chat_jid"
    }

    PROJECTS {
        string Name "Title"
        string Slug "Drive Folder Identifier"
        enum Status "Planning, Active, Paused, Done, Archived"
        person Owner
        date Deadline
        url Drive_URL "Company_Projects/Slug"
        url Presentation_URL
    }

    TASKS {
        string Name "Title"
        relation Project
        person Assignee
        enum Status "Todo, In Progress, Waiting, Blocked, Done"
        enum Priority "High, Medium, Low"
        date Deadline
        string Calendar_Event_ID "Google Calendar Link"
    }

    KNOWLEDGE {
        string Name "Title"
        enum Category "Process, Template, Reference, Decision"
        multiselect Tags
        relation Project
    }

    CONTACTS {
        string Name "Title"
        phone Phone "Messenger Matching Key"
        string Telegram
        enum Role "Client, Partner, Team, Contractor, Other"
        relation Project
    }
```

### Binary Offloading Hierarchy (`Google Drive`)
To avoid `Notion` upload limits and `Git` repository bloat, binary assets follow a strict convention:
```text
Company_Projects/
└── <Project_Slug>/
    ├── 01_Photo/
    ├── 02_Docs/
    └── 03_Presentations/
```
`Notion` stores only the canonical `Drive_URL` and `Presentation_URL`.

---

## 4. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [Automation & Hybrid Pipelines](AUTOMATION_AND_PIPELINES.md)
- [Security, Boundaries & Team Scaling](SECURITY_AND_SCALING.md)
