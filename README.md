# Hi, I am Marina 👋

AI/ML Engineer with 2+ years of experience building production LLM systems, RAG pipelines, fine-tuned SLMs, multi-agent orchestrators, and streaming anomaly detectors — with a strong engineering focus on **AI Evaluation & Cybersecurity in AI**.

- **Core Stack:** Python 3.11+ · PyTorch · LangGraph · MCP · FastAPI · Qdrant · Prometheus/Grafana · Docker · Git
- **Languages:** Russian (native), German (C1), English (B2)
- **Research Profile (ORCID):** https://orcid.org/0009-0002-9801-1834
- **Open to:** AI / MLOps & AI Evaluation / AI Security roles

## Flagship Architecture: Autonomous AIOps & LLM Infrastructure (5 Microservices)

```mermaid
flowchart LR
    S[5. Stream Detector<br/>9.8k ev/s EWMA] -->|Alerts| A[3. SRE Agent<br/>LangGraph + MCP]
    A -->|Triage| T[2. QLoRA Model<br/>Qwen2.5-3B]
    A -->|Docs| R[1. Hybrid RAG<br/>BM25 + Dense]
    T & R & A --> G[4. AI Gateway<br/>Cache + Singleflight]
```

| Repository | Role in Platform | Key Verified Metrics |
| :--- | :--- | :--- |
| [realtime-log-anomaly-stream](https://github.com/colliiiis/realtime-log-anomaly-stream) | Streaming ingestion & online ML detector | 5,036+ events/s, F1 1.000, 99.86% noise filter |
| [sre-autonomous-agent](https://github.com/colliiiis/sre-autonomous-agent) | LangGraph + MCP + HITL orchestrator | 100% routing (20 scenarios), 3-tier guardrails |
| [aiops-incident-triage](https://github.com/colliiiis/aiops-incident-triage) | Fine-tuned QLoRA model ([HF](https://huggingface.co/colliiiiins/qwen2.5-3b-aiops-triage-lora)) | 1.00 Macro-F1, 96.67% severity, PII redaction |
| [rag-eval-engine](https://github.com/colliiiis/rag-eval-engine) | Hybrid RAG & drift evaluation engine | BM25 + Qdrant RRF + Reranker, 0% hallucinations |
| [llm-gateway-serving](https://github.com/colliiiis/llm-gateway-serving) | OpenAI-compatible AI gateway & cache | 808.2 RPS, 99.0% hit/coalesced, 78.3x p95 speedup |

## AI Security & Responsible AI Hardening

- **Prompt Injection & Unicode Smuggling:** NFKC normalization, zero-width stripping, XML tag isolation, and compound SQL/CLI AST guardrails across all services.
- **Privacy & Data Governance:** Automated redaction of DB URIs, JWTs, AWS/API tokens, emails, and IPv4 addresses prior to model inference or caching.

## Other Applied & Research Projects

- **Kompas (TripMind AI):** AI travel planner & offline safety capsule — [Live App](https://travel-buddy-rus.lovable.app) · [Repo](https://github.com/colliiiis/Compass-travel-planner)
- **PEFT Papers Bilingual RAG:** RU/EN RAG over arXiv PEFT papers with rigorous evaluation — [Repo](https://github.com/colliiiis/peft-papers-rag)
- **Body Composition Calculator (C++ / Qt):** Desktop medical utility — [Repo](https://github.com/colliiiis/Lean-Body-Mass-Calculator-Qt-C-lean-body-mass-calculator)
