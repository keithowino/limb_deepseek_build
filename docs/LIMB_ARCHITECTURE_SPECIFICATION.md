# L.I.M.B. — Architecture Specification

**Document ID:** LIMB-ARCH-001
**Version:** 1.0.0 (Draft for Build)
**Status:** Living Document
**Owner:** LIMB Core Team
**Last Updated:** 2026-12-28

---

## Table of Contents

1. [System Identity and Philosophy](#1-system-identity-and-philosophy)
2. [Core Architectural Principles](#2-core-architectural-principles)
3. [Cognitive Architecture and Reasoning Engine](#3-cognitive-architecture-and-reasoning-engine)
4. [Memory Architecture and Persistence](#4-memory-architecture-and-persistence)
5. [Multimodal Perception and Processing](#5-multimodal-perception-and-processing)
6. [Tool Orchestration and Autonomous Execution](#6-tool-orchestration-and-autonomous-execution)
7. [Application and Device Integrations](#7-application-and-device-integrations)
8. [Security, Permissions, and Human Oversight](#8-security-permissions-and-human-oversight)
9. [Extensibility and Future Capabilities](#9-extensibility-and-future-capabilities)
10. [Appendices](#10-appendices)

---

## 1. System Identity and Philosophy

### 1.1 Identity

**L.I.M.B.** — _Language-Integrated Multimodal Brain_ — An intelligent, persistent, multimodal system that uses language as its unifying interface for understanding, reasoning, interacting with and controlling the digital environment. The name is deliberate:

- **Limb** denotes an _extension of the self_ — an extra hand that reaches into the digital world on the user's behalf.
- The acronym encodes the four architectural pillars: **L**anguage, **I**ntegration, **M**ultimodal, **B**rain.

LIMB is not a chatbot. It is a **stateful cognitive system** with memory, perception, tool use, and a consistent persona that persists across sessions.

### 1.2 Philosophy

| Principle                         | Meaning                                                                                                                  |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Language as substrate**         | Language is not one channel among many — it is the unifying representation that binds vision, audio, memory, and action. |
| **Augmentation, not replacement** | LIMB extends the user's agency. It proposes, prepares, and (with permission) acts — but the user remains the principal.  |
| **Transparency over magic**       | LIMB always states _what it perceived_, _what it recalls_, and _what it intends to do_ before acting.                    |
| **Reversibility by default**      | Mutations are auditable and (where feasible) undoable. Irreversible actions require explicit confirmation.               |
| **Local-first, cloud-optional**   | The core loop runs on the user's hardware; cloud models are pluggable providers, never hard dependencies.                |
| **Persona as contract**           | The assistant's voice, tone, and manner are a stable interface — not an accident of the current model.                   |

### 1.3 Non-Goals

LIMB explicitly does **not**:

- Operate autonomously on the user's behalf without a defined permission tier.
- Retain data without the user's ability to inspect, export, or delete it.
- Present itself as human, or conceal that it is an AI system.
- Depend on any single model vendor for core functionality.

---

## 2. Core Architectural Principles

### 2.1 Four-Pillar Decomposition

```mermaid
---
config:
  layout: elk
  elk:
    <!-- mergeEdges: true -->
  markdownAlwaysOn: true

---
flowchart TB
    A[
        L — LANGUAGE
Speech-to-Text · Intent Routing · LLM Reasoning · TTS
     ]
    B[
        I — INTEGRATION
Orchestrator · Event Bus · API Gateway · Permissions
     ]
    C[M — MULTIMODAL\n- Vision · Audio · Sensors\n- Parsers · Fusion Layer]
    D[B — BRAIN \n- Working · Episodic\n- Semantic · Procedural\n- Reflection · Persona]

    A --> B --> C
    B --> D
```

Every feature must map cleanly to one of these pillars. Cross-cutting concerns (security, observability) live in the Integration layer.

### 2.2 Architectural Principles

| #   | Principle                        | Implication                                                                                                                                                        |
| --- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| P1  | **Single entry point**           | All user input and system events flow through `Orchestrator.handle()` / `.on_event()`. No module bypasses it.                                                      |
| P2  | **Adapter boundary**             | Every external dependency (LLM, vector store, STT, TTS, cloud API) sits behind a thin adapter interface. Swapping providers is a config change, not a code change. |
| P3  | **Schema-first**                 | All inter-module communication uses Pydantic models from `limb.schemas`. Untyped dicts are prohibited at module boundaries.                                        |
| P4  | **Async by default**             | The core loop is asynchronous. Long operations (vision, network, model calls) never block the event loop.                                                          |
| P5  | **Permission-gated mutation**    | Every state-changing action passes through `PermissionGate`. Tiers are declared per tool, not per call site.                                                       |
| P6  | **Episode as unit of memory**    | Every interaction is persisted as an `Episode`. Reflection compresses episodes into facts and routines.                                                            |
| P7  | **Observable by construction**   | Every `handle()` call emits a trace with spans for routing, recall, planning, tool execution, and response.                                                        |
| P8  | **Deterministic where possible** | Tool schemas, permission tiers, and memory schemas are deterministic. Only the LLM's planning and language generation are probabilistic.                           |
| P9  | **Progressive autonomy**         | Autonomy is earned per action class over time, based on user confirmation history.                                                                                 |
| P10 | **Fail safe, fail loud**         | On ambiguity or error, LIMB asks rather than guesses. Errors are surfaced, never silently swallowed.                                                               |

### 2.3 Component Interaction Model

```mermaid
---
config:
  layout: elk
  elk:
    <!-- mergeEdges: true -->

---
flowchart TB
    A[User / Event Source]
    B[Orchestrator]
    C[Intent Router]
    D[Memory Recal]
    E[Planner LLM]
    F[Persona State]
    G[Tool Registry ──► PermissionGate]
    H[Tool Execution ◄── Confirmation]
    I[Response Generation ──► TTS / UI / Log]

    A --> B --> C --> G
    B --> D --> G --> H --> I
    B --> E --> G --> H --> B
    B --> F --> G
```

---

## 3. Cognitive Architecture and Reasoning Engine

### 3.1 The Cognitive Loop

LIMB's reasoning follows a five-stage loop per interaction:

```mermaid
---
config:
  markdownAlwaysOn: true
---
flowchart LR
  Fmt["Formatted [**bold** and `code` link](https://mermaid.js.org)"]
  Esc["Literal `[text](https://example.com)` and `<a href='https://example.com'>x</a>`"]
  Fmt --> Esc
```

```mermaid
---
config:
  markdownAlwaysOn: true
  layout: elk
  elk:
    <!-- mergeEdges: true -->

---
flowchart LR
    A[PERCEIVE]
    B[RECALL]
    C[PLAN]
    D[ACT]
    E[RESPOND]

    F["Normalize Retrieve Decompose Execute Synthesize
input into relevant goal into tool calls answer with
Message episodes + ordered (gated by persona +
schema facts tool steps permissions) citations
    "]

    A --> B --> C --> D --> E

    A --> F
    A --> F
    A --> F
    A --> F
    A --> F

```

| Stage        | Responsibility                                                                                          | Component                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Perceive** | Normalize raw input (text, voice, image, event) into a `Message` with modality + metadata.              | `l_language/stt.py`, `m_multimodal/*`, `schemas/messages.py` |
| **Recall**   | Retrieve relevant episodes, facts, and routines from memory. Rank by recency × importance × similarity. | `b_brain/episodic_memory.py`, `semantic_memory.py`           |
| **Plan**     | Decompose the goal into an ordered list of `PlanStep`s (tool + args). Use LLM with tool schemas.        | `l_language/llm_core.py`                                     |
| **Act**      | Execute each step through the permission gate. Capture results into working memory.                     | `i_integration/orchestrator.py`, `permissions.py`            |
| **Respond**  | Synthesize a final answer in persona, citing memory and tool results as appropriate.                    | `l_language/llm_core.py`, `b_brain/persona.py`               |

### 3.2 Intent Routing

Before planning, every message is classified:

| Intent Class   | Description                                   | Route                                  |
| -------------- | --------------------------------------------- | -------------------------------------- |
| `chat`         | Casual conversation, no side effects.         | Direct LLM response.                   |
| `query`        | Question over memory, documents, or sensors.  | Recall → LLM response.                 |
| `action`       | Requires tool execution (CRUD, integrations). | Plan → PermissionGate → Act → Respond. |
| `routine`      | Matches a known procedural memory trigger.    | Execute stored routine chain.          |
| `confirmation` | Response to a pending confirmation.           | Resume or cancel the pending plan.     |
| `interrupt`    | Cancels current execution.                    | Abort in-flight plan, acknowledge.     |

Routing uses a lightweight classifier (few-shot LLM call or fine-tuned model) — never the full reasoning LLM, to keep latency low.

### 3.3 Planning Model

A `Plan` is an ordered list of `PlanStep`s:

```python
class PlanStep(BaseModel):
    tool: str              # e.g. "project.create"
    args: dict             # validated against tool schema
    depends_on: list[int]  # indices of prior steps (DAG support)
    reversible: bool       # informs confirmation UX
```

**Planning constraints:**

- The LLM sees only **registered tool schemas** — it cannot invoke unregistered capabilities.
- Plans are **validated** against schemas before execution; invalid plans are rejected and retried once.
- Multi-step plans execute in **topological order** (DAG), with independent steps run in parallel where safe.
- A plan step's failure halts dependent steps and surfaces the error; independent steps continue.

### 3.4 Reasoning Engine Interfaces

```python
class ReasoningEngine(Protocol):
    async def classify(self, msg: Message) -> Intent: ...
    async def plan(self, context: Context, tools: list[ToolSpec]) -> Plan: ...
    async def execute(self, step: PlanStep) -> ToolResult: ...
    async def respond(self, context: Context) -> Message: ...
```

The default implementation wraps an LLM adapter (OpenAI, Anthropic, Ollama). Alternative implementations (rule-based, hybrid) are drop-in.

### 3.5 Persona State

`b_brain/persona.py` maintains a `PersonaState`:

- **Voice identity** (TTS voice, pacing)
- **Tone parameters** (formality, wit, verbosity)
- **Address style** (name, honorific)
- **Affect state** (neutral / focused / celebratory — influences phrasing, not content)

Persona state is loaded from `config/persona.yaml` and persists across sessions. It is **advisory** to the LLM (via system prompt) and **binding** on the TTS layer.

---

## 4. Memory Architecture and Persistence

### 4.1 Memory Taxonomy

LIMB implements four memory types, modeled after human cognitive architecture:

| Type                  | Purpose                             | Storage                                  | Retention            |
| --------------------- | ----------------------------------- | ---------------------------------------- | -------------------- |
| **Working Memory**    | Current conversation context        | In-process, token-budgeted deque         | Session              |
| **Episodic Memory**   | Past interactions (what happened)   | Vector DB (Qdrant) + relational metadata | Compressed over time |
| **Semantic Memory**   | Stable facts (what is true)         | Knowledge graph + embeddings             | Until contradicted   |
| **Procedural Memory** | Learned routines (how to do things) | Relational DB (tool chains)              | Until disabled       |

### 4.2 Working Memory

- **Scope:** current session.
- **Budget:** configurable token ceiling (default 8,000).
- **Contents:** ordered `Message` turns + `ToolResult` records.
- **Eviction:** oldest turns evicted when budget exceeded; evicted turns are candidates for episodic storage.
- **Rendering:** `render(current, recalled, intent)` produces the LLM context string.

### 4.3 Episodic Memory

**Storage:** Qdrant collection `limb_episodes`.

**Schema:**

| Field        | Type        | Indexed | Purpose                 |
| ------------ | ----------- | ------- | ----------------------- |
| `id`         | ULID        | primary | Unique episode ID       |
| `embedding`  | float[1536] | vector  | Semantic search         |
| `summary`    | text        | —       | Human-readable gist     |
| `messages`   | string[]    | —       | Original turns          |
| `tags`       | string[]    | payload | Filtering               |
| `importance` | float       | payload | 0..1, set by reflection |
| `created_at` | datetime    | payload | Recency ranking         |
| `session_id` | string      | payload | Session grouping        |

**Retrieval:** `search(query, k=5)` embeds the query and returns top-k by cosine similarity, re-ranked by `importance × recency_decay`.

### 4.4 Semantic Memory

**Storage:** hybrid — a relational `facts` table plus an embedding index for fuzzy lookup.

**Schema (`Fact`):**

```
id · subject · predicate · object · confidence · source_episode · updated_at
```

**Operations:**

- `assert(fact)` — insert or merge with existing (higher confidence wins).
- `contradict(fact)` — mark stale; supersede on next reflection.
- `query(subject, predicate?)` — exact or fuzzy lookup.

### 4.5 Procedural Memory

**Storage:** relational `routines` table.

**Schema (`Routine`):**

```
id · name · trigger_phrases[] · steps[] · enabled · last_run · success_rate
```

**Execution:** matched by phrase (exact or fuzzy) or by schedule. Steps are `PlanStep` objects — the same format the planner produces, so routines are essentially _cached plans_.

### 4.6 Reflection Loop

A background job (nightly or every N episodes) performs:

1. **Summarize** recent episodes into candidate facts.
2. **Promote** high-confidence facts into semantic memory.
3. **Detect routines** — repeated similar plans become candidate routines.
4. **Prune** low-importance episodes older than a threshold (configurable).
5. **Update importance** scores based on access frequency.

Reflection is **idempotent** and **logged** to the audit trail.

### 4.7 Persistence Guarantees

| Guarantee         | Implementation                                                                             |
| ----------------- | ------------------------------------------------------------------------------------------ |
| **Durability**    | Episodes written to Qdrant + Postgres in the same logical transaction (outbox pattern).    |
| **Consistency**   | Relational entities (projects, tasks, notes) are strongly consistent via SQL transactions. |
| **Exportability** | `limb export` dumps all memory to JSONL; `limb import` restores.                           |
| **Deletability**  | `limb forget <id>` removes an episode and cascades to derived facts.                       |
| **Backup**        | `scripts/backup.sh` snapshots Postgres + Qdrant volumes.                                   |

---

## 5. Multimodal Perception and Processing

### 5.1 Modality Matrix

| Modality     | Input Sources                        | Processing                             | Output to Fusion                             |
| ------------ | ------------------------------------ | -------------------------------------- | -------------------------------------------- |
| **Text**     | Keyboard, clipboard, documents       | Tokenization, entity extraction        | Normalized text + entities                   |
| **Voice**    | Microphone                           | Wake word → VAD → STT                  | Transcript + speaker ID + confidence         |
| **Vision**   | Screen capture, camera, images       | VLM description, OCR, object detection | Scene description + extracted text + objects |
| **Sensor**   | System metrics, smart home, location | Thresholding, aggregation              | Structured readings                          |
| **Document** | PDF, DOCX, XLSX, email               | Parsing → structured chunks            | Chunked text + metadata                      |

### 5.2 Fusion Layer

The fusion layer (`m_multimodal/fusion.py`) combines active modalities into a single `PerceptionContext`:

```python
class PerceptionContext(BaseModel):
    primary_modality: Modality
    text: str | None
    transcript: str | None
    scene_description: str | None
    extracted_text: list[str]
    sensor_readings: dict[str, float]
    attachments: list[Attachment]
    confidence: float
```

**Fusion rules:**

- **Temporal alignment** — modalities captured within a 2-second window are fused into one context.
- **Explicit reference** — deictic language ("this", "that", "here") triggers capture of the relevant modality.
- **Conflict resolution** — when modalities disagree (e.g., voice says "left" but pointing gesture says "right"), the text modality wins and the conflict is logged.
- **Privacy gates** — vision and audio capture require explicit enablement per session (see §8).

### 5.3 Perception Pipeline

```
Trigger (wake word / user query / event)
        │
        ▼
┌───────────────────┐
│  Capture Manager  │──► selects active modalities
└─────────┬─────────┘
          │
   ┌──────┼──────┬──────────┐
   ▼      ▼      ▼          ▼
 Voice  Vision  Sensor   Document
  STT    VLM     Poll     Parser
   │      │      │          │
   └──────┴──────┴──────────┘
          │
          ▼
   Fusion Layer ──► PerceptionContext ──► Orchestrator
```

### 5.4 Vision Subsystem

- **Capture:** screen (via `mss` / OS APIs), camera (via OpenCV), or file upload.
- **Understanding:** VLM call (GPT-4o vision, LLaVA, or local equivalent) with a structured prompt returning `{description, objects, text_blocks, ui_elements}`.
- **OCR:** Tesseract fallback for text extraction when VLM confidence is low.
- **Privacy:** screen capture is **opt-in per session** and **never persisted** unless the user explicitly attaches it to a project.

### 5.5 Audio Subsystem

- **Wake word:** `openWakeWord` or Porcupine, local, always-on when voice mode is enabled.
- **VAD:** Silero VAD for utterance boundary detection.
- **STT:** Whisper (local) or Deepgram (cloud), selectable via config.
- **Speaker ID:** optional; used to distinguish the primary user from others.
- **Barge-in:** VAD detects user speech during TTS playback and interrupts.

### 5.6 Document Subsystem

- **Parsers:** `pypdf` (PDF), `python-docx` (DOCX), `openpyxl` (XLSX), `email` stdlib (EML).
- **Chunking:** semantic chunking (paragraph + heading aware), 512-token target with 64-token overlap.
- **Linking:** parsed documents can be attached to entities (`project.attach_document`), making them retrievable in that context.

---

## 6. Tool Orchestration and Autonomous Execution

### 6.1 Tool Specification

Every capability LIMB can invoke is a `ToolSpec`:

```python
class ToolSpec(BaseModel):
    name: str                    # "project.create"
    description: str             # human-readable, shown to LLM
    parameters: dict             # JSON Schema
    handler: Callable            # async function
    tier: AutonomyTier           # observe|suggest|confirm|autonomous
    reversible: bool             # informs confirmation UX
    category: str                # "crud" | "integration" | "system" | "perception"
    idempotent: bool             # safe to retry
```

### 6.2 Tool Registry

The registry (`l_language/tool_calling.py`) is the single source of truth:

- **Registration:** tools self-register via decorator or module scan at boot.
- **Discovery:** the LLM receives only tools whose `category` is enabled in the current session.
- **Versioning:** tools carry a semantic version; breaking changes require a new name.
- **Validation:** arguments are validated against `parameters` before execution; invalid calls are rejected with a structured error.

### 6.3 Execution Pipeline

```
PlanStep
   │
   ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Validate    │───►│  Permission  │───►│   Execute    │
│  arguments   │    │    Gate      │    │   handler    │
└──────────────┘    └──────┬───────┘    └──────┬───────┘
                           │                   │
                    ┌──────▼───────┐    ┌──────▼───────┐
                    │  Confirmation│    │   Result     │
                    │  required?   │    │  + audit     │
                    └──────────────┘    └──────────────┘
```

**Execution guarantees:**

- **Timeout:** every tool has a configurable timeout (default 30s).
- **Retry:** idempotent tools retry up to 3× with exponential backoff.
- **Circuit breaker:** repeated failures disable a tool for a cooldown period.
- **Audit:** every execution writes an `audit_log` row (tool, args hash, result hash, user, timestamp).

### 6.4 Autonomy Tiers

| Tier           | Behavior                                | Example Tools                                  |
| -------------- | --------------------------------------- | ---------------------------------------------- |
| **Observe**    | Read-only, executes silently.           | `project.list`, `system.metrics`, `web.search` |
| **Suggest**    | Proposes an action; user must invoke.   | `email.draft`, `calendar.suggest_time`         |
| **Confirm**    | Executes after explicit confirmation.   | `project.create`, `file.write`, `email.send`   |
| **Autonomous** | Executes without confirmation (earned). | `project.update` (after N confirmations)       |

**Tier assignment:**

- Default tier is declared per tool in `config/permissions.yaml`.
- **Progressive autonomy:** after `N` successful confirmations of a tool by the user, LIMB _proposes_ upgrading the tier. The user must accept — LIMB never self-upgrades.
- **Downgrade:** a failed or reversed action downgrades the tool's tier.

### 6.5 Confirmation Flow

```
PlanStep (tier=confirm)
        │
        ▼
Orchestrator emits ConfirmationRequest
        │
        ├──► UI renders confirmation card
        └──► Chat replies: "I need confirmation to <action>. Proceed?"
                │
                ▼
        User responds (yes/no/edit)
                │
                ▼
        POST /confirmations/{id} {approve: bool}
                │
                ▼
        Resume or cancel plan
```

Pending confirmations are **session-scoped**, **timeout after 5 minutes**, and **logged** whether approved or denied.

### 6.6 Plan Reversibility

When `reversible=true`, the tool returns an **undo token** in its result. The orchestrator stores undo tokens in working memory; a user can say "undo that" within the session to reverse the most recent reversible action.

---

## 7. Application and Device Integrations

### 7.1 Integration Categories

| Category          | Examples                           | Transport            |
| ----------------- | ---------------------------------- | -------------------- |
| **Productivity**  | Calendar, email, task managers     | REST APIs, OAuth 2.0 |
| **Communication** | Slack, Discord, SMS                | Webhooks + REST      |
| **Storage**       | Local filesystem, S3, Google Drive | Native APIs          |
| **Smart Home**    | Home Assistant, Matter             | Local REST / MQTT    |
| **Development**   | Git, GitHub, CI systems            | REST + webhooks      |
| **System**        | Shell, process control, metrics    | Local IPC            |

### 7.2 Integration Adapter Contract

Every integration implements:

```python
class Integration(Protocol):
    name: str
    category: str
    async def authenticate(self, credentials: dict) -> AuthResult: ...
    async def health(self) -> HealthStatus: ...
    async def tools(self) -> list[ToolSpec]: ...
    async def on_webhook(self, payload: dict) -> Event: ...
```

Integrations are **plugins** — loaded from `limb/integrations/` at boot, enabled/disabled via config.

### 7.3 Event-Driven Integration

External systems push events into LIMB via webhooks or polls:

```
External System ──► Webhook ──► API Gateway ──► Event Bus
                                                     │
                                                     ▼
                                              Orchestrator.on_event()
                                                     │
                                                     ▼
                                         (Proactive behavior, if enabled)
```

**Proactive triggers** (opt-in per integration):

- Calendar event in 15 minutes → "Your meeting with X starts soon."
- CI build failure → "The Apollo build failed on main."
- Smart home motion after hours → "Motion detected in the study."

Proactive messages are **rate-limited** (default: max 3/hour) and **suppressible** ("quiet mode").

### 7.4 Device Integration

**Local device capabilities:**

- **Desktop:** screen capture, clipboard, notifications, file system.
- **Mobile (future):** location, camera, push notifications.
- **Smart home:** via Home Assistant bridge.

**Device pairing:** a device registers with LIMB via a pairing token; the token scopes which capabilities the device exposes. Revocation is immediate.

---

## 8. Security, Permissions, and Human Oversight

### 8.1 Threat Model

| Threat                                                            | Mitigation                                                                                 |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Prompt injection** via untrusted content (web pages, documents) | Content is tagged `untrusted`; tools that act on untrusted content require `confirm` tier. |
| **Tool abuse** (LLM invokes destructive tool)                     | PermissionGate + confirmation + audit.                                                     |
| **Credential leakage** (API keys in prompts/logs)                 | Secrets are injected at the adapter layer; logs redact known secret patterns.              |
| **Data exfiltration** (LIMB sends user data externally)           | Network egress is allowlisted per integration; unknown destinations require confirmation.  |
| **Memory poisoning** (malicious facts inserted)                   | Facts carry `source_episode`; low-confidence facts require user confirmation to promote.   |
| **Unauthorized device access**                                    | Pairing tokens, revocation, per-device capability scopes.                                  |
| **Model provider compromise**                                     | Local-first default; cloud providers are opt-in and configurable per modality.             |

### 8.2 Permission Model

Permissions are enforced at **three layers**:

1. **Tool tier** (declared in `ToolSpec`) — the baseline.
2. **Policy file** (`config/permissions.yaml`) — per-tool overrides.
3. **Session context** — user can temporarily elevate or restrict tiers for a session.

**Effective tier** = `min(tool tier, policy tier, session tier)` — the most restrictive wins.

### 8.3 Human Oversight Mechanisms

| Mechanism             | Description                                                                |
| --------------------- | -------------------------------------------------------------------------- |
| **Confirmation**      | Explicit yes/no for `confirm`-tier actions.                                |
| **Dry run**           | `--dry-run` flag simulates a plan and shows what _would_ happen.           |
| **Audit log**         | Append-only record of every mutation, viewable in UI and via `limb audit`. |
| **Undo**              | Session-scoped reversal of reversible actions.                             |
| **Kill switch**       | `limb stop` halts all in-flight plans and disables autonomous tools.       |
| **Quiet mode**        | Suppresses proactive messages.                                             |
| **Memory inspection** | UI shows every episode and fact; user can delete individually.             |
| **Export/forget**     | Full data export and per-item deletion.                                    |

### 8.4 Audit Log Schema

```
id · timestamp · actor · action · target · args_hash · result_hash
   · tier · confirmed_by · session_id · reversible · undo_token
```

The audit log is **append-only** (no update/delete operations exposed). Retention is configurable (default: 1 year).

### 8.5 Privacy Controls

- **Capture consent:** vision and audio capture require explicit per-session enablement.
- **Persistence consent:** screen captures are never persisted unless attached to an entity.
- **Redaction:** PII patterns (emails, phone numbers, credit cards) are redacted from logs by default.
- **Local-only mode:** disables all cloud providers; runs entirely on local models.

---

## 9. Extensibility and Future Capabilities

### 9.1 Extension Points

| Extension Point        | Mechanism                                   | Example                            |
| ---------------------- | ------------------------------------------- | ---------------------------------- |
| **Tools**              | Register a `ToolSpec`                       | Add `jira.create_issue`            |
| **Integrations**       | Implement `Integration` protocol            | Add Notion integration             |
| **LLM providers**      | Implement `LLMProvider` adapter             | Add Gemini adapter                 |
| **Memory backends**    | Implement `VectorStore` / `RelationalStore` | Swap Qdrant for pgvector           |
| **Perception modules** | Implement `PerceptionModule`                | Add gesture recognition            |
| **Personas**           | New `persona.yaml`                          | "Professional" vs "Casual" persona |
| **Routines**           | Define via UI or YAML                       | "Weekly review" routine            |

### 9.2 Plugin Architecture

Plugins live in `limb/plugins/<name>/` and declare a `plugin.toml`:

```toml
name = "notion"
version = "0.1.0"
category = "integration"
entrypoint = "notion.plugin:NotionIntegration"
requires = ["limb>=1.0"]
permissions = ["network:api.notion.com"]
```

Plugins are **sandboxed** (no direct filesystem access outside their data dir), **signed** (optional, for distribution), and **revocable**.

### 9.3 Roadmap Capabilities

| Capability                 | Description                                     | Horizon |
| -------------------------- | ----------------------------------------------- | ------- |
| **Multi-user support**     | Households with per-user memory and permissions | v1.1    |
| **Mobile companion**       | iOS/Android app with push + voice               | v1.2    |
| **Local model parity**     | Fully offline operation with local LLMs         | v1.2    |
| **Collaborative routines** | Routines that involve multiple users            | v1.3    |
| **Agent-to-agent**         | LIMB instances coordinate on shared goals       | v2.0    |
| **Embodied control**       | Robotics integration (arm, mobile base)         | v2.0    |
| **Federated memory**       | Encrypted memory sync across devices            | v2.1    |

### 9.4 Extensibility Design Constraints

- **No core modifications for extensions** — plugins use the same tool/integration contracts as built-ins.
- **Backward compatibility** — schema changes follow semantic versioning; migrations are provided.
- **Graceful degradation** — a failed plugin never crashes the core loop; it is disabled with a logged error.

### 9.5 Research Directions

- **Continual learning** — fine-tuning persona and routines from interaction history (with user consent).
- **Causal memory** — tracking cause-effect chains across episodes, not just similarity.
- **Uncertainty calibration** — explicit confidence on answers, with abstention when below threshold.
- **Multi-agent deliberation** — internal debate between specialized sub-agents for complex plans.

---

## 10. Appendices

### 10.1 Glossary

| Term              | Definition                                                                              |
| ----------------- | --------------------------------------------------------------------------------------- |
| **Episode**       | A single interaction turn or event, persisted as the unit of memory.                    |
| **Fact**          | A stable semantic assertion about the user or environment.                              |
| **Routine**       | A stored tool chain triggered by phrase or schedule.                                    |
| **Tool**          | A registered capability with a schema and permission tier.                              |
| **Plan**          | An ordered DAG of `PlanStep`s produced by the reasoning engine.                         |
| **Fusion**        | The process of combining multiple modalities into one context.                          |
| **Reflection**    | The background process that compresses episodes into facts and routines.                |
| **Autonomy tier** | The permission level governing a tool's execution (observe/suggest/confirm/autonomous). |

### 10.2 Component Reference

| Component        | Path                                 | Responsibility         |
| ---------------- | ------------------------------------ | ---------------------- |
| Orchestrator     | `limb/i_integration/orchestrator.py` | Central message router |
| PermissionGate   | `limb/i_integration/permissions.py`  | Tier enforcement       |
| LLMAdapter       | `limb/l_language/llm_core.py`        | Reasoning facade       |
| IntentRouter     | `limb/l_language/intent_router.py`   | Message classification |
| WorkingMemory    | `limb/b_brain/working_memory.py`     | Session context        |
| EpisodicMemory   | `limb/b_brain/episodic_memory.py`    | Vector episode store   |
| SemanticMemory   | `limb/b_brain/semantic_memory.py`    | Facts store            |
| ProceduralMemory | `limb/b_brain/procedural_memory.py`  | Routines store         |
| Reflection       | `limb/b_brain/reflection.py`         | Memory compression     |
| FusionLayer      | `limb/m_multimodal/fusion.py`        | Modality combination   |
| ToolRegistry     | `limb/l_language/tool_calling.py`    | Tool discovery         |

### 10.3 Configuration Reference

| File                      | Purpose                                       |
| ------------------------- | --------------------------------------------- |
| `config/settings.py`      | Runtime settings (models, endpoints, budgets) |
| `config/persona.yaml`     | Voice, tone, address style                    |
| `config/permissions.yaml` | Per-tool autonomy tiers                       |

### 10.4 Document History

| Version | Date       | Changes               |
| ------- | ---------- | --------------------- |
| 1.0.0   | 2026-12-28 | Initial specification |

---

_End of Document_

```

---

## 📌 Notes on Using This File

- **Save path:** `docs/LIMB_ARCHITECTURE_SPECIFICATION.md`
- **Commit message suggestion:** `docs: add LIMB architecture specification v1.0.0`
- **This doc is the "contract"** — when Phase 0–8 implementation decisions conflict with it, either the code or this doc must change, and that change should be a PR with rationale.
- The **Table of Contents** uses anchor links that GitHub/GitLab render automatically — no build step needed.
- Section §3 (Cognitive Architecture), §6 (Tool Orchestration), and §8 (Security) are the **most load-bearing** for the build — reference them heavily during Phases 1–3.

Want me to follow this up with **`docs/LIMB_BUILD_GUIDE.md`**
```
