# AI Engineering Bootcamp (30 Days)

A practical, build-first 30-day bootcamp repository for transitioning into **Production AI Engineering & Architecture**.

Instead of disconnected toy scripts, this repository builds **one continuous, production-oriented system**—the **Nveal AI Debugging Agent**—across Days 1–16, then deepens into **Hugging Face, Fine-Tuning (LoRA/QLoRA/SFT/DPO/GRPO), Serving at Scale (`vLLM`), and Enterprise MCP Gateway design** across Days 17–30.

---

## Bootcamp Structure

This bootcamp is split into a completed prerequisite and two focused tracks:

| Track | Days | Pace | Goal |
| :--- | :--- | :--- | :--- |
| **Prerequisite** | Day 00 | Completed | LLM fundamentals (tokens, attention, transformers, sampling) |
| **Part 1 — Holiday Sprint** | Days 01–16 *(Dec 24 – Jan 10, incl. 2 buffer days)* | ~3–4 hrs/day | Ship the end-to-end **Nveal AI Debugging Agent** capstone |
| **Part 2 — Deepening Track** | Days 17–30 *(Post-Holiday)* | ~1.5–2 hrs/day | Open-weight models, fine-tuning, GPU/serving infra, and Enterprise MCP Gateway |

### Target System Architecture (Days 1–16)

```text
User Question: "Why did this user fail to complete checkout?"
                         │
                         ▼
                 LangGraph Agent
                ┌────────┴────────┐
                ▼                 ▼
           Nveal RAG          Nveal MCP
         (pgvector +     (Sessions, Network,
          reranking)        Console logs)
                └────────┬────────┘
                         ▼
                 Mini AI Gateway
         (OpenAI / Claude / Local Ollama)
                         │
                         ▼
        Observability (Langfuse) + Guardrails
```

In **Part 2 (Days 17–30)**, this foundation is extended with contextual RAG upgrades, fine-tuned small Qwen models benchmarked against frontier APIs, `vLLM` capacity/cost modeling, and a multi-server **Enterprise MCP Gateway** with RBAC and immutable audit logging.

---

## How to Use This Bootcamp

### 1. Daily Workflow
Each day follows a strict timebox so you spend most of your time shipping code rather than passively reading:

- **Holiday Sprint (Days 1–16) — ~3–4 hrs/day:**
  1. **Read (~45–60 min):** Read the assigned chapter/section from *AI Engineering* (Chip Huyen) and/or the single official doc link for that day.
  2. **Build (~2–3 hrs):** Implement that day's hands-on deliverable inside this repository, wiring it into the continuous Nveal system.
  3. **Verify & Reflect (~15 min):** Run your tests/evals/traces, commit your work (e.g., `day-03: build mini ai gateway`), and record takeaways in your companion Obsidian daily note.
- **Deepening Track (Days 17–30) — ~1.5–2 hrs/day:**
  1. **Read (~30–45 min):** Focused reference reading.
  2. **Build / Benchmark (~1–1.5 hrs):** Run the experiment, training script, or architecture prototype and log your metrics/cheat sheets.

### 2. Ground Rules
- **Max 2 sources per day:** Use *AI Engineering* (Chip Huyen) as the spine book and open official docs only for that day's topic. Avoid tutorial rabbit holes.
- **First principles before frameworks:** Build with raw provider SDKs (Day 1), a pure Python ReAct loop (Day 8), and raw MCP JSON-RPC (Day 10) before introducing higher-level layers.
- **Measure every upgrade:** Back RAG, agent, security, and fine-tuning changes with concrete evals (`Recall@5`, faithfulness, red-team pass rate, latency/cost tables, and Langfuse traces).
- **Deterministic security:** Never rely on system prompts alone—enforce PII redaction, tenant isolation, and RBAC in code/middleware.
- **Keep scope sharp:** Favor clean, minimal, runnable modules over bloated abstractions or unnecessary frontend UIs.

---

## Environment Setup

### Prerequisites
- **Python 3.10+** (virtual environment included locally at `.venv`)
- **Docker & Docker Compose** — required for PostgreSQL + `pgvector` (Day 4+) and local Langfuse observability (Day 13+)
- **Ollama** — required for local model fallback and quantization benchmarks (Day 3, Day 19)
- **GPU / Google Colab (T4 or better)** — recommended for 4-bit QLoRA and SFT training in Part 2 (Days 22–23)

