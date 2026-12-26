<a href="https://yogeswar-reddy-kambagiri.vercel.app/"><img src="./assets/skyline.svg" width="100%" alt="Yogeswar Reddy Kambagiri · Software and AI Engineer · Hyderabad, India" /></a>

<p align="center">
  <a href="https://yogeswar-reddy-kambagiri.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-7045cf?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://yogeswar-reddy-kambagiri.vercel.app/resume.pdf"><img src="https://img.shields.io/badge/Resume-b94b20?style=for-the-badge" alt="Resume" /></a>
  <a href="https://www.linkedin.com/in/kyog01/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/Yoks1729/"><img src="https://img.shields.io/badge/LeetCode-413466?style=for-the-badge" alt="LeetCode" /></a>
  <a href="mailto:yogeswarreddy0105@gmail.com"><img src="https://img.shields.io/badge/Email-156c62?style=for-the-badge" alt="Email" /></a>
</p>

<p align="center">
  <a href="#about">About</a> &nbsp; · &nbsp; <a href="#playground">Try a query</a> &nbsp; · &nbsp; <a href="#projects">Projects</a> &nbsp; · &nbsp; <a href="#toolkit">Tech stack</a> &nbsp; · &nbsp; <a href="#coding">Coding</a>
</p>

## About

👋 I’m **Yogeswar Reddy Kambagiri**, a **Software Engineer at Wipro** based in Hyderabad. I work on Python backends and AI systems that help people find information in documents and check where an answer came from.

I studied Computer Science and Engineering at **Lovely Professional University**. During my AI and software engineering internship at **OPQ**, I worked on document extraction and semantic search.

**How do I check whether an AI answer is grounded in its sources?**

