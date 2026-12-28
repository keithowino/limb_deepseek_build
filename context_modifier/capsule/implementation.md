## 🧭 Design Principles for the Build

1. **Vertical slices, not horizontal layers** — each phase ships something you can use, not just test.
2. **CRUD is a first-class subsystem** — LIMB doesn't just answer; it creates, reads, updates, and deletes real records (projects, tasks, notes, files, calendar events).
3. **UI is a thin client over the orchestrator** — CLI first (fastest feedback), then web UI, then voice. Same Orchestrator.handle() underneath.
4. **Every mutation is permission-gated** — CRUD writes go through the same PermissionGate (create/update/delete = confirm by default).
5. **Everything is an entity** — projects, tasks, notes share one schema so CRUD tooling is generic.

---

## 🗺️ The Roadmap — 8 Phases

```text
Phase 0  Foundation          → repo, config, schemas, logging
Phase 1  L + B minimal       → text REPL that remembers (CLI)
Phase 2  CRUD Core           → Project/Task/Note entities + CRUD tools
Phase 3  I — Integration     → orchestrator, permissions, tool registry
Phase 4  L — Voice           → STT + TTS + wake word
Phase 5  M — Senses          → vision, screen capture, doc parser
Phase 6  UI — Web Dashboard  → FastAPI + React (or HTMX) CRUD console
Phase 7  B — Autonomy        → reflection, routines, proactive behavior
Phase 8  Hardening           → evals, observability, packaging
```

Each phase has: Goal → Deliverables → Definition of Done → Demo.

### Phase 0 — Foundation

Goal: A repo that runs, lints, and has the shared vocabulary.

Deliverables

- `pyproject.toml` (pinned deps), `docker-compose.yml` (redis, qdrant)
- `config/settings.py`, `config/persona.yaml`, `config/permissions.yaml`
- `limb/schemas/*` — `Message`, `Event`, `Episode`, `Fact`, `Routine`
- `limb/utils/logging.py` (structured JSON), `ids.py`, `timing.py`
- .`env.example`, `README.md`, Makefile (`make dev`, `make test`)

Definition of Done

- `make dev` boots a hello-world `Orchestrator` that echoes input.
- `make test` passes with one trivial test.
- `ruff` + `mypy` clean.

Demo: `python -m limb.main` → `you> hi` → `limb> (echo) hi`

### Phase 1 — L + B minimal (Talking Brain, CLI)

Goal: A text assistant with a persona and short-term memory.

Deliverables

- `l_language/llm_core.py` — `LLMAdapter` (plan/execute/respond)
- `l_language/intent_router.py` — classify: chat / query / action
- `l_language/prompts/system.jinja2` — persona prompt
- `b_brain/working_memory.py` — token-budgeted context window
- `adapters/llm/openai.py` (or `ollama.py` for local)
- `main.py` — REPL loop

Definition of Done

- Multi-turn conversation maintains context within token budget.
- Persona is consistent (calm, precise, lightly witty — from `persona.yaml`).
- Conversation history is logged as `Message` objects.

Demo: `you> who are you?` → `limb> I'm LIMB — Language-Integrated Multimodal Brain. At your service, sir.`

### Phase 2 — CRUD Core (the "hands")

Goal: LIMB can create, read, update, delete real records — starting with Projects.

This is the phase you specifically asked for, so it gets its own detail section below. 👇

Deliverables

- `limb/entities/` — `Project`, `Task`, `Note` Pydantic models
- `limb/storage/` — SQLite (dev) via SQLAlchemy + Alembic migrations; Postgres adapter later
- `limb/crud/` — generic `Repository[T]` with `create/get/list/update/delete/search`
- `limb/l_language/tools/crud_tools.py` — LLM-callable tools:
  - `project.create`, `project.ge`t, `project.list`, `project.update`, `project.delete`
  - `task.*`, `note.*` (same pattern)
- `scripts/seed_db.py`

Definition of Done

- `you> create a project called "Apollo"` → row persisted, ID returned, confirmation spoken.
- `you> list my projects` → reads from DB, formatted reply.
- `you> rename Apollo to "Artemis"` → update via natural language.
- `you> delete project Artemis` → requires confirmation (permission gate).
- All mutations are audited in an a`udit_log` table.

Demo: Full CRUD lifecycle via chat, persisted across restarts.

### Phase 3 — I — Integration (Orchestrator + Safety)