### Local Setup

1. **Activate the virtual environment:**
   ```powershell
   # Windows (PowerShell)
   .\.venv\Scripts\Activate.ps1
   ```
   ```bash
   # macOS / Linux
   source .venv/bin/activate
   ```

2. **Configure environment variables:**
   Create a `.env` file in the repository root (never commit secrets):
   ```dotenv
   # Hosted LLM Providers (at least one required)
   OPENAI_API_KEY=...
   ANTHROPIC_API_KEY=...
   GEMINI_API_KEY=...

   # Local Ollama (Day 3+)
   OLLAMA_BASE_URL=http://localhost:11434

   # PostgreSQL + pgvector (Day 4+)
   DATABASE_URL=postgresql://postgres:postgres@localhost:5432/nveal_rag

   # Observability - Langfuse (Day 13+)
   LANGFUSE_PUBLIC_KEY=...
   LANGFUSE_SECRET_KEY=...
   LANGFUSE_HOST=http://localhost:3000
   ```

3. **Install dependencies incrementally** as each phase introduces new packages (e.g., `openai`/`anthropic`/`httpx`, `pydantic`, `fastapi`, `uvicorn`, `psycopg`/`pgvector`, `langgraph`, `mcp`, `langfuse`, and in Part 2: `transformers`, `datasets`, `peft`, `trl`, `bitsandbytes`).

---

## Planned Repository Layout

This repository starts clean and grows incrementally day by day into the following structure:

```text
Ai-bootcamp-30/
├── llm_client.py            # Day 01: Async streaming + Pydantic structured output client
├── prompts/                 # Day 02: Versioned prompt templates & token-budget ContextBuilder
├── ai-gateway/              # Day 03: FastAPI Mini AI Gateway
│   ├── providers/           #   OpenAI, Anthropic/Gemini, Ollama adapters
│   ├── routing/             #   Model router + retry/fallback policy
│   ├── tracking/            #   Token, cost & latency middleware
│   ├── main.py              #   /v1/chat and /v1/structured endpoints
│   └── tests/
├── nveal-rag/               # Days 04–07, 28: pgvector + Postgres FTS hybrid RAG & reranking
├── eval/                    # Days 06–07, 14, 25, 28: Golden datasets, eval scripts & reports
│   ├── golden.json          #   25-question RAG evaluation dataset (incl. abstention cases)
│   └── baseline_report.md   #   Eval scorecards & A/B comparisons
├── agent/                   # Days 08–09, 12–14: Raw agent -> LangGraph + memory + guardrails
├── nveal-mcp-server/        # Days 10–11: Read-only Nveal telemetry MCP server
├── mcp-gateway/             # Day 29: Enterprise MCP proxy (routing, RBAC policy, audit logs)
├── fine-tuning/             # Days 17–27: HF scripts, JSONL datasets, LoRA/QLoRA/SFT & vLLM math
├── docs/                    # Day 15+: ARCHITECTURE.md (ADR), VRAM sizing & SLO cheat sheets
├── docker-compose.yml       # Day 16: One-command local stack (Postgres/pgvector, Langfuse, services)
└── README.md
```

---

## 30-Day Curriculum & Progress Tracker

### Prerequisite
- [x] **Day 00** — LLM Fundamentals *(Tokens, Attention, Transformers, Sampling)*

### Part 1 — 16-Day Holiday Sprint (Dec 24 – Jan 10)

#### Phase 1 — LLM Engineering & Mini AI Gateway (Days 1–3)
| Day | Date | Topic | Key Deliverable |
| :--- | :--- | :--- | :--- |
| [ ] **Day 01** | Dec 24 | LLM APIs, Streaming & Structured Outputs | `llm_client.py` (async streaming, Pydantic schemas, token/cost logs, retries) |
| — | Dec 25 | *Holiday / Buffer Day* | — |
| [ ] **Day 02** | Dec 26 | Context Engineering & Prompting | `prompts/` versioned templates, `ContextBuilder`, zero-shot vs few-shot test |
| [ ] **Day 03** | Dec 27 | **Project: Mini AI Gateway** | `ai-gateway/` FastAPI service with hosted + Ollama fallback & JSON logging |

