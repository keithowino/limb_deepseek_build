## L.I.M.B. — Concrete Python Project Structure

A production-lean, runnable layout. Uses async Python 3.11+, Pydantic for schemas, LangGraph (or plain asyncio) for orchestration, and pluggable adapters so you can swap models.

### 📁 Directory Tree

```text
limb/
├── pyproject.toml                  # deps, tool config (ruff, mypy, pytest)
├── README.md
├── .env.example                    # API keys, model names, paths
├── docker-compose.yml              # redis, qdrant, optional ollama
│
├── config/
│   ├── settings.py                 # Pydantic Settings (env-driven)
│   ├── persona.yaml                # voice, tone, name, autonomy defaults
│   └── permissions.yaml            # autonomy tiers per action class
│
├── limb/                           # main package
│   ├── __init__.py
│   ├── main.py                     # entrypoint: boot orchestrator + CLI/daemon
│   │
│   ├── l_language/                 # ── L: Language Layer ──
│   │   ├── __init__.py
│   │   ├── stt.py                  # WhisperAdapter
│   │   ├── tts.py                  # TTSAdapter (ElevenLabs/OpenAI)
│   │   ├── intent_router.py        # classify intent → route
│   │   ├── llm_core.py             # LLMAdapter (OpenAI/Anthropic/Ollama)
│   │   ├── tool_calling.py         # function-calling registry
│   │   └── prompts/
│   │       ├── system.jinja2
│   │       └── tools.jinja2
│   │
│   ├── i_integration/              # ── I: Integration Bus ──
│   │   ├── __init__.py
│   │   ├── orchestrator.py         # central message router
│   │   ├── event_bus.py            # Redis/MQTT pub-sub wrapper
│   │   ├── api_gateway.py          # external service clients
│   │   ├── permissions.py          # autonomy tier enforcement
│   │   └── safety.py               # guardrails, confirmations
│   │
│   ├── m_multimodal/               # ── M: Multimodal Perception ──
│   │   ├── __init__.py
│   │   ├── vision.py               # screen capture, VLM, OCR
│   │   ├── audio.py                # wake word, sound events
│   │   ├── sensors.py              # system metrics, smart home
│   │   ├── parser.py               # PDF/email/spreadsheet → context
│   │   └── fusion.py               # combine modalities → context
│   │
│   ├── b_brain/                    # ── B: Brain State ──
│   │   ├── __init__.py
│   │   ├── working_memory.py       # short-term context
│   │   ├── episodic_memory.py      # vector DB (Qdrant/Chroma)
│   │   ├── semantic_memory.py      # knowledge graph + facts
│   │   ├── procedural_memory.py    # learned routines/tool chains
│   │   ├── reflection.py           # summarization + pruning loop
│   │   └── persona.py              # affect/tone state
│   │
│   ├── schemas/                    # shared Pydantic models
│   │   ├── __init__.py
│   │   ├── messages.py             # UserMessage, AssistantMessage, Event
│   │   ├── memory.py               # Episode, Fact, Routine
│   │   ├── tools.py                # ToolSpec, ToolResult
│   │   └── perception.py           # Frame, Transcript, SensorReading
│   │
│   ├── adapters/                   # external integrations (thin clients)
│   │   ├── __init__.py
│   │   ├── llm/                    # openai.py, anthropic.py, ollama.py
│   │   ├── vector/                 # qdrant.py, chroma.py
│   │   ├── stt/                    # whisper.py, deepgram.py
│   │   └── tts/                    # elevenlabs.py, openai_tts.py
│   │
│   └── utils/
│       ├── logging.py              # structured JSON logs
│       ├── timing.py               # async timers, retries
│       └── ids.py                  # ULID/UUID helpers
│
├── tests/
│   ├── conftest.py                 # fixtures: fake LLM, in-memory DB
│   ├── unit/
│   │   ├── test_orchestrator.py
│   │   ├── test_memory.py
│   │   └── test_permissions.py
│   └── integration/
│       └── test_end_to_end.py      # text-in → text-out flow
│
└── scripts/
    ├── seed_memory.py              # load initial facts/preferences
    ├── ingest_docs.py              # bulk-parse documents into memory
    └── run_eval.py                 # persona/tool-use evals
```

### 🧩 Key Files — Concrete Code

`config/settings.py`

```py
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    # L — Language
    llm_provider: str = "openai"          # openai | anthropic | ollama
    llm_model: str = "gpt-4o"
    stt_provider: str = "whisper"
    tts_provider: str = "openai"
    tts_voice: str = "alloy"

    # I — Integration
    redis_url: str = "redis://localhost:6379"
    autonomy_default: str = "suggest"     # observe|suggest|confirm|autonomous

    # M — Multimodal
    enable_vision: bool = True
    enable_audio: bool = False
    wake_word: str = "limb"

    # B — Brain
    vector_db_url: str = "http://localhost:6333"
    vector_collection: str = "limb_episodes"
    embedding_model: str = "text-embedding-3-small"
    working_memory_tokens: int = 8000

settings = Settings()
```

