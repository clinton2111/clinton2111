<img src="https://cd21.dev/assets/github-readme/maple-profile.png" alt="Clinton D’souza — Applied AI | Backend Engineering. Building production AI applications, scalable backend systems and intelligent automation. Dubai, U.A.E" width="100%" />

<div align="center">

[Portfolio](https://cd21.dev) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/clinton2111)

</div>

<img src="https://cd21.dev/assets/github-readme/metrics.svg" alt="Selected Engineering Metrics" width="100%" />

---

### Experience

**Software Engineer, GulfTalent** — Dubai, U.A.E *(Aug 2021 – Nov 2026)*  
<sub>GulfTalent is a job board and recruitment platform with about 1.5 million monthly active users across the Gulf.</sub>

* Job postings used to take 4–5 hours to go live. I cut that to **under 30 minutes** with an LLM pipeline. It flags problems, restructures the text and checks it again until it meets our publishing criteria. About 1% of postings still need a full manual review.
* Cut job-matching time from **28 hours to about 5 hours** by splitting a single worker into parallel processes.
* Replaced keyword matching with embeddings and vector search. Employers found more relevant candidates, and traffic to the site grew.
* Built a pipeline that converts job listings from several sources into a common format. The number of live postings grew from roughly **10,000 to 30,000**.
* Redesigned the email queue to batch alerts and prioritise candidates. Delivery rose from 2 million alerts a week to **700,000 a day**.
* Migrated the frontend from Angular to React and improved CLS, LCP and TTFB. PageSpeed scores rose from the low 30s to **90+**. Key pages reached the top 3 Google results. During the migration, I also handled major React Native and Expo upgrades on my own.

---

### Projects

### [Deep Research Agent](https://github.com/clinton2111/deep-research-agent)

This LangGraph agent uses Tavily to search the web and extract page content. It writes a structured report with citations, then checks whether the sources support its claims. If the report falls short, the agent retries up to 3 times.

Redis caches reports for similar queries. Cache hits cut latency by **75%**. LangSmith traces each run and scores it automatically. Bifrost routes requests between models and handles fallbacks. A FastMCP server saves reports to files or sends them by email.

The FastAPI backend and static Next.js frontend run in production on AWS. Terraform provisions CloudFront, S3, ECS and Lambda.

<img src="https://cd21.dev/assets/github-readme/deep-research-agent.svg" alt="Query → Redis Semantic Cache. Hit → 75% latency reduction. Miss → LangGraph Agent → Tavily Search &amp; Extract → Groundedness &amp; Quality Eval Loop (≤3 retries) → FastMCP (File Saving / Email) + LangSmith Evals. LangGraph Agent → Bifrost LLM Router." width="100%" />

<br />

### [AI Job Matching RAG Application](https://github.com/clinton2111/job-postings-qa)

Upload a resume in the React interface to find matches among **20,000 job postings** and ask follow-up questions.

In production, the FastAPI backend converts uploaded documents and checks for prompt injection. It finds relevant jobs using Qwen3 embeddings and `pgvector` hybrid search. Gemini reranks the matches, and GPT-4.1-mini evaluates them. The backend verifies that each quote matches the source text exactly.

<img src="https://cd21.dev/assets/github-readme/job-matching.svg" alt="Resume → Document Conversion &amp; Prompt-Injection Guardrails. This input and 20,000 Job Postings → Qwen3 Embeddings + pgvector Hybrid Search → Gemini Reranker → GPT-4.1-mini Evaluation + Exact-Quote Verification → React UI." width="100%" />

---

### Skills

| Category | Skills |
| :--- | :--- |
| **Applied AI & LLM Systems** | RAG · Embeddings & Vector Search · Semantic Caching · LangGraph · LangChain · LangSmith · FastMCP · Prompt Engineering · OpenAI API · Amazon Bedrock · SageMaker |
| **Languages & Frameworks** | Python · FastAPI · TypeScript · React · Next.js |
| **Data, Search & Infrastructure** | PostgreSQL · Redis · Docker · Terraform · AWS (ECS, Lambda, SQS, S3, CloudFront) |
| **Other** | PHP · Symfony · Laravel · React Native |