#### Phase 2 — Production RAG & Evaluation (Days 4–7)
| Day | Date | Topic | Key Deliverable |
| :--- | :--- | :--- | :--- |
| [ ] **Day 04** | Dec 28 | Embeddings & PostgreSQL `pgvector` | Cosine similarity from scratch, Docker `pgvector` schema (HNSW + JSONB), doc ingestion |
| [ ] **Day 05** | Dec 29 | Chunking, Hybrid Search & Reranking | Section-aware chunker, `pgvector` + Postgres FTS + RRF + reranker |
| [ ] **Day 06** | Dec 30 | RAG Evaluation & Golden Datasets | `eval/golden.json` (25 Qs), automated scorecard (Recall@5, Faithfulness), A/B test |
| [ ] **Day 07** | Dec 31 | **Project: Nveal RAG Service** | `/rag/query` endpoint with metadata filters, citations, latency breakdown & `baseline_report.md` |
| — | Jan 01 | *Holiday / Buffer Day* | — |

#### Phase 3 — Agents, LangGraph & MCP (Days 8–12)
| Day | Date | Topic | Key Deliverable |
| :--- | :--- | :--- | :--- |
| [ ] **Day 08** | Jan 02 | Agents from First Principles | `raw_agent.py` (~120 lines pure Python ReAct loop with 3 mock tools & error recovery) |
| [ ] **Day 09** | Jan 03 | LangGraph, Persistence & Human-in-the-Loop | Stateful debugging graph with SQLite/Postgres checkpointing & `interrupt` gate |
| [ ] **Day 10** | Jan 04 | MCP Architecture & Protocol Spec | Minimal 2-tool MCP server + JSON-RPC handshake inspection |
| [ ] **Day 11** | Jan 05 | **Project: Build Nveal MCP Server** | `nveal-mcp-server/` exposing session, timeline, network, console & user journey tools |
| [ ] **Day 12** | Jan 06 | Agent Memory & Multi-Tool Routing | LangGraph agent wired to Nveal RAG + Nveal MCP + episodic resolution memory |

#### Phase 4 — Production Readiness & Capstone (Days 13–16)
| Day | Date | Topic | Key Deliverable |
| :--- | :--- | :--- | :--- |
| [ ] **Day 13** | Jan 07 | Observability, Traces & Cost Tracking | Langfuse instrumentation across Gateway, RAG & Agent + bottleneck fix |
| [ ] **Day 14** | Jan 08 | AI Security, Prompt Injection & Guardrails | PII/secret redaction middleware, MCP tenant authz checks & 5 adversarial red-team tests |
| [ ] **Day 15** | Jan 09 | Enterprise AI Architecture & ADR | `docs/ARCHITECTURE.md` covering resilience, multi-tenancy, 10k-DAU cost control & evals |
| [ ] **Day 16** | Jan 10 | **Capstone: Ship Nveal AI Debugging Agent** | Full `docker compose up` stack, trace screenshots, eval report & polished walkthrough |

---

### Part 2 — 14-Day Deepening Track (Days 17–30)

#### Phase 5 — Hugging Face & Local Inference (Days 17–19)
| Day | Topic | Key Deliverable |
| :--- | :--- | :--- |
| [ ] **Day 17** | Hugging Face Hub, Models & Datasets | 4-model Hub comparison + streaming `datasets` inspection script |
| [ ] **Day 18** | Transformers Library Internals | `AutoTokenizer` chat templates + batched inference with padding/attention masks |
| [ ] **Day 19** | Local Inference, GGUF, Quantization & vLLM | Ollama `Q4_K_M` vs `Q8_0` benchmark + 7B–70B VRAM sizing cheat sheet |