In [RAG-LLM-Eval](https://github.com/yogeswar-reddy01/RAG-LLM-Eval), I test whether search finds the right document and whether the system declines to answer when evidence is missing. In my [YouTube Q&A bot](https://github.com/yogeswar-reddy01/youtube_video_eval_bot), I link answers to transcript timestamps so viewers can jump straight to the relevant part of a video.

Outside work, I practice algorithms on [LeetCode](https://leetcode.com/u/Yoks1729/), where I’ve solved **720+ problems** and reached a **1750+ peak contest rating**.

I’m open to **Python backend and AI engineering roles** in Hyderabad, Bengaluru, Noida or remote. My notice period is 45 days.

### Production impact at Wipro

| 40% less manual review | 35% lower latency | 99%+ schema accuracy |
| :--- | :--- | :--- |
| Automated invoice checks and routed exceptions for review. | Split document ingestion and processing into modular services. | Combined rule-based validation with LLM guardrails. |

## Playground

**When should an AI assistant say “I don’t know”?** My [RAG evaluation project](https://github.com/yogeswar-reddy01/RAG-LLM-Eval) checks both retrieval and the decision to abstain. Pick a sample question to see what happens.

<a href="https://yogeswar-reddy-kambagiri.vercel.app/projects/RAG-LLM-Eval#example"><img src="./assets/retrieval.svg" width="100%" alt="A query passes through hybrid search and relevance filtering. The system either cites a source or declines to answer." /></a>

<details>
<summary>🟢 <strong>What is reciprocal rank fusion?</strong></summary>

The keyword and vector searches both find relevant passages. The system combines their rankings and keeps the strongest matches.

> **Sample answer** — Reciprocal rank fusion combines ranked lists by adding up scores based on each result’s position in the lists.

[Step through the example →](https://yogeswar-reddy-kambagiri.vercel.app/projects/RAG-LLM-Eval#example)

</details>

<details>
<summary>🟠 <strong>What is the office Wi-Fi password?</strong></summary>

The sample documents don’t contain the password. Search still finds nearby text, but it fails the relevance check.

> **Sample answer** — I don’t know.

[Open the walkthrough and select “Unanswerable” →](https://yogeswar-reddy-kambagiri.vercel.app/projects/RAG-LLM-Eval#example)

</details>

On a small offline set of **8 documents**, the right source appeared in the first four results for **16/16** answerable questions. The service declined all **3** unsupported questions.

## Projects

<details>
<summary><strong>Enterprise RAG Document Assistant</strong> · 23/23 checks passed</summary>

**[Enterprise RAG Document Assistant](https://github.com/yogeswar-reddy01/enterprise-rag-document-assistant)** &nbsp; · &nbsp; [Live demo](https://enterprise-rag-document-assistant.vercel.app/)

The app filters documents by department before retrieval and builds citations from source metadata. **23/23 end-to-end checks passed**. The demo uses a role selector without authentication.

</details>

<details>
<summary><strong>Tenglish Support Audit</strong> · 20,000 rows audited</summary>

**[Tenglish Support Audit](https://github.com/yogeswar-reddy01/tenglish_customer_support)** &nbsp; · &nbsp; [Case study](https://yogeswar-reddy-kambagiri.vercel.app/projects/tenglish_customer_support)

A fine-tuned model improved on general tasks while its support win rate fell from **62% to 39%**. I audited **20,000 rows**, flagged 743 off-domain examples and checked whether responses followed a six-key JSON schema.

</details>

<details>
<summary><strong>YouTube Video Q&amp;A</strong> · Timestamped answers</summary>

**[YouTube Video Q&A](https://github.com/yogeswar-reddy01/youtube_video_eval_bot)** &nbsp; · &nbsp; [Evaluation results](https://github.com/yogeswar-reddy01/youtube_video_eval_bot/blob/main/evaluation/ragas_results.json)

Each answer links back to a timestamp taken from the matching transcript chunk. Mean answer relevance was **0.71 across 20 questions** in the RAGAS evaluation.

</details>

<details>
<summary><strong>More work · Python, machine learning and analytics</strong></summary>

- [Resume Screening](https://github.com/yogeswar-reddy01/Resume_Screening) — Rank text-based PDFs against a job description using sentence embeddings and export the scores to Excel.
- [Machine Learning Examples](https://github.com/yogeswar-reddy01/Machine-Learning-Concepts-And-Examples) — Classification, regression, clustering and association rules.
- [Power BI Projects](https://github.com/yogeswar-reddy01/Power_BI_Projects) — Reports on student performance and placement data.
- [University Management](https://github.com/yogeswar-reddy01/University-Management-System) and [ATM Simulator](https://github.com/yogeswar-reddy01/ATM-Console-based) — My earlier Python command-line projects.
- [Portfolio source](https://github.com/yogeswar-reddy01/MY_PORTFOLIO) — Next.js, TypeScript and a project activity feed powered by GitHub.

</details>

[Explore all repositories →](https://github.com/yogeswar-reddy01?tab=repositories) &nbsp; · &nbsp; [Recent updates →](https://yogeswar-reddy-kambagiri.vercel.app/#updates)

## Toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,postgres,pytorch,docker,aws,azure,git,linux,react&amp;perline=10" width="510" alt="Python, FastAPI, PostgreSQL, PyTorch, Docker, AWS, Azure, Git, Linux and React" />
</p>

**Backend** &nbsp; `Python` `FastAPI` `SQL` `PostgreSQL` `PyTest` `Docker`  
**AI & retrieval** &nbsp; `LangGraph` `LangChain` `ChromaDB` `Qdrant` `BM25`  
**Evaluation** &nbsp; `RAGAS` `LangSmith` `CI quality checks`

## Coding

| [LeetCode](https://leetcode.com/u/Yoks1729/) | Peak rating | Global standing |
| :---: | :---: | :---: |
| **720+** problems solved | **1750+** | **Top 10%** |

[GitHub contribution history ↗](https://github.com/yogeswar-reddy01?tab=overview#js-contribution-activity) &nbsp; · &nbsp; [RAG evaluation CI ↗](https://github.com/yogeswar-reddy01/RAG-LLM-Eval/actions)

<details>
<summary>🎓 <strong>Education and Microsoft certifications</strong></summary>

- **Microsoft certifications** · Azure AI Fundamentals (AI-900) · Power BI Data Analyst Associate (PL-300)
- **B.Tech in Computer Science and Engineering** · Lovely Professional University, 2024 · 8.5/10

</details>

---

<p align="center">
  <strong>Hiring for a backend or AI engineering role?</strong><br/>
  <a href="mailto:yogeswarreddy0105@gmail.com">yogeswarreddy0105@gmail.com</a> &nbsp; · &nbsp; <a href="https://yogeswar-reddy-kambagiri.vercel.app/resume.pdf">View my Resume ↗</a>
</p>
