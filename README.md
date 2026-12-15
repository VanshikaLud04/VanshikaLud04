<div align="center">

<img src="assets/hero.svg" width="100%" alt="Vanshika Ludhani — AI / Backend Engineer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&pause=1400&color=C98A5B&center=true&vCenter=true&width=470&lines=AI+%2F+Backend+Engineer;RAG+%2B+LLM+infrastructure;I+measure+what+I+ship;Open+to+AI+%2B+backend+roles" alt="AI / Backend Engineer" />

<a href="https://github.com/VanshikaLud04?tab=repositories"><img src="https://img.shields.io/badge/ALL_REPOS-1B1410?style=for-the-badge&logo=github&logoColor=E8B98A" alt="All repositories" /></a>
<img src="https://komarev.com/ghpvc/?username=VanshikaLud04&label=VISITORS&color=C98A5B&style=for-the-badge" alt="Profile views" />

<em>I build systems whose numbers I can defend.</em>

<p>
<a href="#user-content-featured-work">Featured work</a> ·
<a href="#user-content-the-numbers">GitHub in numbers</a> ·
<a href="#user-content-one-honest-result">One honest result</a> ·
<a href="#user-content-written-from-scratch">From scratch</a> ·
<a href="#user-content-stack">Skills</a> ·
<a href="#user-content-right-now">Right now</a>
</p>

</div>

<a id="featured-work"></a>
## Featured work

<table>
<tr>
<td width="50%">
<a href="https://github.com/VanshikaLud04/Rag-bench"><img src="https://github-readme-stats.vercel.app/api/pin/?username=VanshikaLud04&repo=Rag-bench&bg_color=1B1410&title_color=E8B98A&text_color=D9C7B8&icon_color=C98A5B&hide_border=true" width="100%" alt="RAGOS" /></a>
<sub><code>Python</code> · Pareto search over chunking, retrieval, embedding and reranker choices</sub>
</td>
<td width="50%">
<a href="https://github.com/VanshikaLud04/llm-cost-guard"><img src="https://github-readme-stats.vercel.app/api/pin/?username=VanshikaLud04&repo=llm-cost-guard&bg_color=1B1410&title_color=E8B98A&text_color=D9C7B8&icon_color=C98A5B&hide_border=true" width="100%" alt="LLM-Cost-Guard" /></a>
<sub><code>Python</code> · Redis · PostgreSQL · Celery — spend and failures stay bounded</sub>
</td>
</tr>
<tr>
<td width="50%">
<a href="https://github.com/VanshikaLud04/razorLedger"><img src="https://github-readme-stats.vercel.app/api/pin/?username=VanshikaLud04&repo=razorLedger&bg_color=1B1410&title_color=E8B98A&text_color=D9C7B8&icon_color=C98A5B&hide_border=true&v=3" width="100%" alt="RazorLedger" /></a>
<sub><b>79.5% safe automation · 100% precision · 0.0% false auto-match</b> on the frozen unseen set</sub>
</td>
<td width="50%">
<a href="https://github.com/VanshikaLud04/Focus-Lock"><img src="https://github-readme-stats.vercel.app/api/pin/?username=VanshikaLud04&repo=Focus-Lock&bg_color=1B1410&title_color=E8B98A&text_color=D9C7B8&icon_color=C98A5B&hide_border=true" width="100%" alt="Focus-Lock" /></a>
<sub><code>YOLOv8</code> · MediaPipe · Flask · SQLite, at a steady ~30 FPS</sub>
</td>
</tr>
</table>

<details>
<summary><b>What is inside each one — click to open</b></summary>

<br/>

**RAGOS — RAG Optimization Engine**
- `RandomOptimizer`, `ConstraintSolver` and `ParetoCalculator` drive the search over pipeline configurations
- Latency and token-cost limits are screened *after* execution, not assumed from a heuristic
- Reproducible benchmark harness: same seed, same corpus, same scoring rule for every strategy compared

**LLM-Cost-Guard — AI gateway**
- Provider abstraction over OpenAI, Anthropic and Groq, so switching a vendor is a config change
- Multi-tenant policy engine: per-organisation keys, roles and model allowances
- Reserve-and-reconcile token budgets, semantic cache, circuit breaker, Celery workers for async usage records

**RazorLedger — reconciliation**
- Matching produces evidence (deterministic, fuzzy, semantic, LLM signals); independent controls decide if automation is safe
- 1:N batch allocation for gateway settlements
- Audit trail per decision, and uncertain records go to REVIEW instead of being forced

**Focus-Lock — focus tracking**
- YOLOv8 detection plus MediaPipe head pose, joined by a `FocusFSM` state machine
- Event bus and thread-safe queues keep the MJPEG stream smooth while inference runs in parallel
- macOS Accessibility API checks the active app; SQLite and Chart.js power the dashboard

</details>

<a id="the-numbers"></a>
## GitHub in numbers

<div align="center">

<img width="100%" src="https://ghchart.rshah.org/C98A5B/VanshikaLud04" alt="Contribution graph" />

<img height="190" src="https://github-readme-stats.vercel.app/api?username=VanshikaLud04&show_icons=true&hide_border=true&bg_color=1B1410&title_color=E8B98A&text_color=D9C7B8&icon_color=C98A5B&rank_icon=github" alt="GitHub stats" />
<img height="190" src="https://github-readme-stats.vercel.app/api/top-langs/?username=VanshikaLud04&layout=donut&hide_border=true&bg_color=1B1410&title_color=E8B98A&text_color=D9C7B8&hide=html,css,jupyter%20notebook" alt="Language breakdown" />

