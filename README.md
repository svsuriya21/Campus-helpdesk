# CampusHelpAI — Multi-Agent University Helpdesk Workspace

An evidence-grounded university helpdesk platform built with **FastAPI**, **LangGraph**, **CrewAI**, **TF-IDF RAG**, a separate-process **A2A Policy Specialist**, **n8n** workflow automation, **IMAP** email receipt verification, and a **Notion-inspired dark Streamlit workspace**.

Maintained at [`TANTHETA7/CampusHelpAI`](https://github.com/TANTHETA7/CampusHelpAI) by **Tanmay**.

> **Important:** All included college documents in `docs/` are fictional sample data for coursework and demonstration purposes. They are not actual CMRIT or VTU rules. Do not use this application to make real academic, fee, or examination decisions.

---

## 1. Maintenance, Scope & License Notice

- **Maintainer & Frontend Author:** **Tanmay** ([`TANTHETA7`](https://github.com/TANTHETA7))
  - Notion-inspired dark theme (`#191919` / `#202020` / `#252525`) via `.streamlit/config.toml` and `frontend/styles.py`.
  - Modular Streamlit frontend architecture under `frontend/` (`api_client.py`, `components.py`, `styles.py`, and workspace views `student.py`, `history.py`, `staff.py`, `knowledge.py`) and updated `streamlit_app.py`.
  - Workspace UX improvements: persistent sidebar navigation with cached `/health` indicators, sample policy topic chips, input validation, expandable citation/RAG/A2A panels, enquiry archive lookup (`My Enquiries`), two-step confirmation with rerun/double-click guards in `Staff Review Desk`, IMAP verification quick-select, and read-only `Knowledge & Evidence` browser over `docs/`.
- **Core Backend & Supporting Files:**
  - The FastAPI backend (`app/`), A2A policy specialist service (`a2a_service/server.py`), n8n workflow (`n8n/campushelp_workflow.json`), sample policy documents (`docs/`), service scripts (`scripts/`), and RAG retrieval tests (`tests/test_rag.py`) originate from an earlier coursework codebase preserved in the Git commit history.
- **Third-Party Dependencies:**
  - Open-source Python packages listed in `requirements.txt` (`crewai`, `langgraph`, `langchain-core`, `fastapi`, `uvicorn`, `streamlit`, `requests`, `python-dotenv`, `scikit-learn`, `pypdf`, `python-multipart`, `pydantic`), each governed by its respective upstream license.

### License Notice

The foundational codebase preserved in Git history does not include a declared open-source `LICENSE` file. Accordingly, **no open-source license has been added or applied** to the inherited files, and existing Git commit attribution remains intact.

---

## 2. Workspace Features

The Streamlit interface (`streamlit_app.py`) provides four workspace views:

1. **Student Enquiries** (`frontend/views/student.py`)
   - Submit enquiries with student email validation and clickable sample policy topic chips.
   - Displays AI-generated answer, confidence score, A2A exchange status, explicit review/escalation callouts, expandable source citations, retrieved RAG passages with similarity scores, and A2A specialist findings.
2. **My Enquiries** (`frontend/views/history.py`)
   - Lists persisted enquiries from `GET /api/enquiries` with search, student email, and status filters, plus direct lookup via `GET /api/enquiry/{enquiry_id}`.
3. **Staff Review Desk & Email Verification** (`frontend/views/staff.py`)
   - Displays live counts (`Pending Review`, `Approved`, `Rejected`, `Total Recorded`) calculated from backend records.
   - Provides a selectable review queue, full evidence/conflict inspection, reviewer name and comment inputs, inline confirmation before `Approve & Send Email` or `Reject Response`, and session guards against duplicate decision requests.
   - Includes an **Email Receipt Verification (IMAP)** panel calling `POST /api/verify-email` to check whether an approved message arrived in the configured inbox.
4. **Knowledge & Evidence** (`frontend/views/knowledge.py`)
   - Read-only browser for the indexed policy documents in `docs/` with keyword filtering and live retrieval/citation counts from `/api/enquiries`.

---

## 3. Architecture

```mermaid
flowchart TD
  A[Student question / n8n webhook] --> B[FastAPI: app/api.py]
  B --> C[LangGraph shared state: app/workflow.py]
  C --> D[RAG: TF-IDF retrieval over docs/]
  D --> E[Separate A2A specialist: a2a_service/server.py]
  E --> F[CrewAI: Student Enquiry Analyst]
  F --> G[CrewAI: College Policy Specialist]
  G --> H[CrewAI: Response Reviewer]
  H --> I{Conflict, missing evidence, low confidence, or A2A issue?}
  I -->|Yes| J[Streamlit Staff Review Desk]
  I -->|No| J
  J -->|Approved| K[n8n SMTP email]
  J -->|Rejected| L[Persist rejection; no email]
  K --> M[Test inbox]
  M --> N[IMAP receipt verification]
```

### Agent Roles

| Agent | Responsibility |
|---|---|
| Student Enquiry Analyst | Classifies the question and identifies the policy domain and required facts. |
| College Policy Specialist | Interprets retrieved policy passages and remote A2A specialist findings with citations. |
| Response Reviewer | Audits evidence, citations, confidence, conflicts, and unsupported claims, outputting structured JSON. |
| Remote A2A Policy Specialist | Separate FastAPI JSON-RPC 2.0 service (`/.well-known/agent.json`, `/a2a`, `/health`) that inspects retrieved passages and flags conflicting thresholds or missing evidence. |

---

## 4. Project Structure

```text
CampusHelpAI/
├── .streamlit/
│   └── config.toml                # Streamlit dark theme base configuration
├── a2a_service/
│   └── server.py                  # Separate-process A2A policy specialist (port 8100)
├── app/
│   ├── __init__.py
│   ├── agents.py                  # CrewAI agents and sequential tasks
│   ├── api.py                     # FastAPI endpoints, decisions, IMAP verification (port 8000)
│   ├── config.py                  # Environment configuration
│   ├── rag.py                     # TF-IDF document ingestion and retrieval
│   └── workflow.py                # LangGraph workflow state and routing
├── docs/
│   ├── 01_attendance_policy.md
│   ├── 02_attendance_revision_conflict_demo.md
│   ├── 03_examination_rules.md
│   ├── 04_fee_rules.md
│   ├── 05_library_rules.md
│   └── workflow_diagram.mmd
├── evidence/
│   └── README.md                  # Checklist for genuine verification screenshots
├── frontend/
│   ├── __init__.py
│   ├── api_client.py              # HTTP client helpers for FastAPI & A2A health
│   ├── components.py              # Reusable UI cards, badges, citations, RAG & A2A panels
│   ├── styles.py                  # Notion-inspired dark theme CSS & responsive rules
│   └── views/
│       ├── __init__.py
│       ├── history.py             # My Enquiries archive & ID lookup
│       ├── knowledge.py           # Policy document & citation browser
│       ├── staff.py               # Staff Review Desk & IMAP receipt verification
│       └── student.py             # Student Enquiries workspace
├── n8n/
│   └── campushelp_workflow.json   # n8n intake and approval email workflow export
├── scripts/
│   ├── test_services.ps1          # PowerShell health check helper
│   └── test_services.sh           # Bash health check helper
├── tests/
│   └── test_rag.py                # Unit tests for RAG document retrieval
├── .env.example                   # Environment template (placeholders only)
├── .gitignore
├── README.md
├── requirements.txt
└── streamlit_app.py               # Streamlit application entry point
```

---

## 5. Prerequisites

- **Python 3.10–3.12** recommended.
- **Ollama** running locally with a model such as `llama3.1:8b`, **or** an **OpenAI API key**.
- **n8n** (optional, required for automated intake webhook and SMTP email dispatch).
- **Test sender & IMAP test inbox** (optional, required for end-to-end SMTP delivery and IMAP receipt verification).

---

## 6. Setup & Configuration

### Windows PowerShell

```powershell
git clone https://github.com/TANTHETA7/CampusHelpAI.git
cd CampusHelpAI
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
Copy-Item .env.example .env
```

If PowerShell blocks script execution for the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### macOS / Linux

```bash
git clone https://github.com/TANTHETA7/CampusHelpAI.git
cd CampusHelpAI
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
cp .env.example .env
```

### Environment Variables (`.env`)

Configure `.env` from `.env.example` (never commit `.env` or real credentials):

- **LLM Provider**:
  - Local Ollama (default): `LLM_PROVIDER=ollama`, `OLLAMA_MODEL=llama3.1:8b`, `OLLAMA_BASE_URL=http://localhost:11434`
  - OpenAI: `LLM_PROVIDER=openai`, `OPENAI_API_KEY=...`, `OPENAI_MODEL=gpt-4o-mini`
- **Service URLs**:
  - `APP_API_URL=http://localhost:8000`
  - `A2A_SPECIALIST_URL=http://localhost:8100/a2a`
  - `N8N_ENQUIRY_WEBHOOK=http://localhost:5678/webhook/campus-enquiry`
  - `N8N_APPROVAL_WEBHOOK=http://localhost:5678/webhook/approved-response`
- **Email / IMAP Verification**:
  - Configure `IMAP_HOST`, `IMAP_PORT`, `IMAP_USER`, and `IMAP_PASSWORD` for inbox receipt verification, and configure SMTP credentials inside n8n for outgoing email delivery.

---

## 7. Running the Three Services

Open three terminals inside the activated virtual environment:

**Terminal 1 — A2A Policy Specialist (`port 8100`)**

```bash
python -m uvicorn a2a_service.server:app --host 0.0.0.0 --port 8100 --reload
```

**Terminal 2 — FastAPI Backend & LangGraph/CrewAI API (`port 8000`)**

```bash
python -m uvicorn app.api:app --host 0.0.0.0 --port 8000 --reload
```

**Terminal 3 — Streamlit Frontend (`port 8501`)**

```bash
streamlit run streamlit_app.py
```

Verify service health using `scripts/test_services.ps1` (Windows) or `scripts/test_services.sh` (macOS/Linux), or visit:
- `http://localhost:8000/health`
- `http://localhost:8100/health`
- `http://localhost:8100/.well-known/agent.json`
- `http://localhost:8501`

---

## 8. n8n & Email Verification Setup

1. Start n8n (default `http://localhost:5678`) and import `n8n/campushelp_workflow.json` via **Workflows → Import from File**.
2. Configure the SMTP credential on **Send Approved Email** (e.g., Gmail SMTP `smtp.gmail.com`, port `587`, STARTTLS with an app password).
3. If n8n runs in Docker Desktop, `http://host.docker.internal:8000` reaches the host FastAPI service; if n8n runs natively, update HTTP Request nodes to `http://localhost:8000` if needed.
4. Activate the workflow and copy the production webhook URLs into `N8N_ENQUIRY_WEBHOOK` and `N8N_APPROVAL_WEBHOOK` in `.env`, then restart the FastAPI backend.
5. After approving an enquiry in **Staff Review Desk**, enter its Enquiry ID under **Email Receipt Verification (IMAP)** and click **Check test inbox** to confirm actual inbox delivery.

---

## 9. Testing & API Endpoints

Run the RAG retrieval unit tests:

```bash
python -m unittest discover -s tests -v
```

### Demonstration Scenarios
1. **RAG Citation**: Ask *"How many books can a student borrow?"* → retrieves `05_library_rules.md` (`## Borrowing`).
2. **Conflict Detection**: Ask *"What is the minimum attendance required to appear for the semester examination?"* → retrieves both the 75% current circular (`01_attendance_policy.md`) and 80% draft circular (`02_attendance_revision_conflict_demo.md`), flags the conflict via A2A, and routes to `pending_approval`.
3. **Human Approval / Rejection**: Approve or reject pending enquiries from **Staff Review Desk**. Approval triggers `N8N_APPROVAL_WEBHOOK`; rejection persists status `rejected` with no email sent.

### API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | FastAPI backend health check |
| `POST` | `/api/enquiry` | Run RAG + A2A + CrewAI workflow and persist enquiry |
| `GET` | `/api/enquiries` | List all persisted enquiries |
| `GET` | `/api/enquiry/{enquiry_id}` | Fetch a single enquiry record |
| `POST` | `/api/enquiry/{enquiry_id}/decision` | Record staff `approve` or `reject` decision |
| `POST` | `/api/verify-email` | Search configured IMAP inbox for delivery receipt |
| `POST` | `/api/n8n-log` | Append n8n execution event to `data/n8n_events.jsonl` |

---

## 10. Implementation Notes

- Retrieval uses lightweight in-memory TF-IDF (`scikit-learn`) over `docs/` so no external embedding API is required.
- LLM output is parsed as JSON in `app/workflow.py`; if a model returns non-JSON text, the workflow safely falls back to `requires_human = True` (`confidence = 0.4`) so staff review is required.
- Local runtime data (`data/*.json`, `data/*.jsonl`), `.env`, `.venv/`, and `.streamlit/secrets.toml` are excluded by `.gitignore`.