`config/persona.yaml`

```yaml
name: LIMB
voice: alloy
tone: calm, precise, lightly witty
address_user_as: "sir" # or your name
autonomy:
  read_only: autonomous
  notifications: autonomous
  file_writes: confirm
  system_commands: confirm
  external_network: confirm
```

`limb/schemas/messages.py`

```py
from __future__ import annotations
from datetime import datetime
from enum import Enum
from pydantic import BaseModel, Field
from limb.utils.ids import new_id

class Role(str, Enum):
    USER = "user"
    ASSISTANT = "assistant"
    SYSTEM = "system"
    EVENT = "event"

class Modality(str, Enum):
    TEXT = "text"
    VOICE = "voice"
    IMAGE = "image"
    SCREEN = "screen"
    SENSOR = "sensor"

class Message(BaseModel):
    id: str = Field(default_factory=new_id)
    role: Role
    modality: Modality = Modality.TEXT
    content: str
    metadata: dict = Field(default_factory=dict)
    timestamp: datetime = Field(default_factory=datetime.utcnow)

class Event(BaseModel):
    topic: str                 # e.g. "vision.screen_captured"
    payload: dict
    timestamp: datetime = Field(default_factory=datetime.utcnow)
```

`limb/schemas/memory.py`

```py
from __future__ import annotations
from datetime import datetime
from pydantic import BaseModel, Field
from limb.utils.ids import new_id

class Episode(BaseModel):
    """One interaction turn or event worth remembering."""
    id: str = Field(default_factory=new_id)
    summary: str                       # short human-readable gist
    embedding: list[float] | None = None
    messages: list[str] = Field(default_factory=list)
    tags: list[str] = Field(default_factory=list)
    importance: float = 0.5            # 0..1, set by reflection
    created_at: datetime = Field(default_factory=datetime.utcnow)

class Fact(BaseModel):
    """Semantic memory: a stable truth about the user/env."""
    id: str = Field(default_factory=new_id)
    subject: str                       # "user"
    predicate: str                     # "prefers"
    object: str                        # "dark mode"
    confidence: float = 0.9
    source_episode: str | None = None
    updated_at: datetime = Field(default_factory=datetime.utcnow)

class Routine(BaseModel):
    """Procedural memory: a reusable tool chain."""
    id: str = Field(default_factory=new_id)
    name: str                          # "morning_briefing"
    trigger_phrases: list[str]
    steps: list[dict]                  # [{"tool": "calendar.list", "args": {...}}]
    enabled: bool = True
```

`limb/i_integration/orchestrator.py`

```py
from __future__ import annotations
import asyncio
from limb.schemas.messages import Message, Role, Modality, Event
from limb.l_language.llm_core import LLMAdapter
from limb.l_language.intent_router import IntentRouter
from limb.b_brain.working_memory import WorkingMemory
from limb.b_brain.episodic_memory import EpisodicMemory
from limb.i_integration.permissions import PermissionGate
from limb.utils.logging import get_logger

log = get_logger(__name__)

class Orchestrator:
    """Central router: L → B → I → M loop."""

    def __init__(
        self,
        llm: LLMAdapter,
        router: IntentRouter,
        working: WorkingMemory,
        episodic: EpisodicMemory,
        permissions: PermissionGate,
    ):
        self.llm = llm
        self.router = router
        self.working = working
        self.episodic = episodic
        self.permissions = permissions

    async def handle(self, msg: Message) -> Message:
        log.info("orchestrator.handle", role=msg.role, modality=msg.modality)

        # 1. Route intent (may pull in multimodal context)
        intent = await self.router.classify(msg)

        # 2. Retrieve relevant memory
        recalled = await self.episodic.search(msg.content, k=5)

        # 3. Build context for LLM
        context = self.working.render(
            current=msg,
            recalled=recalled,
            intent=intent,
        )

        # 4. Plan + act (tool calls go through permission gate)
        plan = await self.llm.plan(context)
        for step in plan.steps:
            if not self.permissions.allow(step.tool, step.args):
                return Message(
                    role=Role.ASSISTANT,
                    content=f"I need confirmation to run `{step.tool}`. Proceed?",
                    metadata={"pending_step": step.model_dump()},
                )
            result = await self.llm.execute(step)
            self.working.append_tool_result(step, result)

        # 5. Final answer
        answer = await self.llm.respond(self.working.context())

        # 6. Persist episode (async, non-blocking)
        asyncio.create_task(self.episodic.store(msg, answer))

        return answer

    async def on_event(self, event: Event) -> None:
        """Reactive path: sensors/vision push events into the same loop."""
        msg = Message(
            role=Role.EVENT,
            modality=Modality.SENSOR,
            content=event.topic,
            metadata=event.payload,
        )
        await self.handle(msg)
```

