<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:000000,50:7A0000,100:FF0000&text=PARTH%20MISHRA&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20Engineering%20%7C%20Agents%20%7C%20Retrieval%20%7C%20Backend&descAlignY=60" alt="Parth Mishra"/>

<a href="https://parthh.runs-on.dev"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=FF2D2D&center=true&vCenter=true&width=700&lines=I+build+LLM+apps+and+agents+with+Claude+Code;Vector+search+%E2%86%92+retrieval+%E2%86%92+grounded+answers;Python+%C2%B7+FastAPI+%C2%B7+PostgreSQL+%C2%B7+React;I+measure+what+I+build" alt="Typing intro"/></a>

<a href="https://parthh.runs-on.dev"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=googlechrome&logoColor=red" alt="Portfolio"></a>
<a href="https://raw.githubusercontent.com/parthmishra9942/parthmishra9942/main/Parth_Mishra_AI_Engineer_Resume.pdf"><img src="https://img.shields.io/badge/Resume_(PDF)-000000?style=for-the-badge&logo=adobeacrobatreader&logoColor=red" alt="Resume"></a>
<a href="https://linkedin.com/in/parth-mishra-cse"><img src="https://img.shields.io/badge/LinkedIn-000000?style=for-the-badge&logo=linkedin&logoColor=red" alt="LinkedIn"></a>
<a href="https://leetcode.com/u/parth213g/"><img src="https://img.shields.io/badge/LeetCode-000000?style=for-the-badge&logo=leetcode&logoColor=red" alt="LeetCode"></a>
<a href="mailto:parthmishra9942@gmail.com"><img src="https://img.shields.io/badge/Email-000000?style=for-the-badge&logo=gmail&logoColor=red" alt="Email"></a>

</div>

Final-year B.Tech CSE (AI & ML) at VIT Bhopal, CGPA 8.70.
I build AI features and the backends behind them, with Claude Code as my daily coding agent,
and I test and measure what I ship.

## What I work on

| | |
|---|---|
| **LLM apps and agents** | Claude API apps, tool-calling flows, a job-search workflow where a person approves every submission |
| **Retrieval** | Vector indexes (HNSW, KD-tree, brute force), recall measured against exact search, a local RAG flow |
| **Backends** | FastAPI, PostgreSQL, idempotent webhooks, CI with tests |
| **Evaluation** | Rule-based checks for grounded answers and agent runs, so a change can be compared before and after |

---

## Featured: VectorDB

```mermaid
flowchart LR
    Q[Question] --> S[Vector search<br/>HNSW index]
    S --> P[Top matching passages]
    P --> L[Local model<br/>via Ollama]
    L --> A[Answer]
    S -.measured against.-> B[Exact brute force]
```

HNSW, KD-tree and brute-force search, a REST API and a local RAG flow. Fixing a
disconnected HNSW graph (with Claude Code) took **recall@10 from 57% to
100%** on 20,000 clustered vectors, with queries about twice as fast.
Started as a Python port of a C++ tutorial project, then extended and tested.

| 20,000 vectors, 16 dims | Before | After |
|---|---:|---:|
| Recall@10 | 0.570 | 1.000 |
| HNSW query (median) | 1.16 ms | 0.54 ms |
| Index build | 85 s | 41 s |

<div align="center">
  <a href="https://github.com/parthmishra9942/vectordb-python"><img src="assets/showcases/vectordb-demo.gif" alt="VectorDB web page running searches" width="800"></a>
</div>

---

## More builds

### [Diagnostic booking service](https://github.com/parthmishra9942/eve-diagnostic-booking) · FastAPI, PostgreSQL

Bookings and payments with an idempotent webhook. In CI against PostgreSQL, the
same event delivered 100 times is applied **once**. 43 tests.

<div align="center">
  <a href="https://github.com/parthmishra9942/eve-diagnostic-booking"><img src="assets/showcases/eve-demo.gif" alt="Booking, payment and webhook flow of the diagnostic booking API" width="800"></a>
