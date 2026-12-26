<div align="center">

<img width="100%" src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=24&duration=3000&pause=900&color=2F81F7&background=0D1117&center=true&vCenter=true&width=1000&height=80&lines=Computer+Engineering+Student%3BAI+Systems+%26+Developer+Infrastructure%3BOpen+Source+%E2%80%A2+Applied+ML+%E2%80%A2+MCP%3BBuilding+Reliable+Intelligent+Systems" alt="Animated typing introduction" />

### Sahil Mangla · AI Systems · Developer Infrastructure · MLOps

I build AI systems that go beyond demos — from code intelligence and engineering workflows to resilient machine-learning systems.

<p>
  <a href="https://github.com/sahil-mangla">
    <img src="https://img.shields.io/badge/GitHub-sahil--mangla-181717?style=flat-square&logo=github" alt="GitHub" />
  </a>
  <a href="https://linkedin.com/in/sahil-manglaa">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://leetcode.com/u/sahil-mangla/">
    <img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=flat-square&logo=leetcode&logoColor=black" alt="LeetCode" />
  </a>
  <a href="mailto:sahilmangla.official@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

</div>

---

## Engineering Focus

I work across AI engineering, developer infrastructure, applied machine learning, and systems that connect software to the real world. My focus is on understanding how these systems work, building them carefully, and evaluating them under realistic conditions.

- **AI systems & evaluation:** MiniGPT for transformer internals, and benchmark-driven tooling like Self-Healing Tool-Use Arena for OpenAPI/MCP schema auditing, safe auto-patching, and regression-free evaluation.
- **Agentic engineering & reliability:** ATLAS-style workflows with traceability and human approval gates, alongside PayPact's deterministic pre-execution verification for agent payments.
- **Code intelligence & developer tooling:** AST-based analysis, call-graph resolution, static analysis, and tools that help engineers navigate complex codebases.
- **Applied ML & resilience:** TraffiTwin AI and trend-discovery experiments focused on measurable model performance, robust data pipelines, and behavior under failure.
- **Systems, cloud & embedded work:** interactive digital twins, full-stack cloud applications, and embedded hardware/firmware prototypes.

My approach is **understand → implement → experiment → evaluate → refine** — connecting fundamentals with practical engineering and measurable outcomes.

## Open Source Contributions

### [PyTorch — PR #190481](https://github.com/pytorch/pytorch/pull/190481) · **Merged**

Fixed a correctness issue where `torch.nextafter` could return the input unchanged for `bfloat16` on Apple's MPS backend. The contribution addressed floating-point stepping behavior in a GPU backend.

### [AutoGPT — PR #13400](https://github.com/Significant-Gravitas/AutoGPT/pull/13400) · **Merged**

Added schedule-name validation before dispatch in the platform backend so invalid schedule inputs are caught early instead of failing downstream.

### [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) · **Merged**

Worked on call-graph resolution precision and test reliability in a large code-intelligence engine:

- [PR #1128](https://github.com/DeusData/codebase-memory-mcp/pull/1128) — **Merged** · refused `same_module` fallback for import-bound or builtin JS/TS receivers.
- [PR #839](https://github.com/DeusData/codebase-memory-mcp/pull/839) — **Merged** · fixed a locale-dependent number-format assertion in `GraphTab.test.ts`.

### [Lucebox](https://github.com/Luce-Org/lucebox) · **Merged**

- [PR #1189](https://github.com/Luce-Org/lucebox/pull/1189) — normalized CRLF and empty messages in the CI commit check.
- [PR #1212](https://github.com/Luce-Org/lucebox/pull/1212) — documented `LUCE_KVFLASH_MAX_POOL` in `ENVIRONMENT.md`.

I enjoy the engineering work behind subtle correctness bugs: understanding why a system makes the wrong connection, reproducing it, and improving the tests that prevent regressions.

## Featured Work

### 🛠️ [Self-Healing Tool-Use Arena](https://github.com/sahil-mangla/self-heal-tool-use-arena) · [Live demo](https://self-heal-tool-use-arena.vercel.app)

A zero-login benchmark arena that audits messy **OpenAPI 3.x** and **MCP tool schemas** with strict `ajv` + contract validation, maps failures into a clickable heatmap, emits safe auto-patch diffs, and verifies before → after pass-rate deltas.

<p align="center">
  <img src="assets/selfheal-workflow.gif" alt="Self-Healing Tool-Use Arena workflow demonstration" width="700" />
</p>

- Recorded **21/90 (23.3%) → 89/90 (98.9%) (+75.6 pp)** across 3 specs (`billing-openapi`, `deploy-ops-openapi`, `calendar-booking`) and 6 distinct models with **0 regressions** and 48 minimal schema edits.
- Enforces patch safety invariants: valid JSON Schema, preserved `required` fields, and preserved property types.
- Supports instant replay of checked-in real traces and Live BYOK runs (OpenRouter, OpenAI, Anthropic, Gemini).

**Stack:** TypeScript · Next.js · OpenAPI 3.x · MCP · JSON Schema (`ajv`) · Vitest

### 🔐 [PayPact — Agent Payment Integrity Layer](https://github.com/sahil-mangla/PayPact) · [Demo video](https://youtu.be/0PU0UouCmUg)

A deterministic pre-execution verification gate between probabilistic LLM shopping agents and **PayPal Orders v2** — built for the PayPal AI Hackathon 2026.

<p align="center">
  <img src="assets/paypact_workflow.gif" alt="PayPact deterministic payment integrity workflow" width="700" />
</p>

- Binds approved proposals to canonical **SHA-256 fingerprints** and re-checks versioned user policy, revocation, and exact amount before order creation and again immediately before capture.
- Isolates multi-agent spend with per-agent sub-quotas, in-flight budget holds, and `PayPal-Request-Id` idempotency to prevent cross-depletion and duplicate billing.
- Exposes both a REST API (dashboard) and an **MCP server** for external AI agents while keeping approval tokens strictly owner-only.

**Stack:** Python · FastAPI · Next.js · MCP · PayPal Orders v2 · Gemini / Ollama

### 🧭 [ATLAS — AI-Native Engineering Operating System](https://github.com/sahil-mangla/atlas)

A structured engineering workflow that turns project ideas into traceable research, plans, architecture decisions, and evaluation artifacts.

<p align="center">
  <img
    src="https://raw.githubusercontent.com/sahil-mangla/sahil-mangla/main/assets/atlas-workflow.gif"
    width="92%"
    alt="Conceptual animation of the ATLAS engineering workflow from research through human approval"
  />
  <br/>
  <sub><i>Conceptual visualization — illustrates the workflow, not a live application recording.</i></sub>
</p>

- Built dedicated research, planning, and workflow subsystems with explicit human approval gates.
- Designed a versioned contract and adapter layer for a shared core across AI providers and client surfaces.
- Completed 17 development phases and a full-repository audit that fixed 27 issues across seven dependency-ordered batches.

**Stack:** Python · Pydantic · AI provider adapters · Workflow design · Observability

### 🚦 [TraffiTwin AI — Self-Healing Traffic Digital Twin](https://github.com/sahil-mangla/TraffiTwin-AI) · [Live demo](https://traffitwin-ai.web.app)

A traffic digital twin designed to preserve network observability when sensors fail or telemetry goes missing.

<p align="center">
  <img src="assets/traffitwin-recovery.gif" alt="TraffiTwin AI sensor recovery demonstration" width="700" />
</p>

- Built a multi-agent pipeline for health monitoring, data reconstruction, and digital-twin updates.
- Evaluated a spatio-temporal LightGBM model on METR-LA: **2.48 mph MAE** and **6.06% MAPE**.
- Reported **97% observability under 40% simulated sensor failures** in the project's evaluation.

**Stack:** Python · TypeScript · LightGBM · Spatio-temporal ML · Multi-agent systems

### 📈 [Trend Discovery Engine](https://github.com/sahil-mangla/trend-discovery-engine)

An NLP-based technology intelligence platform that identifies and forecasts emerging topics from Hacker News discussions.

<p align="center">
  <img src="assets/trend-discovery.gif" alt="Trend Discovery Engine demonstration" width="700" />
</p>

- Clustered 2,000+ discussions into 85 semantic topics using embeddings and density-based clustering.
- Built forecasting experiments with Linear Regression, XGBoost, and LSTM, tracked with MLflow.
- Added Gemini-powered summaries to make discovered trends easier to explore.

**Stack:** Python · PyTorch · Sentence Transformers · UMAP · HDBSCAN · XGBoost · MLflow

### 🌕 [DustShield — Electrodynamic Dust Shield Digital Twin](https://github.com/sahil-mangla/Dust-Shield) · [Live demo](https://dust-shield.vercel.app)

An interactive 3D simulation and operations dashboard for a lunar electrostatic dust-clearing concept, paired with embedded hardware work.

<p align="center">
  <img src="assets/dustshield-simulation.gif" alt="DustShield 3D simulation demonstration" width="700" />
</p>

- Simulated traveling-wave dust-clearing behavior across angled solar-panel surfaces.
- Modeled dust coverage and solar transmission to estimate power recovery.
- Designed two PCBs and developed ESP32-C3 firmware for the electrode-sequencing system.

**Stack:** Three.js · JavaScript · C++/Arduino · ESP32-C3 · PCB design

## Technologies

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,c,cpp,java,js,ts,postgres,docker,fastapi,nextjs,pytorch,git,github,linux,gcp,firebase,vercel" alt="Technology icons" />
</p>

| Area | Tools & concepts |
|---|---|
| **Languages** | Python, C/C++, Java, JavaScript, TypeScript, SQL |
| **AI & ML** | PyTorch, scikit-learn, LightGBM, XGBoost, Sentence Transformers, HDBSCAN, UMAP |
| **AI systems** | MCP, OpenAPI / JSON Schema (`ajv`), provider adapters, agent workflows, evaluation, human-in-the-loop design |
| **Code intelligence** | ASTs, tree-sitter, call graphs, static analysis, test-driven debugging |
| **Backend & data** | FastAPI, Next.js, PostgreSQL, SQL Server, Oracle, T-SQL, PL/pgSQL |
| **Cloud, MLOps & tooling** | Google Cloud (GCP), Firebase, MLflow, Docker, GitHub Actions, Hugging Face, Vercel |
| **Embedded & simulation** | Three.js, ESP32-C3, C++/Arduino, PCB prototyping |

## Recognition

- 🥇 **1st Place** — International AI for Sustainability Challenge, 2026
- 🥉 **2nd Runner-Up** — Bharatiya Antariksh Hackathon (ISRO), 2026
- 🌟 **Top 100** — Google AI Agent Builder, 2026

## GitHub Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=sahil-mangla&theme=github_dark" />
    <img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=sahil-mangla&theme=default" alt="GitHub statistics" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sahil-mangla&theme=github_dark" />
    <img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sahil-mangla&theme=default" alt="Most used languages" />
  </picture>
</div>

---

<div align="center">

**One Contribution at a time, Grind.**

[GitHub](https://github.com/sahil-mangla) · [LinkedIn](https://linkedin.com/in/sahil-manglaa) · [LeetCode](https://leetcode.com/u/sahil-mangla/)

</div>