`limb/i_integration/permissions.py`

```py
from __future__ import annotations
from enum import Enum
import yaml
from limb.config.settings import settings

class Tier(str, Enum):
    OBSERVE = "observe"
    SUGGEST = "suggest"
    CONFIRM = "confirm"
    AUTONOMOUS = "autonomous"

TIER_ORDER = [Tier.OBSERVE, Tier.SUGGEST, Tier.CONFIRM, Tier.AUTONOMOUS]

class PermissionGate:
    def __init__(self, policy_path: str = "config/permissions.yaml"):
        with open(policy_path) as f:
            self.policy: dict[str, str] = yaml.safe_load(f)["actions"]

    def _tier_for(self, tool: str) -> Tier:
        # longest-prefix match, e.g. "file.write" → "confirm"
        for prefix, tier in sorted(self.policy.items(), key=lambda kv: -len(kv[0])):
            if tool.startswith(prefix):
                return Tier(tier)
        return Tier(settings.autonomy_default)

    def allow(self, tool: str, args: dict) -> bool:
        tier = self._tier_for(tool)
        if tier in (Tier.OBSERVE, Tier.SUGGEST, Tier.AUTONOMOUS):
            return True
        return False  # CONFIRM → orchestrator asks user
```

`limb/b_brain/working_memory.py`

```py
from __future__ import annotations
from collections import deque
from limb.schemas.messages import Message

class WorkingMemory:
    """Short-term context window with token budget."""

    def __init__(self, max_tokens: int = 8000):
        self.max_tokens = max_tokens
        self.turns: deque[Message] = deque()
        self.tool_results: list[dict] = []

    def append(self, msg: Message) -> None:
        self.turns.append(msg)
        self._trim()

    def append_tool_result(self, step, result) -> None:
        self.tool_results.append({"step": step.model_dump(), "result": result})

    def render(self, current: Message, recalled: list, intent) -> str:
        parts = [f"[intent] {intent.label}"]
        if recalled:
            parts.append("[recalled] " + " | ".join(r.summary for r in recalled))
        parts.append("[current] " + current.content)
        return "\n".join(parts)

    def context(self) -> str:
        return "\n".join(m.content for m in self.turns)

    def _trim(self) -> None:
        # crude token estimate: ~4 chars/token
        while sum(len(m.content) for m in self.turns) // 4 > self.max_tokens:
            self.turns.popleft()
```

`limb/b_brain/episodic_memory.py`

```py
from __future__ import annotations
from limb.schemas.memory import Episode
from limb.schemas.messages import Message
from limb.adapters.vector.qdrant import QdrantAdapter
from limb.adapters.llm.openai import OpenAIEmbedder

class EpisodicMemory:
    def __init__(self, vector: QdrantAdapter, embedder: OpenAIEmbedder):
        self.vector = vector
        self.embedder = embedder

    async def store(self, user_msg: Message, answer: Message) -> Episode:
        summary = f"U: {user_msg.content[:200]} | A: {answer.content[:200]}"
        emb = await self.embedder.embed(summary)
        ep = Episode(summary=summary, embedding=emb, messages=[user_msg.content, answer.content])
        await self.vector.upsert(ep)
        return ep

    async def search(self, query: str, k: int = 5) -> list[Episode]:
        emb = await self.embedder.embed(query)
        return await self.vector.search(emb, k=k)
```

`limb/l_language/llm_core.py`

```py
from __future__ import annotations
from dataclasses import dataclass
from limb.schemas.tools import ToolSpec
from limb.adapters.llm.openai import OpenAIClient

@dataclass
class PlanStep:
    tool: str
    args: dict

@dataclass
class Plan:
    steps: list[PlanStep]

class LLMAdapter:
    """Thin facade over provider adapters; exposes plan/execute/respond."""

    def __init__(self, client: OpenAIClient, tools: list[ToolSpec]):
        self.client = client
        self.tools = tools

    async def plan(self, context: str) -> Plan:
        raw = await self.client.chat(
            system="You are LIMB. Return a JSON plan of tool steps.",
            user=context,
            tools=[t.schema() for t in self.tools],
            response_format="json",
        )
        return Plan(steps=[PlanStep(**s) for s in raw.get("steps", [])])

    async def execute(self, step: PlanStep):
        tool = next(t for t in self.tools if t.name == step.tool)
        return await tool.handler(**step.args)

    async def respond(self, context: str) -> "Message":
        text = await self.client.chat(system="Answer concisely as LIMB.", user=context)
        from limb.schemas.messages import Message, Role
        return Message(role=Role.ASSISTANT, content=text)
```

