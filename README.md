<!-- ===================== HEADER (animated wave) ===================== -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0E75B6,100:8A2BE2&height=220&section=header&text=Prince%20Kumar&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Applied%20AI%2FML%20Engineer%20%7C%20GenAI%20%7C%20Agentic%20AI&descAlignY=60&descSize=20" alt="header"/>
</p>

<!-- ===================== TYPING ANIMATION ===================== -->
<p align="center">
  <a href="https://github.com/princeVerma73">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=0E75B6&center=true&vCenter=true&width=900&lines=Building+Agentic+AI+Systems+with+Guardrails;LangGraph+%7C+LangChain+%7C+Qdrant+%7C+FastAPI;Amazon+ML+Challenge+%E2%80%94+Top+2%2C500+of+89%2C000%2B;Adobe+Hackathon+%E2%80%94+Top+0.41%25;Flipkart+GRiD+8.0+Semi-Finalist;Solved+500%2B+DSA+Problems;Turning+Ideas+Into+Practical+AI+Solutions" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://github.com/princeVerma73">
    <img src="https://hits.sh/github.com/princeVerma73.svg?label=Profile%20Views&color=0e75b6&style=flat-square" alt="Profile Views"/>
  </a>
  <a href="https://github.com/princeVerma73?tab=followers">
    <img src="https://img.shields.io/badge/Follow-princeVerma73-8A2BE2?style=flat-square" alt="Follow on GitHub"/>
  </a>
  <a href="https://github.com/princeVerma73?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-View%20All-FFA116?style=flat-square" alt="Repositories"/>
  </a>
</p>

---

## 👨‍💻 About Me

- 🎓 B.Tech CSE @ IIIT Bhagalpur (2024 – 2028)
- 🤖 Applied AI/ML engineer building LangGraph-based RAG and agentic systems with guardrails
- 🧠 Deep learning models served through FastAPI
- 💼 Former AI Intern @ DStarix Techno (Jul – Sep 2026)
- 🌐 Open to remote opportunities & internships
- 📫 Reach me: [krprince8227@gmail.com](mailto:krprince8227@gmail.com)

---

## 🏅 Highlights

- 🥇 **Adobe University Hackathon 2026** — Top 0.41% nationwide out of 3.1L+ registrations
- 🛒 **Amazon ML Challenge 2026** — Ranked top 2,500 of 89,000+ participants
- 🏆 **Flipkart GRiD 8.0** — Semi-Finalist among 1.65L+ participants
- 💻 **500+ DSA problems** solved across LeetCode, GeeksforGeeks and CodeChef

---

## 💼 Experience

### 🧪 AI Intern — DStarix Techno
**Remote** | Jul 2026 – Sep 2026

- 🤖 Built **ResolveX**, an AI customer-support backend with a **LangGraph workflow** (5-way intent router, specialist nodes, deterministic human escalation), server-side **IDOR ownership checks**, and **FastAPI REST and WebSocket** endpoints
- 📚 Engineered **hybrid RAG** over 7 policy documents (**pgvector HNSW + Postgres GIN full-text, weighted RRF 0.7/0.3, FlashRank rerank**, adaptive query rewrite below 0.62). On a 40-question hand-written golden set: lexical **Recall@3 0% → 60%**, false escalations **86.7% → 0%**, and **30/30** answers with valid inline citations
- 🧪 Used evals to find and fix a bug that let in-transit orders be cancelled (order tool eval **6/7 → 7/7**), with regression tests added — **262 passing pytest tests**
- ⚡ Added **Redis cache-aside** (median latency ~5–6 s → ~2 ms on repeated queries, 0 tokens on hits), multi-provider LLM failover, a 3-state circuit breaker and prompt-injection guardrails. Deployed with **Docker Compose** on Render and Netlify

---

## 🧠 Technical Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,c,pytorch,sklearn,fastapi,streamlit,postgres,redis,sqlite,docker,git,github,aws,vercel,netlify,linux,vscode&perline=9" />
</p>

| Category | Skills |
|---|---|
| **Languages** | `Python` · `C++` · `C` · `SQL` |
| **GenAI & LLM Engineering** | `LangGraph` · `RAG` · `Hybrid Search (RRF)` · `Reranking (FlashRank)` · `Guardrails` |
| **ML & Data** | `Scikit-learn` · `XGBoost` · `LightGBM` · `CatBoost` · `NumPy` · `Pandas` |
| **Deep Learning** | `PyTorch` · `Computer Vision` · `CNNs` · `ResNet` · `Siamese Networks` |
| **Vector Search & DBs** | `pgvector` · `Qdrant` · `Embeddings` · `PostgreSQL (Supabase)` · `Redis` |
| **Backend & Tools** | `FastAPI` · `WebSockets` · `Pydantic` · `Docker` · `Docker Compose` · `pytest` · `Git/GitHub` · `AWS EC2` · `Render` · `Netlify` · `Vercel` · `Streamlit` |

---

## 🚀 Featured Projects

### 💸 DisputeAgent — *Autonomous Payout Dispute Engine (Dec 2026)*
`Python` · `FastAPI` · `LangGraph` · `PostgreSQL` · `Redis` · `Docker` · `AWS EC2`

