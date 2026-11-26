# Automation & Hybrid AI Pipelines Specification (Deus Helper)

---

## 1. Context-Safe Bulk File Organizer (`scripts/sort_files.py`)

Passing 500+ raw documents or images directly into an LLM context window is slow, expensive, and prone to truncation. **Deus Helper** solves this with a deterministic two-stage hybrid pipeline:

```mermaid
graph LR
    Dir["Raw Directory (500+ Files)"] --> S1["Stage 1: Local Python Indexer (PyMuPDF, python-docx, openpyxl, Pillow EXIF)"]
    S1 --> Summary["Compact Metadata + ~500-Char Text Snippets"]
    Summary --> S2["Stage 2: LLM Classification -> JSON Move Plan"]
    S1 -->|Unreadable / Scanned| Unsorted["_Unsorted_Review/ (Targeted Vision Review)"]
    Unsorted --> S2
    S2 --> Confirm{"Human Confirmation"}
    Confirm -->|Approved| Move["Execute Moves + Write Rollback Ledger"]
```

- **Stage 1 (Zero Token Cost):** Extracts filenames, timestamps, file types, EXIF metadata, and bounded ~500-character text previews locally.
- **Stage 2 (Targeted Intelligence):** The LLM evaluates only the compact index (plus targeted vision review strictly for `_Unsorted_Review/` items) to emit a structured JSON move plan.
- **Reversible Execution:** File moves are executed only after human approval and logged to a rollback manifest for deterministic undo.

---

## 2. Cost-Bounded Nightly Messenger Triage (`scripts/scan_whatsapp_nightly.py`)

```mermaid
sequenceDiagram
    autonumber
    participant Bridge as Messenger SQLite Store
    participant Cursor as Cursor & Noise Pre-Filter
    participant Contacts as Notion 04_Contacts
    participant LLM as Bounded LLM Extractor
    participant Inbox as Notion 00_Inbox

    Cursor->>Bridge: Query messages where ts > last_processed_ts
    Cursor->>Cursor: Strip system noise, media-only & duplicates
    Cursor->>Contacts: Resolve known phone/JID & flag unknown senders
    Cursor->>LLM: Send batched compact digest
    LLM-->>Inbox: Create structured New items with Source & External_Ref
    Cursor->>Cursor: Advance last_processed_ts cursor
```

- **Incremental Cursor:** Processes only messages newer than `last_processed_ts`, bounding daily API token cost.
- **Contact Graph Enrichment:** Cross-references sender identifiers against `04_Contacts` and flags unknown numbers for operator review.

---

## 3. Automated Presentation Compiler (`scripts/build_presentation.py`)

- **Input:** Structured JSON slide specification + project photo directory.
- **Processing:** Performs EXIF orientation correction and `Pillow` image compression before embedding into branded `.pptx` layouts, with optional `--pdf` export.
- **Benefit:** Eliminates manual slide formatting while keeping output decks compact for mobile sharing.

---

## 4. Morning Operational Digest, Diagnostics & Alerts

- **`scripts/morning_digest.py`:** Queries `Notion` for overdue tasks, today's deadlines, stale `Waiting > 48h` items, and unprocessed `00_Inbox` entries into a single morning brief.
- **`scripts/doctor.py`:** Pre-flight diagnostic verifying Python runtime, `.env` completeness, external CLI utilities, and `Notion API` connectivity.
- **`scripts/notify.py`:** Multi-channel failure alerting (local, Telegram, and Notion) for unattended `systemd`/`cron` jobs.
- **`tests/`:** Automated `unittest` suite validating `.pptx` generation, file sorting/rollback, allowlisted app launching, nightly messenger scanning, and morning digest aggregation.

---

## 5. Related Technical Specifications

- [System Landing & Project Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Security, Boundaries & Team Scaling](SECURITY_AND_SCALING.md)
