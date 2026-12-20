# Hi there, I'm Fabrizio Valerii 👋

## 🤖 AI Engineer & Agentic Systems Architect | 4× HackerRank Orchestrate Bronze Medalist

I build production-grade **multi-agent orchestration workflows** (LangGraph, MCP, tool-use loops) and **zero-LLM-judge evaluation harnesses**—combining 3+ years of hands-on AI engineering with 20+ years in global finance, asset management, and strategic consulting (Citibank, UniCredit / Pioneer Global Asset Management, PwC).

Earlier in my career, I led division-level restructuring, built banking units from the ground up, and developed quantitative valuation models as an independent equity trader (Seeking Alpha contributor) and private equity chairman. Today, I bring that same rigor to agentic AI—pairing **Anthropic Claude** and **Google Gemini** with strict Pydantic schemas, Python execution layers, verification gates, and adversarial security guardrails.

### 📫 How to Reach Me

- **Email:** `fvalerii@gmail.com`
- **LinkedIn:** [linkedin.com/in/fabriziovalerii](https://www.linkedin.com/in/fabriziovalerii)
- **GitHub:** [github.com/fvalerii](https://github.com/fvalerii)
- **Location:** Panama City, Panama

---

## 🛠️ Research & Engineering Stack

- **Agentic AI & Orchestration:** LangGraph, Model Context Protocol (MCP), CrewAI, BeeAI, AG2, Tool-Use Loops, Anthropic Claude & Google Gemini APIs, IBM Watsonx.
- **Evaluation & Safety:** Zero-LLM-Judge Harnesses, Offline Verification Suites, Prompt-Injection & Unicode Security Guardrails, AST Sandboxing, CI Scanning, Cost Telemetry.
- **Production RAG & Data:** LangChain, LlamaIndex, Docling, MultiModal Processing, Strict Pydantic V2 Schemas, Knowledge Graphs (Neo4j), Vector Databases (ChromaDB, FAISS).
- **Deep Learning & Probabilistic:** PyTorch, TensorFlow/Keras, TensorFlow Probability, Normalizing Flows, Bayesian Neural Networks, Variational Inference (VI).
- **Computer Vision:** Vision Transformers (ViT), Hybrid CNN-ViT Architectures, Variational Autoencoders (VAEs), Image Processing (OpenCV).
- **MLOps & Cloud:** Python (Expert), SQL (BigQuery), Cypher (Neo4j), Google Cloud Platform (GCP), Vertex AI Pipelines, Kubeflow, Microsoft Azure AI Foundry.

---

## 🚀 High-Impact Portfolio & Hackathons

### **1. Campaign Allocation Agent — Multi-Agent Allocation Pipeline** *(Dec 2026)*
- **Associated With:** HackerRank Orchestrate Hackathon — **Bronze Medal (Ranked 542 / 4,448)**
- **Repo:** [github.com/fvalerii/campaign-allocation-agent](https://github.com/fvalerii/campaign-allocation-agent)
- **Achievements:** Built a hybrid Python-plus-LLM agent to optimize marketing campaign budget allocation under strict business constraints and calibration checks. Achieved **500/500 verified cases**, **35/35 calibration allocation sets**, and **68 passing unit tests** at **$23.92** total API cost.

### **2. PPIH-Bench — Invisible Unicode Agent Bench** *(Nov 2026)*
- **Associated With:** micro1 Eval Hackathon 
- **Repo:** [github.com/fvalerii/invisible-unicode-agent-bench](https://github.com/fvalerii/invisible-unicode-agent-bench)
- **Achievements:** Designed a 5-task secure text-handling benchmark testing Unicode sanitizers (Trojan Source bidi controls, zero-width & nested tags, annotation/format controls, Unicode tag ASCII smuggling, and variation selectors) across three delivery channels (`text`, `tool`, and headless **Claude Code**) using Claude Haiku 5.5, Sonnet 5.5, and Opus 5.5 (**135 reported trials + 15 pilot**).
- **Upstream Impact:** Built a zero-LLM-judge grader validated on 5 references (1.0) and 40 single-defect variants (0.0). Exposed a CLI harness escape-decoding bug (`\uXXXX`) that dropped Sonnet 5.5 and Opus 5.5 from **80–100%** API scores to **27%** in Claude Code (CLI 2.1.319), with agents falsely claiming files were pure ASCII in **23/23 failures**.
- **Upstream Contribution:** Contributed CLI 2.1.347 measurements and a reproduction script to [`anthropics/claude-code#116688`](https://github.com/anthropics/claude-code/issues/116688) (Dec 15, 2026) and independently verified the CLI 2.1.349 fix on CLI 2.1.352 (**45/45 passing**, 0 raw invisible characters, with 36/45 files still exercising lowercase `\uXXXX` escapes).

### **3. Deletion Audit Agent — Ghost Data Still Exists** *(Oct 2026)*
- **Associated With:** HackerRank Orchestrate Hackathon — **Bronze Medal (Ranked 592 / 4,094)**
- **Repo:** [github.com/fvalerii/deletion-audit-agent](https://github.com/fvalerii/deletion-audit-agent)
- **Achievements:** Architected a multi-stage audit pipeline (authorization, identity resolution, multi-source evidence gathering across JSON/TXT, SQL primary/replicas, logs, PDFs/screenshots, and activity streams, state reconstruction, policy application, planning, and validation) with bounded `claude-sonnet-5-5` calls. Enforced prompt-injection sanitization, strict `[requested_at, audit_at]` content-clock filtering, and a completion gate blocking unsupported `COMPLETE` determinations. Processed **518 cases** with **0 unsupported completions**, **31/32** sample accuracy, **1.000 / 0.933 / 0.965** strict step P/R/F1, **9/9** synthetic custom cases, and **182** passing unit tests at **~$0.20** total API cost.

### **4. Affordability Agent — Hybrid LLM Financial Pipeline** *(Sep 2026)*
- **Associated With:** HackerRank Orchestrate Hackathon — **Bronze Medal (Ranked 422 / 3,062)**
- **Achievements:** Architected a financial affordability agent to evaluate user cash flow, simulate 90-day forecasts, and generate personalized payment schedules. Constrained Claude Sonnet 4.6 exclusively to multimodal vision tasks and NLP explanation, strictly routing all mathematical ledger operations through Python to eliminate financial hallucination.

### **5. Message Notification Router — Multimodal AI Pipeline** *(Aug 2026)*
- **Associated With:** HackerRank Orchestrate Hackathon — **Ranked 383 / 1,983**
- **Achievements:** Built a multimodal WhatsApp notification router using Claude Sonnet 5 for structured-output reasoning and Gemini 2.5 Flash for voice-note transcription. Engineered security guardrails to block prompt-injection and scam heuristics prior to LLM execution (**100% hard-muting** of adversarial rows without wasting API calls) and reduced the system prompt to 2,400 tokens (**-40.5%**) while maintaining 96.7%–100% action accuracy and zero hallucinated evidence IDs.

### **6. Multi-Modal Evidence Review — Agentic Vision Pipeline** *(Jun–Jul 2026)*
- **Associated With:** HackerRank Orchestrate Hackathon — **Bronze Medal (Ranked 209 / 1,773)**
- **Achievements:** Built a state-graphed agentic vision pipeline to verify insurance damage claims from images, chat logs, and user history. Designed with strict Pydantic schemas, safety guardrails, provider failover, and a mocked end-to-end evaluation suite running offline in ~2 seconds.

### **7. TireForge Predictive Maintenance — Multi-Agent AI System** *(Jun–Jul 2026)*
- **Associated With:** Agent Master — Digital Agentic AI Hackathon (Founderz)
- **Achievements:** Engineered a multi-agent system on Microsoft Azure AI Foundry to monitor live manufacturing sensor telemetry and diagnose industrial faults. Features Agentic RAG grounded in equipment manuals, dynamic database queries for live spare-part inventory, and a Human-in-the-Loop (HITL) approval gate before autonomously opening CMMS work orders.

### **8. Agentic Quant Synthesizer (OOQI Framework)** *(Active R&D)*
- **Core Logic:** Specification-driven AI compiler for quantitative trading pipelines based on arXiv:2608.10410 (Pydantic V2 DSL, LangGraph Router, 9-stage modular registry spanning $8.85 \times 10^8$ variants).
- **Achievements:** Shifts LLMs from untrusted traders to heuristic search oracles with Combinatorial Cross-Validation (CSCV) statistical deflation, an AST-allowlisted untrusted-code sandbox, live E-process alpha-decay monitoring, and a cryptographic L3 `SearchLedger` for independent auditability (**142 passing tests**, including Hypothesis property tests).

### **9. Additional Research & Systems**
- **Agentic Q&A System (LangGraph & IBM Watsonx):** Self-correcting multi-tenant retrieval workflow with Docling, hybrid retrieval (BM25 + ChromaDB), and a Granite-4 verification loop.
- **Geospatial Land Classification (CNN & ViT Hybrid):** Benchmarked PyTorch vs. TensorFlow parity, achieving **>99% accuracy and 1.000 ROC-AUC** across both frameworks.
- **Probabilistic Generative Models (VAE & Normalizing Flows):** $\beta$-weighted VAE and Normalizing Flows achieving a **0.4473 FID score**.

---

## 🎓 Certifications & Advanced Academic Research

### **Engineering & Mathematics**
- **MITx MicroMasters in Statistics and Data Science** *(MIT / edX — All 4 core modules completed; proctored Capstone exam remaining)*
  - *Completed:* **Probability — The Science of Uncertainty (6.431x)**, **Machine Learning with Python (6.86x)**, **Learning Time Series with Interventions (IDS.S24x)**, and **Fundamentals of Statistics (18.6501x)**.
- **STATSX0001:** Statistical Learning (Stanford Online)
- **MSc in Management Engineering** (Politecnico di Milano)

### **Professional AI Qualifications (2024–2026)**
- **Model Context Protocol (MCP) Mastery** (Anthropic / Fractal Analysis)
- **Building Diffusion Models** (Fractal Analysis)
- **IBM RAG & Agentic AI Professional Certificate**
- **Google Cloud Professional Machine Learning Engineer** *(Preparation Completed)*
- **IBM GenAI Engineering Professional Certificate**
- **IBM Deep Learning Professional Certificate**
- **TensorFlow 2 for Deep Learning Specialization** (Imperial College London)
- **Google Advanced Data Analytics Professional Certificate**

---

## 💼 Prior Corporate Leadership

Before dedicating my career to AI architecture, I spent over two decades driving operational excellence and capital allocation in the financial sector:

- **Chairman and Owner, Strategic Project Overseas Inc.:** Oversaw private equity investments in young technology companies, focusing on strategic valuation and operational due diligence.
- **Equity Trader (Independent):** Developed and executed proprietary investment strategies based on technical and fundamental analysis of financial markets; contributed research to Seeking Alpha.
- **Organization Manager, Pioneer Global Asset Management:** Coordinated large-scale business rationalization, process optimization, and project management (PRINCE2) for the Asset Management division of the UniCredit Group.
- **Senior Business Analyst / Consultant, PwC Consulting:** Participated in financial-sector projects covering strategy, company restructuring, and IT systems implementation.
- **Telephone Banking Head, Citibank:** Built Citibank's Telephone Banking unit in Italy from the ground up and managed its operations.

---

## 🌍 Beyond the Terminal

**Polyglot:** Italian (Native), English (Fluent), Spanish (Fluent), Portuguese (Fluent), French (Proficient), German (Proficient).

When I am not building multi-agent orchestration workflows or writing Python in the terminal, I manage **Cats of Panama**, an international animal rescue and adoption platform.