</div>

### [AI Meal Tracker](https://github.com/parthmishra9942/Ai-Meal-Tracker) · React, Claude API

Describe a meal in plain words and get estimated calories and macros, with prompts tuned for
Indian food. The recording uses a sample model reply.

<div align="center">
  <a href="https://github.com/parthmishra9942/Ai-Meal-Tracker"><img src="assets/showcases/aimealtracker-demo.gif" alt="AI Meal Tracker logging a meal" width="500"></a>
</div>

### [VoiceCart](https://github.com/parthmishra9942/voicecart) · JavaScript, PWA

A shopping list you talk to: rule-based command parsing in the browser, suggestions, and
offline support. Speech-to-text uses the browser's Web Speech API.

<div align="center">
  <a href="https://github.com/parthmishra9942/voicecart"><img src="assets/showcases/voicecart-demo.gif" alt="VoiceCart adding items by command" width="700"></a>
</div>

---

## AI engineering notebook

Small, readable implementations of ideas I wanted to understand. They run without an API or a trained model, and each README says where it stops.

| Project | What it shows |
|---|---|
| [Grounded answer checker](https://github.com/parthmishra9942/grounded-answer-checker) | Splits an AI answer into claims and says which ones a reference document supports, contradicts or leaves out. Rules only, tests included |
| [Agent eval and observability](https://github.com/parthmishra9942/agent-eval-observability) | Scores agent runs by rules and gates regressions, with no LLM judge |
| [Agentic hybrid RAG](https://github.com/parthmishra9942/agentic-hybrid-rag) | BM25 plus reciprocal rank fusion sketch |
| [Multi-agent research swarm](https://github.com/parthmishra9942/multi-agent-research-swarm) | Planner, workers, critic and report skeleton on mock data |
| [MCP-style tool server](https://github.com/parthmishra9942/voice-agent-mcp) | Minimal JSON-RPC tool server sketch |
| [QLoRA sketch](https://github.com/parthmishra9942/domain-llm-qlora) | NF4 quantization and a LoRA layer in NumPy |
| [PartSight](https://github.com/parthmishra9942/partsight) | Finds missing parts in one photo by comparing it with the CAD mask, no training data (OpenCV) |

### Systems and practice

| Project | What it does | Stack |
|---|---|---|
| [DPI packet analyzer](https://github.com/parthmishra9942/dpi-packet-analyzer) | Reads `.pcap` files, classifies traffic by TLS SNI, HTTP Host and DNS, applies block rules | Python |
| [Insta Insights](https://github.com/parthmishra9942/insta-insights-api) | Licence-gated mobile analytics app with an admin panel, on simulated data | React Native, Express, PostgreSQL |
| [Job search workflow](https://github.com/parthmishra9942/my-job-search) | Finds jobs, tailors resumes and tracks applications, with a person approving each submission | Python, Claude Code |
| [DSA practice](https://github.com/parthmishra9942/DsaFromScratch) | Solutions grouped by pattern | Python |

---

## Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,cpp,fastapi,flask,nodejs,express,react,vite,postgres,mysql,redis,docker,git,github&theme=dark&perline=8" alt="Tools"/>
</p>

**Certifications:** Oracle Certified Foundations Associate, Agentic AI (2026) ·
Applied Machine Learning in Python, University of Michigan / Coursera (2026)

---

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=parthmishra9942&show_icons=true&theme=github_dark&hide_border=true&bg_color=000000&title_color=ff0000&icon_color=ff0000" alt="GitHub stats"/>
<img width="49%" src="https://leetcard.jacoblin.cool/parth213g?theme=dark&ext=heatmap" alt="LeetCode stats"/>

<img width="98%" src="https://raw.githubusercontent.com/parthmishra9942/parthmishra9942/output/github-contribution-grid-snake-dark.svg" alt="Contribution graph"/>

</div>