#### Phase 6 — Fine-Tuning & Post-Training (Days 20–25)
| Day | Topic | Key Deliverable |
| :--- | :--- | :--- |
| [ ] **Day 20** | When to Fine-Tune vs RAG & Dataset Design | Curated 100-example JSONL dataset (`train.jsonl` 80 / `val.jsonl` 20) |
| [ ] **Day 21** | LoRA & PEFT Deep Dive | `peft.LoraConfig` parameter experiments (`r` & `target_modules`) |
| [ ] **Day 22** | QLoRA, NF4 & 4-bit Training | `BitsAndBytesConfig` 4-bit NF4 load + measured GPU VRAM usage |
| [ ] **Day 23** | **Project: SFT Fine-Tune a Small Qwen Model** | End-to-end `TRL` `SFTTrainer` + LoRA run on `Qwen2.5-0.5B/1.5B-Instruct` |
| [ ] **Day 24** | Alignment & Post-Training: RLHF, DPO & GRPO | 10 `(prompt, chosen, rejected)` preference pairs + 1-page method comparison |
| [ ] **Day 25** | Evaluating Fine-Tuned vs Prompted Models | Held-out `val.jsonl` benchmark (Base Qwen vs SFT Qwen vs Hosted Frontier) |

#### Phase 7 — Scale, Infra & Enterprise MCP Gateway (Days 26–30)
| Day | Topic | Key Deliverable |
| :--- | :--- | :--- |
| [ ] **Day 26** | GPU Memory Math, Precision & Distributed Training | Hand-calculated 7B VRAM breakdown (Full FP16, BF16 LoRA, QLoRA, FP16 inference) |
| [ ] **Day 27** | High-Throughput Serving with `vLLM` | Self-hosted `vLLM` vs API cost-crossover model + agent latency SLOs (TTFT/TPOT/p95) |
| [ ] **Day 28** | Advanced RAG (Contextual, Agentic & Graph RAG) | Contextual Retrieval added to ingestion + before/after Recall@5 comparison |
| [ ] **Day 29** | **Project: Enterprise MCP Gateway** | FastAPI MCP proxy with YAML RBAC policy & immutable tool-call audit log |
| [ ] **Day 30** | Final System Design Review & Portfolio Polish | Final portfolio README, benchmarks & 5 Principal-level architecture walkthroughs |

---

## Capstone Milestones ("Definition of Done")

### Day 16 — Holiday Sprint Ship Checklist
- Runs cleanly via `docker compose up` (or a single setup script).
- **Mini AI Gateway** with multi-provider routing, Ollama fallback, and structured token/cost logging.
- **Nveal RAG Service** with `pgvector` hybrid search, reranking, and inline citations (`[doc_id#section]`).
- **Nveal MCP Server** providing structured, read-only access to session timelines, network errors, console errors, and user journeys.
- **LangGraph Debugging Agent** combining RAG + MCP + persistent checkpointing + PII redaction.
- **Observability & Evals:** Langfuse trace waterfalls, 25-question RAG eval report, 5 adversarial security tests, and 5 end-to-end trajectory tests.
- **`docs/ARCHITECTURE.md`** ADR ready for system design review.

### Day 30 — Portfolio & Interview Readiness
- Updated end-to-end architecture diagram (AI Gateway + RAG + LangGraph + Enterprise MCP Gateway + Langfuse).
- Consolidated benchmark tables (RAG Recall/Faithfulness, red-team pass rate, SFT vs Prompted comparison, `vLLM` cost crossover).
- Confident 3-minute Principal-level walkthroughs on prompting vs RAG vs fine-tuning, production RAG reliability, multi-tenant Agent + MCP platforms, prompt-injection defense, and GPU/serving economics.

---

## Core Curated Resources

- **Primary Spine Book:** *AI Engineering* — Chip Huyen (Ch. 1–7, 9–10 mapped directly to bootcamp days)
- **Visual Internals:** *Hands-On Large Language Models* — Jay Alammar & Maarten Grootendorst (Ch. 8, 11–12)
- **Optional Reference:** *Build a Large Language Model (From Scratch)* — Sebastian Raschka
- **Key Docs:** OpenAI & Anthropic Engineering Guides, `pgvector`, Ragas / Promptfoo, LangGraph, Model Context Protocol (MCP) Spec & Python SDK, Langfuse & OpenTelemetry GenAI SemConv, OWASP Top 10 for LLM Applications, Hugging Face (`transformers`, `peft`, `trl`), and `vLLM`.