- 🧮 **Hybrid agentic & finance engine:** multi-turn **LangGraph ReAct agent** with a deterministic **ROUND_HALF_UP** Python payout calculator (40 riders, 3,304 trips, 3,222 ledger lines) to reconcile missing fares, surge multipliers, 12-order daily incentives and duplicate penalties
- 🛡️ **Financial & identity guardrails:** server-side **IDOR rider isolation**, disbursement amounts stripped from LLM tool schemas, and hard auto-settlement limits (≤ Rs. 200 ceiling, 1 auto-payout/rider/IST day) routing high-value claims to human Ops review
- 🔁 **Concurrency, idempotency & failover:** pre-LLM message-id deduplication, PostgreSQL transaction locks, idempotency reservations, Ops-queue guards and multi-provider 429 failover — validated across **111/111 pytest tests** and **24/24 live eval scenarios**
- ⚡ **Streaming, caching & deployment:** SSE token streaming, a two-tier read cache (Redis + 512-key in-memory TTLCache with write-through invalidation), and a dual-role Rider/Ops UI containerized with **Docker Compose on AWS EC2**

### 🤖 ResolveX — *AI Customer Support Platform (DStarix)*
`LangGraph` · `pgvector` · `FlashRank` · `FastAPI` · `Redis` · `Supabase` · `Docker`

Production-style support backend with a 5-way intent router, specialist agents, hybrid RAG with reranking, deterministic human escalation and prompt-injection guardrails — backed by **262 passing tests**.

### 👨‍👩‍👧 Kinship Verification — *Siamese Network (Jul 2026)*
`PyTorch` · `ResNet18` · `FastAPI` · `Computer Vision` · `Render`

- Siamese Network with a shared **ResNet18** backbone predicting biological relationships from facial images
- Trained on **Families In the Wild (FIW)**: 470 families, 2,318 individuals, 12,379 images, 330,358 balanced pairs
- Achieved **96.07% accuracy** and **99.35% ROC-AUC**
- Deployed a **FastAPI** inference service with a responsive web UI on Render

---

## 🏆 Coding & Problem Solving

| Platform | Achievement |
|----------|-------------|
| 🟣 **Codolio** | **525 questions solved** · **393 DSA** (Easy 209 · Medium 177 · Hard 7) · 113 Competitive Programming |
| 📅 **Active Days** | **244** (Codolio) · **414** submissions |
| 🔥 **Max Streak** | **50 days** |
| 🏁 **Contests** | **43 attended** (LeetCode 13 · CodeChef 25 · Codeforces 1 · CodeChef DSA 4) |
| 🟠 **LeetCode** | Rating **1507** (max **1531**) |
| ⭐ **CodeChef** | **1429** (max 1429) |
| ⭐ **CodeChef DSA** | **1564** (max 1564) |
| 🔵 **Codeforces** | Newbie · **381** (max 381) |

🔗 [LeetCode](https://leetcode.com/u/prince765/) · [Codolio](https://codolio.com/profile/prince_verma73)

---

## 📈 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=princeVerma73&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=princeVerma73&layout=compact&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=princeVerma73&theme=tokyonight&hide_border=true" alt="GitHub Streak"/>
</p>

<p align="center">
  <img src="https://ghchart.rshah.org/0E75B6/princeVerma73" alt="GitHub Contributions" width="100%"/>
</p>

---

## 🎬 Beyond Code — Video Editor & Cinematographer

> *When I'm not training models, I'm cutting footage and telling stories.*

**🎥 Lead — CINEMARA, Cinematography Club | IIIT Bhagalpur** *(Aug 2025 – Jul 2026)*

- ✂️ Led **30+ members**, mentoring peers in video editing, cinematography and creative storytelling
- 📸 Ran **5+ workshops** on technical photography
- 🎞️ Co-Lead for media production at **ENYUGMA'26** — official photography & videography

---

## 🔭 Currently Working On

- 🧩 Production-grade **agentic AI** workflows with LangGraph
- 📚 Advanced **RAG** — hybrid search, reranking, evaluation
- 🛡️ LLM **guardrails** & reliability
- 🚢 MLOps and CI/CD for AI apps
- 💻 Data Structures & Algorithms

---

## 🌐 Connect With Me

<p align="center">
  <a href="https://www.linkedin.com/in/prince-verma73/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://x.com/Prince_v73"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white"/></a>
  <a href="https://github.com/princeVerma73"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>
  <a href="https://leetcode.com/u/prince765/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=white"/></a>
  <a href="https://codolio.com/profile/prince_verma73"><img src="https://img.shields.io/badge/Codolio-8A2BE2?style=for-the-badge"/></a>
  <a href="mailto:kprince8227@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&pause=1500&color=8A2BE2&center=true&vCenter=true&width=600&lines=Thanks+for+stopping+by!+%F0%9F%9A%80;Let's+build+something+intelligent+together." alt="footer typing"/>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8A2BE2,100:0E75B6&height=120&section=footer" alt="footer"/>
</p>