<img width="520" src="https://streak-stats.demolab.com?user=VanshikaLud04&hide_border=true&background=1B1410&border=1B1410&stroke=C98A5B&ring=E8B98A&fire=C98A5B&currStreakNum=F4E7DA&currStreakLabel=E8B98A&sideNums=D9C7B8&sideLabels=C9B6A6&dates=B8A697" alt="Streak" />

</div>

<a id="one-honest-result"></a>
## The result that changed how I build

> I benchmarked Phi and TinyLlama on 100 factual QA pairs, with and without RAG.
> **RAG made it worse: hallucination went from 28% to 55%.**
> A knowledge base at ~10% coverage was injecting irrelevant context instead of grounding the model.
> Model size mattered more than retrieval: Phi 26% vs TinyLlama 84%.
>
> → [llm-evaluation-platform](https://github.com/VanshikaLud04/llm-evaluation-platform)

I keep that number in my README because the useful lesson was not the one I expected.

<a id="written-from-scratch"></a>
## Written from scratch

No `model.fit()`, no search library, no shortcuts. These exist to prove I understand what the libraries hide.

| Project | What it is | Result |
|:--|:--|:--|
| [**numpy-neural-net**](https://github.com/VanshikaLud04/numpy-neural-net) | MLP in pure NumPy: forward pass, backprop and SGD as matrix maths | **93.6%** on sklearn digits, loss 2.30 → 0.18 |
| [**local-search-engine**](https://github.com/VanshikaLud04/local-search-engine) | TF-IDF search with an inverted index, pure Python | correct document ranked first, every query |
| [**digit-recognizer-scratch**](https://github.com/VanshikaLud04/digit-recognizer-scratch) | KNN classifier in NumPy, vectorised | working MNIST pipeline from distance maths |

<a id="stack"></a>
## Skills

<table>
<tr><td><b>Languages</b></td><td>
<img src="https://img.shields.io/badge/Python-1B1410?style=flat-square&logo=python&logoColor=3776AB" alt="Python" />
<img src="https://img.shields.io/badge/TypeScript-1B1410?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript" />
<img src="https://img.shields.io/badge/C%2B%2B-1B1410?style=flat-square&logo=cplusplus&logoColor=00599C" alt="C++" />
<img src="https://img.shields.io/badge/SQL-1B1410?style=flat-square&logo=postgresql&logoColor=E8B98A" alt="SQL" />
</td></tr>
<tr><td><b>Backend and data</b></td><td>
<img src="https://img.shields.io/badge/FastAPI-1B1410?style=flat-square&logo=fastapi&logoColor=009688" alt="FastAPI" />
<img src="https://img.shields.io/badge/Flask-1B1410?style=flat-square&logo=flask&logoColor=E8B98A" alt="Flask" />
<img src="https://img.shields.io/badge/PostgreSQL-1B1410?style=flat-square&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Redis-1B1410?style=flat-square&logo=redis&logoColor=DC382D" alt="Redis" />
<img src="https://img.shields.io/badge/Celery-1B1410?style=flat-square&logo=celery&logoColor=E8B98A" alt="Celery" />
<img src="https://img.shields.io/badge/SQLite-1B1410?style=flat-square&logo=sqlite&logoColor=8FB8D6" alt="SQLite" />
</td></tr>
<tr><td><b>AI and vision</b></td><td>
<img src="https://img.shields.io/badge/PyTorch-1B1410?style=flat-square&logo=pytorch&logoColor=EE4C2C" alt="PyTorch" />
<img src="https://img.shields.io/badge/ChromaDB-1B1410?style=flat-square&logo=databricks&logoColor=E8B98A" alt="ChromaDB" />
<img src="https://img.shields.io/badge/NumPy-1B1410?style=flat-square&logo=numpy&logoColor=4D77CF" alt="NumPy" />
<img src="https://img.shields.io/badge/OpenCV-1B1410?style=flat-square&logo=opencv&logoColor=5C3EE8" alt="OpenCV" />
<img src="https://img.shields.io/badge/MediaPipe-1B1410?style=flat-square&logo=mediapipe&logoColor=E8B98A" alt="MediaPipe" />
<img src="https://img.shields.io/badge/YOLOv8-1B1410?style=flat-square&logo=ultralytics&logoColor=E8B98A" alt="YOLOv8" />
</td></tr>
<tr><td><b>Frontend</b></td><td>
<img src="https://img.shields.io/badge/React-1B1410?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
<img src="https://img.shields.io/badge/Next.js-1B1410?style=flat-square&logo=nextdotjs&logoColor=F4E7DA" alt="Next.js" />
<img src="https://img.shields.io/badge/Tailwind-1B1410?style=flat-square&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind" />
</td></tr>
<tr><td><b>Tools</b></td><td>
<img src="https://img.shields.io/badge/Docker-1B1410?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker" />
<img src="https://img.shields.io/badge/Git-1B1410?style=flat-square&logo=git&logoColor=F05033" alt="Git" />
<img src="https://img.shields.io/badge/Linux-1B1410?style=flat-square&logo=linux&logoColor=E8B98A" alt="Linux" />
<img src="https://img.shields.io/badge/Vercel-1B1410?style=flat-square&logo=vercel&logoColor=F4E7DA" alt="Vercel" />
</td></tr>
</table>

<a id="right-now"></a>
## Right now

<table>
<tr><td><b>Building</b></td><td>sharper evaluation tooling for RAG pipelines</td></tr>
<tr><td><b>Learning</b></td><td>distributed systems and inference performance</td></tr>
<tr><td><b>Open to</b></td><td>AI engineering, backend and infrastructure internships and new-grad roles</td></tr>
<tr><td><b>Reach me</b></td><td>open an issue on any repo — it reaches me</td></tr>
</table>

<img src="assets/divider.svg" width="100%" alt="" />

<div align="center"><sub>Built with care. Numbers, not adjectives.</sub></div>
