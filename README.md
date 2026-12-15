<h1 align="center">Vanshika Ludhani</h1>

<p align="center">
  <b>AI / backend engineer</b> — RAG systems, LLM gateways, evaluation tooling.<br/>
  I report the real numbers, including the ones that went against me.<br/>
  <sub>Currently accepting hard problems, good questions and strong coffee.</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/open_to-AI_%2B_backend_roles-2DA44E?style=flat-square" alt="Open to AI and backend roles" />
  <img src="https://img.shields.io/badge/focus-RAG_%C2%B7_eval_%C2%B7_infra-0969DA?style=flat-square" alt="Focus: RAG, evaluation, infrastructure" />
  <img src="https://img.shields.io/badge/rule-measure_first-6E7781?style=flat-square" alt="Measure first" />
</p>

<p align="center">
  <a href="#user-content-quick-look">Quick look</a> ·
  <a href="#user-content-featured-work">Featured work</a> ·
  <a href="#user-content-stats">Stats</a> ·
  <a href="#user-content-the-result">The result</a> ·
  <a href="#user-content-from-scratch">From scratch</a> ·
  <a href="#user-content-toolbox">Toolbox</a> ·
  <a href="#user-content-right-now">Right now</a>
</p>

Most of my work starts with a measurement and ends with a benchmark someone else can rerun. I would rather ship a system that stays cheap, fast and correct under load than one that only looks good in a demo.

---

<h2 id="quick-look">🎯 Start here — 60 seconds</h2>

| What I proved | Where |
|:--|:--|
| **79.5%** safe automation at **100%** precision, **0.0%** false auto-match on an unseen set | [razorLedger](https://github.com/VanshikaLud04/razorLedger) |
| **93.6%** accuracy from a neural net written in pure NumPy, loss 2.30 → 0.18 | [numpy-neural-net](https://github.com/VanshikaLud04/numpy-neural-net) |
| RAG **raised** hallucination from 28% to 55% — and the reason why | [llm-evaluation-platform](https://github.com/VanshikaLud04/llm-evaluation-platform) |

---

<h2 id="featured-work">🚀 Featured work</h2>

<table>
<tr>
<td width="50%">
<a href="https://github.com/VanshikaLud04/Rag-bench"><img src="https://github-readme-stats.vercel.app/api/pin/?username=VanshikaLud04&repo=Rag-bench" width="100%" alt="Rag-bench" /></a>
<sub>Pareto search over chunking, retrieval, embedding and reranker choices, under latency and token-cost limits.</sub>
</td>
<td width="50%">
<a href="https://github.com/VanshikaLud04/llm-cost-guard"><img src="https://github-readme-stats.vercel.app/api/pin/?username=VanshikaLud04&repo=llm-cost-guard" width="100%" alt="llm-cost-guard" /></a>
<sub>Multi-tenant gateway: reserve-and-reconcile token budgets, semantic cache, circuit breaker.</sub>
</td>
</tr>
<tr>
<td width="50%">
<a href="https://github.com/VanshikaLud04/razorLedger"><img src="https://github-readme-stats.vercel.app/api/pin/?username=VanshikaLud04&repo=razorLedger" width="100%" alt="razorLedger" /></a>
<sub>Evidence first, automation second: uncertain records go to REVIEW instead of being forced.</sub>
</td>
<td width="50%">
<a href="https://github.com/VanshikaLud04/Focus-Lock"><img src="https://github-readme-stats.vercel.app/api/pin/?username=VanshikaLud04&repo=Focus-Lock" width="100%" alt="Focus-Lock" /></a>
<sub>YOLOv8 plus MediaPipe head pose, joined by a state machine, at a steady ~30 FPS.</sub>
</td>
</tr>
</table>

---

<h2 id="stats">📊 Stats</h2>

<p align="center">
<img height="165" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=VanshikaLud04&show_icons=true" />
<img height="165" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=VanshikaLud04&layout=compact&hide=html,css,jupyter%20notebook" />
</p>

<p align="center">
<img alt="Streak" src="https://streak-stats.demolab.com?user=VanshikaLud04" />
</p>

---

<h2 id="the-result">🧪 The result that changed how I build</h2>

> [!IMPORTANT]
> I benchmarked Phi and TinyLlama on 100 factual QA pairs, with and without RAG.
> **RAG made it worse: hallucination went from 28% to 55%.**
> A knowledge base at ~10% coverage was injecting irrelevant context instead of grounding the model.
> Model size mattered more than retrieval: Phi 26% vs TinyLlama 84%.

The lesson was not the one I expected, so I kept the number. My ego recovered. The README did not. Full write-up in [llm-evaluation-platform](https://github.com/VanshikaLud04/llm-evaluation-platform).

---

<h2 id="from-scratch">🛠️ Built from scratch (no libraries were harmed)</h2>

No `model.fit()`, no search library, no shortcuts. These exist to prove I understand what the libraries hide.

| Project | What it is | Result |
|:--|:--|:--|
| [**numpy-neural-net**](https://github.com/VanshikaLud04/numpy-neural-net) | MLP in pure NumPy: forward pass, backprop and SGD as matrix maths | **93.6%** on sklearn digits, loss 2.30 → 0.18 |
| [**local-search-engine**](https://github.com/VanshikaLud04/local-search-engine) | TF-IDF search with an inverted index, pure Python | correct document ranked first, every query |
| [**digit-recognizer-scratch**](https://github.com/VanshikaLud04/digit-recognizer-scratch) | KNN classifier in NumPy, vectorised | working MNIST pipeline from distance maths |

---

<h2 id="toolbox">🧰 Toolbox</h2>

| | |
|:--|:--|
| **Languages** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" /> <img src="https://img.shields.io/badge/SQL-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQL" /> |
| **Backend and data** | <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" /> <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white" alt="Celery" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /> |
| **AI and vision** | <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" /> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" /> <img src="https://img.shields.io/badge/ChromaDB-FF6B6B?style=flat-square&logo=databricks&logoColor=white" alt="ChromaDB" /> |
| **Frontend** | <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" /> <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" /> <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind" /> |
| **Tools** | <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" /> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" /> <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" /> |

---

<h2 id="right-now">📍 Right now</h2>

| | |
|:--|:--|
| **Building** | sharper evaluation tooling for RAG pipelines |
| **Learning** | distributed systems and inference performance |
| **Open to** | AI engineering, backend and infrastructure internships and new-grad roles |
| **Reach me** | open an issue on any repo, or use the contact on my profile |
| **Wins me over** | a clear bug report with a repro, or a benchmark I did not think of |

<p align="center"><sub>Numbers, not adjectives. Thanks for scrolling this far. 🍪</sub></p>