`limb/main.py`

```py
from __future__ import annotations
import asyncio
from limb.config.settings import settings
from limb.l_language.llm_core import LLMAdapter
from limb.l_language.intent_router import IntentRouter
from limb.b_brain.working_memory import WorkingMemory
from limb.b_brain.episodic_memory import EpisodicMemory
from limb.i_integration.orchestrator import Orchestrator
from limb.i_integration.permissions import PermissionGate
from limb.adapters.llm.openai import OpenAIClient
from limb.adapters.vector.qdrant import QdrantAdapter
from limb.adapters.llm.openai import OpenAIEmbedder
from limb.schemas.messages import Message, Role
from limb.l_language.tts import TTSAdapter
from limb.l_language.stt import STTAdapter

async def boot() -> Orchestrator:
    llm_client = OpenAIClient(model=settings.llm_model)
    embedder = OpenAIEmbedder(model=settings.embedding_model)
    vector = QdrantAdapter(url=settings.vector_db_url, collection=settings.vector_collection)

    orch = Orchestrator(
        llm=LLMAdapter(llm_client, tools=[]),      # register tools below
        router=IntentRouter(llm_client),
        working=WorkingMemory(settings.working_memory_tokens),
        episodic=EpisodicMemory(vector, embedder),
        permissions=PermissionGate("config/permissions.yaml"),
    )
    return orch

async def repl(orch: Orchestrator) -> None:
    tts = TTSAdapter(voice=settings.tts_voice)
    while True:
        text = input("you> ").strip()
        if text in {"exit", "quit"}:
            break
        msg = Message(role=Role.USER, content=text)
        answer = await orch.handle(msg)
        print(f"limb> {answer.content}")
        await tts.speak(answer.content)

if __name__ == "__main__":
    asyncio.run(repl(asyncio.run(boot())))
```

`config/permissions.yaml`

```yaml
actions:
  # read-only → fully autonomous
  calendar.read: autonomous
  email.read: autonomous
  web.search: autonomous
  screen.capture: autonomous
  system.metrics: autonomous

  # side effects → require confirmation
  calendar.write: confirm
  email.send: confirm
  file.write: confirm
  system.command: confirm
  external.network: confirm
```

### 🔌 Adapter Pattern (why this layout works)

Every external dependency sits behind a thin adapter in limb/adapters/:

```text
limb/adapters/llm/openai.py      → class OpenAIClient(LLMProvider)
limb/adapters/llm/ollama.py      → class OllamaClient(LLMProvider)
limb/adapters/vector/qdrant.py   → class QdrantAdapter(VectorStore)
limb/adapters/stt/whisper.py     → class WhisperAdapter(STTProvider)
```

Swap providers by changing one line in settings.py — no module code changes. This is the same trick JARVIS "feels" like: the interface is stable, the implementation is interchangeable.

### 🧪 Testing Strategy

- tests/conftest.py provides FakeLLM (returns canned plans) and InMemoryVector (dict-based) so unit tests run offline.
- **Unit tests** target each module in isolation (test_memory.py → store/search round-trip).
- **Integration test** runs Orchestrator.handle() end-to-end with fakes: text in → text out.
- scripts/run_eval.py runs persona/tool-use evals against a golden set of prompts.

### 🚀 Run It

```bash
# 1. infra
docker compose up -d          # redis + qdrant (+ optional ollama)

# 2. env
cp .env.example .env          # add OPENAI_API_KEY etc.

# 3. install
pip install -e ".[dev]"

# 4. talk to it
python -m limb.main
```

### 📈 Suggested Build Milestones (mapped to this tree)

| Milestone           | Modules to implement                                         | Outcome                            |
| ------------------- | ------------------------------------------------------------ | ---------------------------------- |
| M1 — Talking brain  | `l_language/\*`, `b_brain/working_memory.py`,                | Text REPL with persona             |
|                     | `main.py`                                                    |                                    |
| M2 — Memory         | `b_brain/episodic_memory.py`, `adapters/vector/\*`           | Remembers past turns               |
| M3 — Tools + safety | `l_language/tool_calling.py`, `i_integration/permissions.py` | Can act, with confirmations        |
| M4 — Voice          | stt.py, tts.py, audio.py                                     | Wake-word + spoken replies         |
| M5 — Senses         | m_multimodal/vision.py,                                      | fusion.py Screen-aware answers     |
| M6 — Autonomy       | reflection.py, procedural_memory.py                          | Learns routines, compresses memory |
