<h1 align="center">Dheeraj Bhavsar</h1>

<p align="center">
  <b>AI Architect &amp; Engineering Lead</b> · Agentic AI · LLM systems in production<br/>
  Bengaluru, India
</p>

<p align="center">
  <a href="https://www.dheerajbhavsar.com"><img src="https://img.shields.io/badge/portfolio-dheerajbhavsar.com-000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/bhavsardheeraj/"><img src="https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/dheeraj_bhavsar"><img src="https://img.shields.io/badge/x-000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://stackoverflow.com/users/7688783/dheeraj-bhavsar"><img src="https://img.shields.io/badge/stackoverflow-F58025?style=for-the-badge&logo=stackoverflow&logoColor=white" alt="Stack Overflow" /></a>
  <a href="mailto:dheerajbhavsar940@gmail.com"><img src="https://img.shields.io/badge/email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://lounge.ai/@bhavsardheeraj"><img src="https://lounge.ai/api/badge/bhavsardheeraj" alt="Dheeraj Bhavsar on AI Lounge" height="28"></a>
</p>

---

I build AI that works in production, and the teams that ship it.

Engineering Manager at [QuesttAI](https://questt.ai). I take enterprise AI from the first call to go-live: architecture, pre-sales, build, rollout and hypercare. I still write code every week.

```text
▸ Agentic systems that hold up in production: tools, guardrails, evals first
▸ LLM cost and reliability: model routing, caching, failover
▸ Shipping to enterprises: Nokia · Vodafone Idea · PepsiCo · ZEE5 · AM/NS India
```

## Open source

### [Sluice](https://github.com/BhavsarDheeraj/sluice) · [landing page](https://www.dheerajbhavsar.com/sluice)

A small LLM gateway that spends your free credits first. It pools Claude API accounts, fails over automatically, keeps the prompt cache warm across account switches, and uses a paid provider only as a last resort. Budgets, rate limits, access requests and an audit log. One Go binary and SQLite, self-hosted.

| Benchmark (vs LiteLLM 1.114.2) | Sluice | LiteLLM |
|---|---:|---:|
| Idle memory (RSS) | **23 MiB** | 449 MiB |
| Under load (2,000 req, concurrency 20) | **38 MiB** | 522 MiB |
| Cold start | **17 ms** | 3.4 s |

`Go` · `SQLite` · `OpenAI-compatible API` · `Anthropic` · `OpenAI`

### [Fleet](https://github.com/BhavsarDheeraj/fleet) · [landing page](https://www.dheerajbhavsar.com/fleet)

A control plane for Claude Code logins. It keeps every machine on the account with the most usage left: automatic failover, usage analytics, governance policies, and Slack/Teams alerts. Self-hosted.

`TypeScript` · `Node.js` · `PostgreSQL` · `Docker`

## Selected work

| Project | Result | Role |
|---|---|---|
| [Intelligence Warehouse](https://www.dheerajbhavsar.com/projects/intelligence-warehouse) | Fortune 100 telecom: **96% decision accuracy**, live in **6 weeks** | Early engineer → EM & delivery lead |
| [Email Support Bot](https://www.dheerajbhavsar.com/projects/email-support-bot) | Motilal Oswal: classifies, resolves and escalates email, **90%+ eval accuracy**, live since Dec 2025 | Project lead |
| [Distributor Order Engine](https://www.dheerajbhavsar.com/projects/order-engine) | PepsiCo: AI-assisted distributor ordering, from architecture to pilot hypercare | Technical lead |
| [Morrie](https://www.dheerajbhavsar.com/projects/morrie) | An agent that interviews domain experts and captures how they decide | Engineer → architect |

All case studies: **[dheerajbhavsar.com](https://www.dheerajbhavsar.com)**

## Stack

**AI**   `LangGraph` · `LangChain` · `MCP` · `OpenAI & Claude APIs` · `RAG` · `Knowledge graphs` · `Multi-agent systems` · `Evals` · `Guardrails`

**Backend**   `Python` · `Go` · `TypeScript` · `FastAPI` · `Node.js` · `NestJS`

**Data**   `PostgreSQL` · `SQLite` · `DuckDB` · `MongoDB` · `Redis` · `Neo4j`

**Cloud**   `AWS` · `Azure` · `GCP` · `Docker` · `Kubernetes` · `Terraform`

**Observability**   `Langfuse` · `LangSmith` · `Datadog` · `Grafana` · `Sentry`

**Mobile & realtime**   `iOS (Swift)` · `Flutter` · `WebRTC` · `WebSockets`

## Beyond the code

- Pre-sales and solution architecture across 20+ enterprise accounts. Reworking one client's model mix cut their projected 5-year AI cost by about 40%.
- I built the engineering hiring loop (40+ interviews) and the performance process.
- DevSecOps and compliance: CI/CD, SSO/IAM, SOC 2 and GDPR readiness, InfoSec reviews.
