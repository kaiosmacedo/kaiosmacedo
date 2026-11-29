<p align="center">
  <img src="assets/banner.svg" alt="Kaio Macedo — Software Engineer · .NET & AI Agents" width="100%" />
</p>

<div align="center">

### Software Engineer · .NET & AI Agents

*AI agents that ship with a spec, tests and a deploy pipeline. Process thinking first, automation second.*

**Backend**

![C#](https://img.shields.io/badge/C%23-0F1114?style=flat-square&logo=dotnet&logoColor=FF7A1A)
![.NET 10](https://img.shields.io/badge/.NET_10-0F1114?style=flat-square&logo=dotnet&logoColor=FF7A1A)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-0F1114?style=flat-square&logo=dotnet&logoColor=FF7A1A)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F1114?style=flat-square&logo=postgresql&logoColor=FF7A1A)
![Docker](https://img.shields.io/badge/Docker-0F1114?style=flat-square&logo=docker&logoColor=FF7A1A)

**AI Engineering**

![RAG](https://img.shields.io/badge/RAG_·_PgVector-FF7A1A?style=flat-square&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-FF7A1A?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![A2A](https://img.shields.io/badge/A2A-FF7A1A?style=flat-square)
![Semantic Kernel](https://img.shields.io/badge/Semantic_Kernel-FF7A1A?style=flat-square)
![Gemini Live](https://img.shields.io/badge/Gemini_Live-FF7A1A?style=flat-square&logo=googlegemini&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-FF7A1A?style=flat-square&logo=langgraph&logoColor=white)

**Delivery**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0F1114?style=flat-square&logo=githubactions&logoColor=FF7A1A)
![OpenSpec](https://img.shields.io/badge/OpenSpec_·_SDD-0F1114?style=flat-square)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-0F1114?style=flat-square&logo=opentelemetry&logoColor=FF7A1A)
![Claude Code](https://img.shields.io/badge/Claude_Code-0F1114?style=flat-square&logo=claude&logoColor=FF7A1A)

[LinkedIn](https://www.linkedin.com/in/kaio-macedo-9692b6151/) · [Selected work](#02--selected-work) · [Engineering focus](#04--engineering-focus) · [Currently exploring](#05--currently-exploring)

</div>

---

## 01 / About

I'm a **software engineer from Niterói, Brazil**, building **AI agents on .NET**: services that read real documents, retrieve from official sources, talk to other agents, and come with the tests and the pipeline to prove they work.

**Backend:** C#, .NET 10 and ASP.NET Core, PostgreSQL, Docker, layered services guarded by architecture tests, OpenTelemetry, and CI/CD.

**AI engineering:** RAG with PgVector, MCP servers and clients, agent-to-agent (A2A) integration, Semantic Kernel and the OpenAI SDK, Gemini Live for voice, and LangGraph.

**Process:** I started in business process improvement, mapping sales processes with BPM/BPMN and automating them with the Microsoft Power Platform (one sales form went from 105 fields to 33). I still build agents the same way: understand the process first, then automate the part that hurts.

**How I work:** spec-driven development with OpenSpec (constitution → spec → plan → tasks → verify), architecture decision records, and Claude Code as a daily engineering tool. I also publish Claude Code skills.

## 02 / Selected work

### AI Agents · .NET — flagship project

#### 01 — [Agente-ECF](https://github.com/kaiosmacedo/Agente-ECF)

**AI Agents · RAG · MCP · A2A**

An AI agent that checks **Brazilian ECF/SPED corporate tax filings**: it recognizes the file, identifies the layout version, validates the structure, and returns a report of inconsistencies with evidence and references to the official manuals. Two ASP.NET Core services: an agent API exposed over REST and A2A, and a RAG API over PostgreSQL + PgVector exposed through MCP.

`C#` · `.NET 10` · `ASP.NET Core` · `PostgreSQL` · `PgVector` · `MCP` · `A2A` · `Semantic Kernel` · `OpenTelemetry` · `Docker` · `Vercel`

**Engineering evidence:** 420+ xUnit tests (in-memory HTTP, PostgreSQL in Testcontainers, architecture rules); CI validates the specs in strict mode, formatting, a warnings-as-errors build, the tests and vulnerable packages; continuous deployment to Vercel; ADRs for hosting, embeddings and stateless MCP; 10 changes delivered through spec → plan → tasks → verify.

```mermaid
flowchart LR
    C["Client agent<br/>or Swagger"] -- "REST · A2A" --> A["Api.Agente<br/>.NET 10"]
    A -- "MCP" --> R["Api.RAG<br/>.NET 10"]
    R --> K[("PostgreSQL + PgVector<br/>official ECF manuals")]
    A --> E[("PostgreSQL<br/>analysis runs")]
```

[Repository](https://github.com/kaiosmacedo/Agente-ECF) · [Live API (Swagger)](https://agente-ecf-agente.vercel.app/swagger)

*Scope note: the first version has no user authentication, so the services accept only synthetic or anonymized data.*

### Voice AI · Process modeling

#### 02 — [BPMN modeler with an AI tutor](https://github.com/niu-tech/bpmn)

**Voice AI · Process Modeling · Simulation** — my final-year (TCC) project

A browser-only BPMN modeler and viewer with token simulation, batch simulation with a heatmap, and a **BPMN tutor you talk to by voice or text** (Gemini Live). The tutor reads what is on the canvas and can create, connect, rename and move elements. Bring-your-own-key: no backend and no stored credentials.

`JavaScript` · `bpmn-js` · `Gemini Live` · `Webpack` · `Docker` · `GitHub Actions` · `GitHub Pages`

**Engineering evidence:** 300 automated assertions that run offline, with no credentials; CI builds a Docker image, runs a smoke test and a screen battery; the voice path is tested end to end by feeding synthesized speech to Chromium as its microphone.

<p align="center">
  <a href="https://niu-tech.github.io/bpmn/">
    <img src="assets/bpmn-modeler.png" alt="BPMN modeler with the AI tutor, showing a pizza-order example process" width="90%" />
  </a>
</p>

[Live demo](https://niu-tech.github.io/bpmn/) · [Repository](https://github.com/niu-tech/bpmn)

### Developer tooling — Claude Code skills (pt-BR)

- **[painel-obsidian](https://github.com/kaiosmacedo/painel-obsidian)** — builds an Obsidian home dashboard from your Kanban boards, calendar, habits and notes, adapted to your own vault.
- **[ligar-pc-pela-alexa](https://github.com/kaiosmacedo/ligar-pc-pela-alexa)** — walks you through turning on a Windows PC from anywhere through Alexa (Wake-on-LAN sent by the Echo) and reaching it remotely.

### In progress (private)

- **MAIA** — a voice-first hub for AI agents in C#: one place to create, customize and talk to your own agents.
- **Agent work kit** — the skills, scripts and rules I run Claude Code with, synced across two machines, with asynchronous hand-offs between them.

## 03 / Learning lab

- **[LangGraph-exercises](https://github.com/kaiosmacedo/LangGraph-exercises)** — the freeCodeCamp LangGraph course: ReAct, RAG and memory agents.

## 04 / Engineering focus

| Focus | Tools and methods |
|:--|:--|
| **Backend services** | C#, .NET 10, ASP.NET Core, REST, OpenAPI, Dapper, Npgsql |
| **AI agents** | RAG, PgVector, MCP, A2A, Semantic Kernel, OpenAI SDK, Gemini Live, LangGraph |
| **Quality** | xUnit, Testcontainers, NetArchTest, OpenTelemetry, structured logs |
| **Delivery** | GitHub Actions, Docker, Vercel, GitHub Pages, Dependabot |
| **Process** | BPM, BPMN, process mapping, Microsoft Power Platform |
| **Way of working** | Spec-driven development (OpenSpec), ADRs, Claude Code |

## 05 / Currently exploring

Agent-to-agent protocols · Local voice models · Agent harnesses · RAG retrieval evaluation

---

<div align="center">

**Spec first. Tests always. Agents that do one job well.**

[Connect on LinkedIn](https://www.linkedin.com/in/kaio-macedo-9692b6151/)

</div>
