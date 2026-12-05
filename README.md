# Privacy-Preserving Offline Natural Language Interface for OS Control (SLMs)

An offline, privacy-preserving interface that turns natural voice or text commands—even casual or indirect ones—into structured, safety-checked operating system actions using quantized Small Language Models (SLMs).

---

## How It Works

1. **Speak or Type Naturally:** You give a command via local speech or text without needing rigid syntax.
2. **Transcribe & Understand Intent:** Local speech-to-text transcribes your voice, and a quantized sub-4B SLM running offline (such as `Llama-3.2-3B` or `Qwen-2.5-Coder-3B` via `llama.cpp` or Ollama) maps your intent into a structured tool call.
3. **Enforce Schema:** Pydantic / JSON schema validation ensures the model outputs valid, predictable arguments rather than broken or hallucinated commands.
4. **Check Safety & Ask Permission:** A deterministic policy gatekeeper classifies the action by risk tier:
   - **Low / Medium Risk** (e.g., checking system stats, adjusting volume, launching an app): proceeds to execution.
   - **High / Destructive Risk** (e.g., deleting files, changing system settings): pauses and asks for **Human-in-the-Loop (HITL)** permission first.
5. **Execute on the OS:** Approved actions run locally through Python wrappers (`os`, `psutil`, `subprocess`).

---

## Suggested Repository Structure

```text
.
├── Overview.pdf              # Project overview, literature review, and Week 1 blueprint
├── README.md                 # Team guide, architecture summary, and workflow
├── src/
│   ├── slm_engine/           # Local GGUF / Ollama model runner & speech transcription
│   ├── schemas/              # Pydantic schemas for OS tool calls
│   ├── gatekeeper/           # Risk classification & HITL permission prompts
│   └── os_driver/            # Python OS functions (os, psutil, subprocess)
├── tests/
│   └── benchmark_50.py       # 50-command test suite (accuracy, latency, HITL rate)
├── docs/                     # Notes, safety rules, and defense materials
└── requirements.txt / pyproject.toml