Goal: The central bus that routes L ↔ B ↔ M ↔ CRUD, with permissions.

Deliverables

- `i_integration/orchestrator.py` — `handle(Message) → Message, on_event(Event)`
- `i_integration/permissions.py` — PermissionGate + tier enforcement
- `i_integration/event_bus.py` — Redis pub/sub wrapper
- `l_language/tool_calling.py` — tool registry + JSON-schema specs
- `i_integration/safety.py` — confirmation flow ("I need confirmation to delete Apollo. Proceed?")

Definition of Done

- Orchestrator routes: intent → memory recall → plan → tool calls (gated) → response.
- confirm tier pauses and asks the user; autonomous tier executes silently.
- Pending confirmations are tracked per session.

Demo: `you> delete project Apollo` → `limb> This will permanently delete "Apollo" and 3 tasks. Confirm? (yes/no)` → `yes` → deleted + audited.

### Phase 4 — L — Voice

Goal: Speak and listen.

Deliverables

- `l_language/stt.py` — Whisper adapter (file + streaming)
- `l_language/tts.py` — OpenAI/ElevenLabs adapter, persona voice
- `m_multimodal/audio.py` — wake-word (`openWakeWord`/Porcupine), VAD
- `main.py --voice` mode

Definition of Done

- Wake word "LIMB" starts listening; utterance → transcript → response spoken.
- Barge-in supported (user can interrupt).

Demo: Say "LIMB, create a project called Apollo" → spoken confirmation

### Phase 5 — M — Senses

Goal: LIMB sees your screen and reads your documents.

Deliverables

- `m_multimodal/vision.py` — screen capture + VLM (GPT-4o vision / LLaVA) + OCR
- `m_multimodal/parser.py` — PDF/DOCX/XLSX/email → structured context
- `m_multimodal/fusion.py` — merge modalities into one context window
- Tools: `screen.describe`, `doc.parse`, `doc.attach_to_project`

Definition of Done

- you> what's on my screen? → accurate description.
- you> attach invoice.pdf to project Apollo → parsed + linked in DB.

Demo: Screen-aware Q&A + document ingestion into a project.

### Phase 6 — UI — Web Dashboard (the "face")

Goal: A visual console for CRUD + chat + memory inspection.

Deliverables (detail below 👇)

- `limb/api/` — FastAPI app exposing:
  - `POST /chat` (message in → response out) -` GET/POST/PATCH/DELETE /projects`, `/tasks`, `/notes` (REST CRUD)
  - `GET /memory/episodes`, `GET /audit`
  - `WS /ws/chat` — streaming responses

- `ui/` — **React + Vite + TanStack Query + Tailwind + Shadcn** (or HTMX + Jinja for a lighter build)
  - **Chat panel** (streaming, voice button)
  - **Projects board** (list + detail + create/edit/delete)
  - **Tasks kanban** (per project)
  - **Memory inspector** (episodes, facts)
  - **Audit log** (every mutation)
  - **Settings** (persona, autonomy tiers, model)

Definition of Done

- Create a project from the UI → appears in DB → LIMB can "list my projects" and see it.
- Create a project via chat → appears in UI in real time (WS/refresh).
- Delete requires a confirmation modal (mirrors permission gate).
- Memory inspector shows the episode that created the project.

Demo: Split screen — chat on left creates "Apollo"; project board on right updates live.

### Phase 7 — B — Autonomy

Goal: LIMB remembers long-term, learns routines, and acts proactively.

Deliverables

- `b_brain/episodic_memory.py` — Qdrant-backed episode store
- `b_brain/semantic_memory.py` — facts ("user prefers dark mode")
- `b_brain/procedural_memory.py` — routines ("morning briefing" = list tasks + weather)
- `b_brain/reflection.py` — nightly job: summarize episodes → facts, prune stale
- Proactive triggers: "project Apollo has 3 overdue tasks — want a summary?"

Definition of Done

- After a week of use, LIMB recalls "you usually create projects on Mondays."
- A saved routine fires on its trigger phrase or schedule.
- Memory compression keeps DB bounded.

Demo: you> run my morning briefing → routine executes tool chain, speaks summary.

### Phase 8 — Hardening

Goal: Ship-quality.

Deliverables

`scripts/run_eval.py` — golden-set evals (persona, tool-use accuracy, CRUD correctness)

- Observability: OpenTelemetry traces per handle() call, structured logs
- `tests/integration/test_end_to_end.py` — full CRUD + chat flow
- Packaging: docker compose up runs API + UI + Redis + Qdrant + worker

