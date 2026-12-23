
# Day 01 — LLM APIs, Streaming & Structured Outputs

## Goal
Move beyond chat completions to reliable, strongly-typed, streaming LLM calls in Python.

## Timebox
- **Read:** 1 hr
- **Build:** 2–2.5 hrs
- **Reflect:** 15 min

## Read (In Order)
1. **Primary:** *AI Engineering* (Chip Huyen) — Skim Ch. 1–2 (focus on sampling, structured output, and inference tradeoffs).
2. **Docs:** [OpenAI Structured Outputs Guide](https://platform.openai.com/docs/guides/structured-outputs).

## Key Concepts
- Messages format (`system`, `developer`, `user`, `assistant`, `tool`)
- Streaming via Server-Sent Events (SSE) & Time-To-First-Token (TTFT)
- JSON Schema / Pydantic structured outputs vs fragile regex parsing
- Token accounting (`prompt_tokens`, `completion_tokens`, cached tokens)
- Async calls (`asyncio`), timeouts, and exponential backoff retries

## Hands-On Build
Create a clean Python module (`llm_client.py`) that:
- [X ] Calls an LLM asynchronously with streaming output printed token-by-token
- [ X] Extracts structured data into a Pydantic model (e.g., `IncidentReport(severity, component, summary, root_cause_hypothesis)`)
- [ X] Logs input tokens, output tokens, latency (ms), and estimated cost per request
- [ X] Retries cleanly on transient 429 / 5xx errors

## Don't Do
- Don't wrap everything in LangChain yet—use the raw provider SDK (`openai` / `anthropic` / `httpx`) so you see the exact wire protocol.