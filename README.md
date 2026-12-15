# Vanshika Ludhani

**AI / Backend Engineer.** I build RAG systems, LLM infrastructure and evaluation tools. I measure what I ship and report the real numbers, including the ones that did not work.

[Portfolio](https://vanshikaludhaniportfolio.netlify.app/) · [RAGOS](https://github.com/VanshikaLud04/Rag-bench) · [LLM-Cost-Guard](https://github.com/VanshikaLud04/llm-cost-guard)

<!-- Add your LinkedIn, email and resume links on the line above. -->

---

## What I build

### 🧠 [RAGOS — RAG Optimization Engine](https://github.com/VanshikaLud04/Rag-bench)
AutoML for retrieval-augmented generation. Instead of guessing whether to add a reranker or grow the chunk size, RAGOS runs a constrained search over pipeline configurations (chunking, retrieval, embedding, reranker) and returns a **Pareto frontier** of the best pipelines for a given latency budget and token-cost ceiling.
`Python` `FastAPI` `PostgreSQL` `ChromaDB` · constraint solver + Pareto calculator + reproducible benchmark harness

### 🛡️ [LLM-Cost-Guard — Multi-tenant AI gateway](https://github.com/VanshikaLud04/llm-cost-guard)
An LLM gateway that sits in front of OpenAI, Anthropic and Groq. Adds per-org policy enforcement, reserve-and-reconcile token budgets, semantic caching, circuit breaking and streaming telemetry, so spend and failures stay bounded.
`Python` `Redis` `PostgreSQL` `Celery` · provider abstraction, intelligent routing, vendor independence

### 💰 [RazorLedger — Financial reconciliation engine](https://github.com/VanshikaLud04/razorLedger)
Matches fragmented payment records (1:N gateway batches, truncated references, hand-typed memos) and then asks a separate question: *is this match financially safe to automate?* Deterministic, fuzzy and semantic signals build the evidence. Independent controls decide.
**Result on the frozen unseen set:** 79.5% safe automation · 100% precision · **0.0% false auto-match**

### 👁️ [Focus-Lock — Real-time focus tracking](https://github.com/VanshikaLud04/Focus-Lock)
A macOS daemon that uses YOLOv8 and MediaPipe head pose to detect phone distractions and lock the screen. Thread-safe pipeline keeps a ~30 FPS MJPEG stream while inference runs in parallel; adaptive sampling cuts CPU when you are still.
`Python` `YOLOv8` `MediaPipe` `Flask` `WebSockets` `SQLite`

---

## Research and measurement

**[LLM Evaluation Platform](https://github.com/VanshikaLud04/llm-evaluation-platform)** — a local alternative to hosted eval tools. Benchmarked Phi and TinyLlama on 100 factual QA pairs, with and without RAG. The result was not the expected one: **RAG raised hallucination from 28% to 55%**, because a knowledge base at ~10% coverage injected irrelevant context. Model size mattered more than retrieval: Phi 26% vs TinyLlama 84%.

## Written from scratch

No `model.fit()`, no search library, no shortcuts. These exist to prove I understand what the libraries hide.

| Project | What it is | Result |
|---|---|---|
| [numpy-neural-net](https://github.com/VanshikaLud04/numpy-neural-net) | MLP in pure NumPy — forward pass, backprop and SGD as matrix maths | **93.6%** accuracy on sklearn digits, loss 2.30 → 0.18 |
| [local-search-engine](https://github.com/VanshikaLud04/local-search-engine) | TF-IDF search with an inverted index, pure Python | correct document ranked first on every query |
| [digit-recognizer-scratch](https://github.com/VanshikaLud04/digit-recognizer-scratch) | KNN classifier in NumPy, vectorised | working MNIST pipeline built from distance maths |

## Tools

`Python` · `TypeScript` · `C++` · `FastAPI` · `Flask` · `Next.js` · `React` · `PostgreSQL` · `Redis` · `ChromaDB` · `OpenCV` · `PyTorch / YOLOv8` · `Docker` · `Git`

## Also on this profile

- **[interview-resources](https://github.com/VanshikaLud04/interview-resources)** — 400+ AI-engineering and system-design interview questions I wrote while preparing, as an installable study app. [Live](https://interview-resources-seven.vercel.app)
- **[portfolio](https://github.com/VanshikaLud04/portfolio)** — my personal site, React 19 + TypeScript. [Live](https://vanshikaludhaniportfolio.netlify.app/)
- **[v1](https://github.com/VanshikaLud04/v1)** — a gamified habit system I built for myself, Next.js PWA. [Live](https://v1-fawn-three.vercel.app/)

---

Open to **AI engineering, backend and infrastructure internships and new-grad roles**. Reach me through my portfolio site.
