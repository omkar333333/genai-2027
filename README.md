# genai-2027

[![Validate Notebooks](https://github.com/omkar333333/genai-2027/actions/workflows/validate-notebooks.yml/badge.svg)](https://github.com/omkar333333/genai-2027/actions/workflows/validate-notebooks.yml)
![Progress](https://img.shields.io/badge/Progress-8%2F24_Weeks_Complete-brightgreen)
![License](https://img.shields.io/badge/License-MIT-green)

6-month (**24-week**) **Generative AI Engineer Roadmap (2027)** — transparent, day-by-day Python notebooks, cheat sheets, and mini projects built from scratch.

> **Current Status:** **Weeks 1–8 completed** (**56 day-by-day notebooks** + revision notebook & cheat sheets, all runnable with Python 3.11+ standard library only). **Weeks 9–24 are planned** and clearly marked below.

---

## Visual 6-Month Roadmap

```mermaid
flowchart LR
    M1["Month 1 (Wks 1-4)\nPython & Engineering\nDONE"] --> M2["Month 2 (Wks 5-8)\nMath, Data, Prompting & RAG\nDONE (4/4)"]
    M2 --> M3["Month 3 (Wks 9-12)\nReal LLM APIs & Production RAG\nPLANNED"]
    M3 --> M4["Month 4 (Wks 13-16)\nFine-Tuning, LoRA & Evals\nPLANNED"]
    M4 --> M5["Month 5 (Wks 17-20)\nAgents, Tools & MCP\nPLANNED"]
    M5 --> M6["Month 6 (Wks 21-24)\nLLMOps, Deploy & Capstone\nPLANNED"]
```

---

## Complete 6-Month Progress Tracker

### Month 1 — Python & Software Engineering Foundations (Completed: 4/4)
| Week | Folder | Learning Outcomes | Status |
| :---: | :--- | :--- | :---: |
| **1** | [`week-01-python-basics/`](./week-01-python-basics) | Variables, types, operators, f-strings, conditionals, loops; built CLI calculator & number-guessing game | ✅ Done |
| **2** | [`week-02-data-structures-and-functions/`](./week-02-data-structures-and-functions) | Lists, tuples, sets, dicts, comprehensions, functions & scope; built chat history manager & keyword search | ✅ Done |
| **3** | [`week-03-files-errors-and-modules/`](./week-03-files-errors-and-modules) | File I/O, `pathlib`, JSON/JSONL/CSV, exceptions, backoff, stdlib, `venv`/`.env`; built chat logger & doc ingestion | ✅ Done |
| **4** | [`week-04-oop-testing-apis-and-async/`](./week-04-oop-testing-apis-and-async) | OOP, `@dataclass`, structured logging, `unittest`/`pytest`, REST APIs, `asyncio`; built async LLM wrapper & agent loop | ✅ Done |

### Month 2 — Math, Data, Prompting & RAG Foundations (Completed: 4/4)
| Week | Folder | Learning Outcomes | Status |
| :---: | :--- | :--- | :---: |
| **5** | [`week-05-math-vectors-and-embeddings/`](./week-05-math-vectors-and-embeddings) | Vectors, matrices, cosine similarity, TF-IDF, stable softmax & sampling; built `MiniVectorStore` & token sampler | ✅ Done |
| **6** | [`week-06-data-cleaning-and-eda/`](./week-06-data-cleaning-and-eda) | Tabular EDA, missing values, IQR outliers, joins, text/BPE, stratified splits; built eval dataset builder | ✅ Done |
| **7** | [`week-07-prompt-engineering-and-llm-patterns/`](./week-07-prompt-engineering-and-llm-patterns) | Context budgeting, few-shot/CoT, JSON validation, guardrails, streaming, caching; built Prompt A/B eval harness | ✅ Done |
| **8** | [`week-08-rag-architecture-and-evaluation/`](./week-08-rag-architecture-and-evaluation) | Simple, beginner-friendly pure-Python RAG: chunking with overlap, word match, TF-IDF, BM25, 4D vector cosine search, category pre-filter, Hybrid RRF, duplicate removal, prompt safety, citation check, `Hit@K`/`Recall@K`/`MRR`; built `SimpleRAG` pipeline (5 `assert` tests) | ✅ Done |

### Month 3 — Real LLM APIs, Vector DBs & Production RAG (Planned: 0/4)
| Week | Topic | Planned Outcome | Status |
| :---: | :--- | :--- | :---: |
| **9** | NumPy, Pandas & Real Embeddings | Migrate pure-Python math to NumPy/Pandas & `sentence-transformers` | ⏳ Planned |
| **10** | OpenAI / Gemini / Ollama SDKs | Live API clients with streaming, retries, structured outputs (`Pydantic`) | ⏳ Planned |
| **11** | Vector Databases & PDF Parsing | `pgvector` / `Qdrant` / `Chroma`, PDF/table chunking, reranking | ⏳ Planned |
| **12** | Month 3 Project: Fullstack RAG App | FastAPI backend + web UI + automated RAG evaluation | ⏳ Planned |

### Month 4 — Deep Learning, Fine-Tuning & Evaluation (Planned: 0/4)
| Week | Topic | Planned Outcome | Status |
| :---: | :--- | :--- | :---: |
| **13** | PyTorch & Neural Net Basics | Tensors, autograd, training loops, GPU workflows | ⏳ Planned |
| **14** | Transformer Architecture | Self-attention, positional encoding, decoder-only blocks | ⏳ Planned |
| **15** | Fine-Tuning & LoRA / QLoRA | Instruction datasets (`.jsonl`), PEFT/LoRA training & validation | ⏳ Planned |
| **16** | LLM Evaluation Frameworks | LLM-as-a-judge, faithfulness, hallucination & regression suites | ⏳ Planned |

### Month 5 — AI Agents, Tool Calling & MCP (Planned: 0/4)
| Week | Topic | Planned Outcome | Status |
| :---: | :--- | :--- | :---: |
| **17** | Tool Calling & ReAct Loops | Schema-validated tools, safe sandboxing, memory state | ⏳ Planned |
| **18** | Multi-Agent Workflows | Planner/worker patterns, human-in-the-loop approvals | ⏳ Planned |
| **19** | MCP (Model Context Protocol) | Build custom MCP servers connecting AI apps to real data/tools | ⏳ Planned |
| **20** | Month 5 Project: Research Agent | Multi-step cited research agent with trace logging | ⏳ Planned |

### Month 6 — LLMOps, Deployment & Final Capstone (Planned: 0/4)
| Week | Topic | Planned Outcome | Status |
| :---: | :--- | :--- | :---: |
| **21** | Serving, Latency & Cost | Caching, batching, model routing, quantization basics | ⏳ Planned |
| **22** | Observability & Security | OpenTelemetry/tracing, prompt injection defense, rate limiting | ⏳ Planned |
| **23** | Docker & Cloud Deployment | Containerized FastAPI service + CI/CD pipeline | ⏳ Planned |
| **24** | Final Capstone & Portfolio | End-to-end deployed GenAI product with live demo & eval report | ⏳ Planned |

---

## Automated Validation
A GitHub Actions workflow (`.github/workflows/validate-notebooks.yml`) validates that **every `.ipynb` file** across `week-01` through `week-08` is valid JSON and compiles cleanly with Python 3.11 syntax checks on every push & PR.

## Quick Start
```bash
git clone https://github.com/omkar333333/genai-2027.git
cd genai-2027
```
Open any `.ipynb` file in VS Code or Jupyter and press `Shift + Enter`. All completed Week 1–8 notebooks run with Python 3.11+ standard library only — no extra installs required!

## Companion Repo & License
- Standalone pure-Python RAG repo: [`rag-from-scratch`](https://github.com/omkar333333/rag-from-scratch)
- Licensed under the [MIT License](./LICENSE).