Docs: `README`, `ARCHITECTURE.md`, `CONTRIBUTING.md`

Definition of Done

- One command boots the whole stack.
- Eval suite green; latency budget met (<2s text turn, <4s voice).
- Backup/restore script for the DB + vector store.

Demo: docker compose up → open localhost:3000 → full LIMB.

---

### 🗃️ Phase 2 Deep Dive — CRUD Core (Project example)

Entities (`limb/entities/project.py`)

```py
from __future__ import annotations
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, Field
from limb.utils.ids import new_id

class ProjectStatus(str, Enum):
    ACTIVE = "active"
    PAUSED = "paused"
    DONE = "done"
    ARCHIVED = "archived"

class Project(BaseModel):
    id: str = Field(default_factory=new_id)
    name: str
    description: str = ""
    status: ProjectStatus = ProjectStatus.ACTIVE
    tags: list[str] = Field(default_factory=list)
    created_at: datetime = Field(default_factory=datetime.utcnow)
    updated_at: datetime = Field(default_factory=datetime.utcnow)
```

LLM-callable CRUD tools (`limb/l_language/tools/crud_tools.py`)

```py
from limb.schemas.tools import ToolSpec
from limb.entities.project import Project, ProjectStatus
from limb.crud.repository import Repository
from limb.storage.db import get_session
from limb.storage.models import ProjectRow
from limb.i_integration.audit import audit

def build_project_tools() -> list[ToolSpec]:
    def _repo() -> Repository[ProjectRow]:
        return Repository(get_session(), ProjectRow)

    async def create(name: str, description: str = "", tags: list[str] | None = None) -> dict:
        p = Project(name=name, description=description, tags=tags or [])
        row = _repo().create(ProjectRow(**p.model_dump()))
        audit("project.create", row.id, p.model_dump())
        return {"id": row.id, "name": row.name, "status": row.status}

    async def list_projects(status: str | None = None) -> list[dict]:
        rows = _repo().list()
        if status: rows = [r for r in rows if r.status == status]
        return [{"id": r.id, "name": r.name, "status": r.status} for r in rows]

    async def update_project(id: str, patch: dict) -> dict:
        row = _repo().update(id, patch)
        audit("project.update", id, patch)
        return {"id": row.id, "name": row.name, "status": row.status} if row else {"error": "not found"}

    async def delete_project(id: str) -> dict:
        ok = _repo().delete(id)
        audit("project.delete", id, {})
        return {"deleted": ok}

    return [
        ToolSpec(name="project.create", description="Create a new project",
                 parameters={"name": "string", "description": "string?", "tags": "string[]?"},
                 handler=create, tier="confirm"),
        ToolSpec(name="project.list", description="List projects",
                 parameters={"status": "string?"}, handler=list_projects, tier="autonomous"),
        ToolSpec(name="project.update", description="Update a project",
                 parameters={"id": "string", "patch": "object"}, handler=update_project, tier="confirm"),
        ToolSpec(name="project.delete", description="Delete a project",
                 parameters={"id": "string"}, handler=delete_project, tier="confirm"),
    ]
```

#### Chat → CRUD flow

```text
you>  create a project called "Apollo" for the Mars mission
        │
        ▼ IntentRouter → intent=action, domain=project
        ▼ LLM plans: [{tool: "project.create", args: {name: "Apollo",
                       description: "Mars mission"}}]
        ▼ PermissionGate → tier=confirm → ask user
limb> I'll create project "Apollo" (Mars mission). Confirm? (yes/no)
you>  yes
        ▼ execute → DB insert → audit log → episode stored
limb> Created project "Apollo" (id: 01HX…). 0 tasks.
```

### 🖥️ Phase 6 Deep Dive — UI Architecture

Backend (limb/api/)

```text
limb/api/
├── main.py              # FastAPI app, CORS, auth middleware
├── deps.py              # get_db, get_orchestrator, get_current_user
├── routers/
│   ├── chat.py          # POST /chat, WS /ws/chat
│   ├── projects.py      # REST CRUD
│   ├── tasks.py
│   ├── notes.py
│   ├── memory.py        # GET /memory/episodes, /memory/facts
│   ├── audit.py         # GET /audit
│   └── settings.py      # GET/PATCH persona, autonomy
└── ws_manager.py        # broadcast mutations to connected UIs
```
