# Security, Engineering Boundaries & Team Scaling Blueprint (Deus Helper)

---

## 1. Agentic Safety & Least-Privilege Guardrails

Autonomous agents operating across cloud workspaces and local OS shells require strict structural guardrails:

1. **Command & Application Allowlisting:**
   - `.claude/settings.json` restricts permitted CLI tools and MCP invocations.
   - `scripts/pc_launcher.py` launches Windows desktop applications strictly by matching keys in `config/apps.example.json`, blocking arbitrary binary execution.
2. **Mandatory Human-in-the-Loop Gates:**
   - **External Messaging:** Drafts for WhatsApp/Telegram require explicit owner approval prior to dispatch; automated bulk messaging is prohibited to avoid platform bans.
   - **Destructive Actions:** Deleting `Notion` records, `Google Drive` files, or local workstation files is prohibited without explicit confirmation.
3. **Secret Read Prohibition:** `CLAUDE.md` explicitly forbids reading or printing `.env` files, private keys, or API tokens into chat transcripts.

---

## 2. Realistic Engineering Boundary Analysis

A core principle of **Deus Helper** is distinguishing feasible automation from anti-patterns:

| Domain | Adopted Engineering Solution | Explicitly Rejected Anti-Pattern |
|---|---|---|
| **Desktop GUI Automation** | PowerShell `Start-Process` + UI Automation MCP when screen is unlocked | Attempting GUI automation on a locked Windows session |
| **IP Camera Monitoring** | Local motion-triggered edge detector + on-demand `ffmpeg` snapshot analysis | Streaming 24/7 continuous video frames into an LLM (prohibitive token burn) |
| **Power-Off Wake** | Background `Server-24/7` VPS for always-on tasks; `My-PC` optional | Assuming software can boot a powered-off PC without Wake-on-LAN / smart plug |
| **SaaS Lock-In Mitigation** | Nightly `scripts/backup_notion.py` export to Git Markdown/JSON | Relying solely on cloud SaaS availability without portable backups |

---

## 3. Stage 2: Multi-User Team Scaling Blueprint (5-Person Team)

The architecture is pre-designed to scale from a single owner to a 5-person operational team without rebuilding core workflows:

```mermaid
graph TD
    subgraph Team ["Team Access Layer (Claude Team - 5 Seats)"]
        Owner["Owner (Full Access + My-PC)"]
        Staff1["Team Member 1..4 (Scoped Notion MCP)"]
    end

    subgraph SharedInfra ["Shared Organization Infrastructure"]
        RemoteMCP["VPS HTTP Remote MCP (Shared PPTX & Tools)"]
        NotionRBAC["Notion Workspace (Per-User Project & Task Permissions)"]
        SharedDrives["Google Workspace Shared Drives (Org-Owned Assets)"]
    end

    Owner --> NotionRBAC
    Owner --> SharedDrives
    Owner --> RemoteMCP
    Staff1 --> NotionRBAC
    Staff1 --> SharedDrives
    Staff1 --> RemoteMCP
```

1. **Per-User Notion RBAC:** Each team member authenticates `Notion MCP` under their own Notion account, inheriting workspace permissions per project while receiving assignments via `02_Tasks`.
2. **Organizational Asset Ownership:** Migrates shared folders to `Google Workspace` Shared Drives so files belong to the organization rather than individual personal accounts.
3. **Centralized Remote MCP:** Shared Python utilities (such as `build_presentation.py`) are wrapped behind an authenticated HTTP `Remote MCP` server on the VPS, provisioned centrally to all team seats.
4. **Personal Node Isolation:** The owner's `My-PC` workstation and `Tailscale` remote desktop remain strictly bound to the owner's private credentials.

---

## 4. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Automation & Hybrid Pipelines](AUTOMATION_AND_PIPELINES.md)
