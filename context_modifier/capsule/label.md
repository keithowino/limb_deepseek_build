# System Specification

## L.I.M.B. = Language-Integrated Multimodal Brain

Personal AI operating system built around a language-first, multimodal architecture.

**Language-Integrated:** language is not just one input channel — it's the unifying substrate that ties vision, audio, and action together (NLP interface).

**Multimodal:** perceives and responds across text, voice, image, and sensor data.

**Brain:** a persistent, stateful reasoning core — not a stateless chatbot.

## Module Breakdown (each letter = a subsystem)

### L — Language Layer (the interface & reasoning substrate)

|       Component        |                                Function                                 |
| :--------------------: | :---------------------------------------------------------------------: |
|  Speech-to-Text (STT)  |              Whisper-class model for real-time voice input              |
|  Text-to-Speech (TTS)  | Neural voice (edge-tts/ElevenLabs/OpenAI TTS) with a consistent persona |
|  NLU / Intent Router   | Parses commands, questions, and casual chat; routes to the right module |
| LLM Reasoning Core The |        "brain" — planning, tool use, memory retrieval, dialogue         |
| Tool-Calling Interface |    Structured function-calling so the LLM can invoke system actions     |

### I — Integration Bus (the glue between modules)

|         Component         |                                     Function                                     |
| :-----------------------: | :------------------------------------------------------------------------------: |
|       Orchestrator        |         Routes messages between L, M, and B; manages state and sessions          |
|         Event Bus         |  Pub/sub messaging (e.g., Redis/MQTT) so modules react to events asynchronously  |
|        API Gateway        | Unified endpoint for external services (calendar, email, smart home, web search) |
| Permission & Safety Layer |    Guardrails: what LIMB is allowed to do autonomously vs. needs confirmation    |

### M — Multimodal Perception (the senses)

|        Component        |                                             Function                                              |
| :---------------------: | :-----------------------------------------------------------------------------------------------: |
|      Vision Module      |         Camera/screen capture → image understanding (VLM), OCR, object/scene recognition          |
|      Audio Module       |                       Wake-word detection, sound classification, speaker ID                       |
| Sensor/Telemetry Module |                     System metrics, location, device state, smart-home feeds                      |
|  Document/Data Parser   |                   PDFs, emails, spreadsheets → structured context for the LLM?                    |
|      Fusion Layer       | Combines modalities into a single context window (e.g., "what's on my screen + what I just said") |

### B — Brain State (memory & cognition)

|       Component        |                                       Function                                        |
| :--------------------: | :-----------------------------------------------------------------------------------: |
|     Working Memory     |             Short-term context window — current conversation, active task             |
|    Episodic Memory     |    Vector DB (e.g., Chroma/Qdrant) of past interactions, searchable by similarity     |
|    Semantic Memory     |  Knowledge graph + embeddings of facts about you, your preferences, your environment  |
|   Procedural Memory    |    Learned routines/skills — "when I say X, do Y" (stored as reusable tool chains)    |
|    Reflection Loop     | Periodic summarization: compresses episodes into long-term facts, prunes stale memory |
| Persona & Affect State |           Tone, humor level, formality — keeps LIMB consistent and "alive"            |

## 🔄 How They Work Together (example flow)

You: "LIMB, what's this error on my screen?"

1. L — Wake word → STT transcribes → intent router classifies as "screen query"
2. M — Vision module captures screen → OCR + VLM reads the error
3. B — Retrieves relevant past context ("you were debugging the build script yesterday")
4. L — LLM synthesizes: explains the error + suggests a fix, referencing memory
5. I — Orchestrator logs the episode, updates working memory, optionally calls a tool (e.g., opens docs)
6. L — TTS speaks the answer in LIMB's voice

## 🧩 Architecture Diagram (text form)

```text
        ┌─────────────────────────────────────────┐
        │              L — LANGUAGE               │
        │  STT → Intent Router → LLM Core → TTS   │
        │              ↕ Tool-Calling             │
        └───────────────────┬─────────────────────┘
                            │
        ┌───────────────────▼─────────────────────┐
        │            I — INTEGRATION              │
        │  Orchestrator · Event Bus · API Gateway │
        │         Permission & Safety Layer       │
        └───────┬───────────────────────┬─────────┘
                │                       │
   ┌────────────▼──────────┐  ┌─────────▼─────────────┐
   │  M — MULTIMODAL       │  │   B — BRAIN STATE     │
   │  Vision · Audio       │  │  Working · Episodic   │
   │  Sensors · Parser     │  │  Semantic · Procedural│
   │  Fusion Layer         │  │  Reflection · Persona │
   └───────────────────────┘  └───────────────────────┘
```

## 🛠️ Suggested Tech Stack (practical build)

|      Layer      |                    Suggested Tools                    |
| :-------------: | :---------------------------------------------------: |
|    LLM core     |     GPT-4o / Claude / local Llama 3 (via Ollama)      |
|    STT / TTS    |           Whisper / OpenAI TTS / ElevenLabs           |
|     Vision      |    GPT-4o vision, LLaVA, or CLIP + OCR (Tesseract)    |
|     Vector      |                memory Qdrant or Chroma                |
| Knowledge graph |       Neo4j or lightweight SQLite + embeddings        |
|  Orchestration  |       LangGraph / custom async Python (asyncio)       |
|    Event bus    |                 Redis Pub/Sub or MQTT                 |
|    Wake word    |               Porcupine / openWakeWord                |
|   Guardrails    | Custom policy layer + human-in-the-loop confirmations |

## 🎭 Persona Notes (the "JARVIS feel")

- Voice: calm, slightly witty, British or neutral — consistent across TTS calls
- Address: calls you by name, anticipates needs ("Shall I open the logs?")
- Autonomy tiers: observe (read-only) → suggest → act with confirmation → act autonomously (only for low-risk, pre-approved routines)
- Transparency: always says what module it used and why (e.g., "I read your screen and checked yesterday's notes")

## 🚀 MVP Build Order (if you want to start small)

- L + B minimal — LLM + STT/TTS + vector memory (a talking assistant that remembers)
- I — add tool-calling + a simple orchestrator
- M (text/docs first) — add document parsing + web search
- M (vision/audio) — screen capture + wake word
- B (reflection + persona) — long-term memory compression + consistent voice
- I (safety) — autonomy tiers and confirmations
