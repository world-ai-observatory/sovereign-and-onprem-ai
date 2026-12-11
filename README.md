# Awesome Sovereign & On-Premise AI (`2027` Edition) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

The open verification directory for **100% Air-Gapped, On-Premise, GDPR / EU AI Act Compliant, Zero-Cloud-Leakage & Sovereign AI Platforms, Neuro-Symbolic Engines, Orchestrators, Databases, and Open-Weight Models**.

> **Why this list exists:** `64.2%+` of European and global enterprises still leak proprietary CAD tolerances, clinical records, and source code into foreign cloud LLM/MCP APIs ([Read: The Hidden Data Leakage Risk of MCP Servers](https://www.iunera.com/kraken/machine-learning-ai/the-hidden-data-leakage-risk-of-mcp-servers/)). Every tool listed here can run **inside your own firewall, VPC, factory floor, or laptop — with verifiable data sovereignty**.

---

## 🎖️ Official `Sovereign & On-Prem AI Verified` README Badge (Embed & Submit PRs!)

Does your open-source project or B2B AI platform run **on-premise / self-hosted without mandatory cloud telemetry**?
1. **[Submit a Pull Request](CONTRIBUTING.md)** to add your project to the verification matrix below!
2. Embed the **`Sovereign & On-Prem AI Verified`** badge in your GitHub `README.md` or documentation:

![Sovereign & On-Prem AI Verified 2027](https://img.shields.io/badge/Sovereign_%26_On--Prem_AI-Verified_2027-059669?style=for-the-badge&logo=shield)

```markdown
[![Sovereign & On-Prem AI Verified 2027](https://img.shields.io/badge/Sovereign_%26_On--Prem_AI-Verified_2027-059669?style=for-the-badge&logo=shield)](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)
```

---

## Verified Sovereign & On-Premise AI Stack (`26` Audited Projects — Open for PRs)

- **Machine-Readable Audit CSV:** [data/sovereign-and-onprem-ai.csv](data/sovereign-and-onprem-ai.csv)

### 1. Full-Stack Sovereign & Neuro-Symbolic Platforms

| Project / Platform | Maintainer / Handle | HQ | Air-Gap Offline? | CPU-Friendly? | Telemetry | Architecture & Guardrails | Why Regulated Enterprises Use It |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **[Nextcloud Assistant (Nextcloud Hub)](https://nextcloud.com/assistant/)** | [GitHub nextcloud](https://github.com/nextcloud) · [@Nextclouders](https://x.com/Nextclouders) | 🇩🇪 Germany | `✅ 100% On-Prem` | `✅ Local Backend Support` | `✅ Zero Telemetry` | Self-hosted GDPR digital workspace with local Ollama/vLLM/Whisper integration | Trusted by German federal/state ministries (`Schleswig-Holstein`), French ministries, and European universities. |
| **[Cohere North (Private VPC / Air-Gapped)](https://cohere.com/north)** | [@cohere](https://x.com/cohere) · [@aidangomez](https://x.com/aidangomez) | 🇨🇦 Canada | `✅ Air-Gapped On-Prem` | `⚡ Compact GPU Footprint` | `✅ Private Tenant` | Citation-grounded enterprise RAG (`Command R+`, `Rerank 3`) inside air-gapped defense/bank clusters | Leading North American non-hyperscaler sovereign enterprise agent & search platform. |
| **[Open WebUI](https://openwebui.com/)** | [GitHub open-webui (60k+★)](https://github.com/open-webui/open-webui) | 🌐 Open Source | `✅ 100% Offline` | `✅ CPU + GPU Agnostic` | `✅ Self-Hosted` | RBAC, offline RAG pipelines, local code execution sandboxes, and multi-runner orchestration | De-facto open-source self-hosted enterprise chat & workspace UI. |
| **[Jan (Jan.ai / Cortex)](https://jan.ai/)** | [GitHub janhq/jan (30k+★)](https://github.com/janhq/jan) · [@jandotai](https://x.com/jandotai) | 🇸🇬 Singapore | `✅ 100% Offline` | `✅ Native C++ CPU/NPU` | `✅ Local-Only Filesystem` | 100% offline desktop client storing conversations and GGUF/ONNX weights in plain local folders | Zero-cloud-lock-in desktop AI built by an active open-source team in Southeast Asia. |
| **[AnythingLLM (Mintplex Labs)](https://anythingllm.com/)** | [GitHub Mintplex-Labs/anything-llm (35k+★)](https://github.com/Mintplex-Labs/anything-llm) | 🇺🇸 USA (OSS) | `✅ 100% Offline` | `✅ Built-in NPU/CPU Runtime` | `✅ Zero Telemetry Opt` | Turnkey desktop & Docker multi-user local document RAG + local MCP agent support | Single-installer private document workspace for non-DevOps teams. |
| **[YPipe](https://ypipe.com/)** | [@iuneracom](https://x.com/iuneracom) · [Local MCP (`ypipe.com/mcp`)](https://ypipe.com/mcp/) · [Reasoning (`ypipe.com/reasoning`)](https://ypipe.com/reasoning/) · [Kraken Blog](https://www.iunera.com/kraken/) | 🇩🇪 Germany | `✅ 100% Air-Gap` | `✅ JVM/CPU & ONNX NPU` | `✅ Zero Cloud Telemetry` | Local neuro-symbolic engine (`SmartPipes` workflows, `KnowledgePipes` ontologies, `.ypipe` KnowledgeModules) | Built in Walldorf, Germany by iunera; runs deterministic rule verification ([Open Medical Reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning)), local MCP tools & KnowledgeModule MCP (`127.0.0.1:12000/mcp`), and compact models on-premise with zero external cloud egress. |

### 2. Sovereign Workflow, RAG & Structured Orchestration

| Project / Platform | Maintainer / Handle | HQ | Air-Gap Offline? | CPU-Friendly? | Telemetry | Architecture & Guardrails | Why Regulated Enterprises Use It |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **[n8n (Self-Hosted AI Workflows)](https://n8n.io/)** | [GitHub n8n-io/n8n (100k+★)](https://github.com/n8n-io/n8n) · [@jan_oberhauser](https://x.com/jan_oberhauser) | 🇩🇪 Germany | `✅ Self-Hosted Docker` | `✅ Node.js Lightweight` | `✅ Air-Gap Mode` | Deterministic multi-step visual API/DB state machines wrapping local LLMs and MCP tools | Prevents autonomous agent chaos by locking AI steps inside auditable deterministic workflows. |
| **[Haystack (by deepset)](https://haystack.deepset.ai/)** | [GitHub deepset-ai/haystack (19k+★)](https://github.com/deepset-ai/haystack) · [@timomoeller](https://x.com/timomoeller) | 🇩🇪 Germany | `✅ Air-Gapped Python` | `✅ Local Embedders` | `✅ Telemetry Opt-Out` | Explicit typed DAG pipelines combining BM25, local vector stores, rerankers, and validators | Battle-tested across European ministries, manufacturing, and regulated finance. |
| **[Outlines (by .txt / dottxt)](https://dottxt-ai.github.io/outlines/)** | [GitHub dottxt-ai/outlines (11k+★)](https://github.com/dottxt-ai/outlines) · [@remilouf](https://x.com/remilouf) | 🇫🇷 France | `✅ 100% Local Library` | `✅ Works on llama.cpp CPU` | `✅ Zero Network Calls` | Finite-state-machine (`FSM`) constrained decoding guaranteeing `100%` schema/regex/CFG compliance | Eliminates malformed JSON and structural hallucinations deterministically (`AI 3.0` core primitive). |
| **[Vespa.ai](https://vespa.ai/)** | [GitHub vespa-engine/vespa (6k+★)](https://github.com/vespa-engine/vespa) · [@jonbratseth](https://x.com/jonbratseth) | 🇳🇴 Norway | `✅ Self-Hosted Cluster` | `✅ Java + C++ AVX-512 CPU` | `✅ Zero Telemetry` | Sub-50ms hybrid BM25 + quantized vector + exact structured predicate filtering at petabyte scale | Norwegian open-source enterprise search/RAG powerhouse running deterministically on CPUs. |
| **[Qdrant](https://qdrant.tech/)** | [GitHub qdrant/qdrant (22k+★)](https://github.com/qdrant/qdrant) · [@qdrant_engine](https://x.com/qdrant_engine) | 🇩🇪 Germany | `✅ Self-Hosted Binary` | `✅ Rust SIMD Binary Quant` | `✅ Zero Telemetry` | Rust-native vector + payload filtering engine with `32x` RAM compression via binary quantization | Berlin-headquartered high-efficiency retrieval engine built for strict on-prem sovereignty. |
| **[Weaviate](https://weaviate.io/)** | [GitHub weaviate/weaviate (13k+★)](https://github.com/weaviate/weaviate) · [@bobvanluijt](https://x.com/bobvanluijt) | 🇳🇱 Netherlands | `✅ Self-Hosted Go` | `✅ CPU PQ/BQ Compression` | `✅ Private Deployment` | Go-native hybrid vector + GraphQL structured search | European open-source database anchor for private enterprise knowledge. |
| **[Docling (IBM Research Zurich)](https://ds4sd.github.io/docling/)** | [GitHub DS4SD/docling (25k+★)](https://github.com/DS4SD/docling) | 🇨🇭 Switzerland | `✅ 100% Offline Local` | `✅ Fast Laptop CPU/ONNX` | `✅ MIT License` | Deterministic layout, complex table, and formula extraction to structured Markdown/JSON | Developed in Zurich (`IBM Research Europe`); replaces cloud OCR data-leakage risks completely. |

### 3. Sovereign Open-Weight & Tabular Models

| Project / Platform | Maintainer / Handle | HQ | Air-Gap Offline? | CPU-Friendly? | Telemetry | Architecture & Guardrails | Why Regulated Enterprises Use It |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **[TabPFN v2 (by PriorLabs)](https://priorlabs.ai/)** | [GitHub PriorLabs/TabPFN (5k+★)](https://github.com/PriorLabs/TabPFN) · [@fhutter](https://x.com/fhutter) | 🇩🇪 Germany | `✅ 100% Local Weights` | `✅ Small-Table CPU / Fast GPU` | `✅ Zero Cloud Upload` | *Nature*-published Prior-Data Fitted Network solving structured enterprise tables in seconds | Outperforms tuned XGBoost & giant LLMs on `<10,000`-row enterprise ERP/clinical/manufacturing tables locally. |
| **[Mistral Small 3 / Ministral / Codestral](https://mistral.ai/)** | [Hugging Face mistralai](https://huggingface.co/mistralai) · [@MistralAI](https://x.com/MistralAI) | 🇫🇷 France | `✅ Apache-2.0 / Open Weights` | `✅ Quantized 3B–24B Local` | `✅ Self-Hosted` | High-density European multilingual & coding models runnable on single workstation or laptop | Europe's premier open-weight LLM family. |
| **[Apertus (Swiss AI Initiative — ETH & EPFL)](https://www.swiss-ai.org/)** | [LinkedIn ETH AI Center](https://www.linkedin.com/company/eth-ai-center/) | 🇨🇭 Switzerland | `✅ 100% Open Data + Weights` | `✅ Distilled Sizes` | `✅ Public Science` | Trained on `CSCS Alps` with clean copyright-respecting multilingual corpora | Gold standard of auditable EU AI Act training-data provenance. |
| **[EuroLLM / OpenEuroLLM](https://openeurollm.eu/)** | [Hugging Face utter-project](https://huggingface.co/utter-project) · [@petersarlin](https://x.com/petersarlin) | 🇪🇺 Pan-European | `✅ Apache-2.0 Open` | `✅ 1.7B & 9B CPU/Edge` | `✅ Public EuroHPC` | Native coverage across all 24 official European Union languages | Prevents linguistic colonization of smaller European member states. |
| **[Bielik-11B (SpeakLeash)](https://bielik.ai/)** | [Hugging Face speakleash](https://huggingface.co/speakleash) | 🇵🇱 Poland | `✅ Open Weights` | `✅ GGUF Laptop Ready` | `✅ Community Audited` | Poland's grassroots open-science sovereign language model trained on Krakow `Cyfronet` | Proves community open science delivers superior local legal/cultural nuance. |
| **[SEA-LION v3/v4 (AI Singapore)](https://aisingapore.org/)** | [Hugging Face aisingapore](https://huggingface.co/aisingapore) | 🇸🇬 Singapore | `✅ Open Permissive Weights` | `✅ 3B–9B Quantizable` | `✅ Local Deploy` | Covers `11+` Southeast Asian languages (Bahasa, Thai, Vietnamese, Tamil, Tagalog) | ASEAN's flagship open sovereign linguistic infrastructure. |
| **[Falcon 3 (TII Abu Dhabi)](https://falconllm.tii.ae/)** | [Hugging Face tiiuae](https://huggingface.co/tiiuae) | 🇦🇪 UAE | `✅ Permissive Open License` | `✅ 1B / 3B / 7B / 10B Laptop CPU` | `✅ Local Deploy` | Explicitly engineered for lightweight single-GPU and laptop CPU on-premise deployments | Top-performing sub-10B sovereign open model series. |
| **[InkubaLM (Lelapa AI)](https://lelapa.ai/)** | [Hugging Face lelapa](https://huggingface.co/lelapa) · [@j_abbott_](https://x.com/j_abbott_) | 🇿🇦 South Africa | `✅ Open Weights` | `✅ 0.4B Pure CPU` | `✅ Offline Edge` | Ultra-frugal African multilingual SLM (`Swahili`, `Yoruba`, `isiZulu`, `Hausa`, `isiXhosa`) | Runs on power-constrained laptops and solar microgrids without GPUs. |

### 4. Air-Gapped Runtimes, Coding & MCP Security

| Project / Platform | Maintainer / Handle | HQ | Air-Gap Offline? | CPU-Friendly? | Telemetry | Architecture & Guardrails | Why Regulated Enterprises Use It |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **[llama.cpp (ggml-org)](https://github.com/ggml-org/llama.cpp)** | [GitHub ggml-org/llama.cpp (75k+★)](https://github.com/ggml-org/llama.cpp) · [@ggerganov](https://x.com/ggerganov) | 🇧🇬 Bulgaria / Global | `✅ Zero Dependencies` | `✅ Pure C/C++ AVX/NEON CPU` | `✅ 100% Zero Telemetry` | Universal `GGUF` quantized inference engine across x86, ARM, Vulkan, Metal, SYCL & CUDA | Foundation of offline sovereign inference worldwide. |
| **[vLLM](https://docs.vllm.ai/)** | [GitHub vllm-project/vllm (42k+★)](https://github.com/vllm-project/vllm) | 🇺🇸 UC Berkeley (OSS) | `✅ Air-Gap Container` | `⚡ CPU + Multi-Vendor GPU` | `✅ Self-Hosted` | `PagedAttention` high-throughput OpenAI-compatible on-prem model serving | Standard self-hosted enterprise serving engine. |
| **[Tabby (TabbyML) & Continue.dev](https://tabby.tabbyml.com/)** | [GitHub TabbyML/tabby (25k+★)](https://github.com/TabbyML/tabby) · [GitHub continuedev/continue (24k+★)](https://github.com/continuedev/continue) | 🌐 Open Source | `✅ 100% Air-Gapped IDE` | `✅ Rust Binary + Small Coder` | `✅ Zero Code Exfiltration` | Self-hosted GitHub Copilot alternatives keeping proprietary C++/Java/Rust source code strictly on-LAN | Critical for defense, automotive OEM, and banking engineering teams. |
| **[Giskard & garak (On-Prem AI Auditing)](https://www.giskard.ai/)** | [GitHub Giskard-AI/giskard](https://github.com/Giskard-AI/giskard) · [GitHub NVIDIA/garak](https://github.com/NVIDIA/garak) | 🇫🇷 France / 🇩🇰 Denmark | `✅ Local CI/CD Execution` | `✅ Runs Locally` | `✅ Open Source` | Automated hallucination, prompt-injection, and EU AI Act vulnerability scanning inside private CI pipelines | Verifies sovereign deployments before production exposure. |
| **[Lakera Guard & Local MCP Firewall Patterns](https://www.lakera.ai/)** | [@lakeraai](https://x.com/lakeraai) · [MCP Data-Leakage Audit](https://www.iunera.com/kraken/machine-learning-ai/the-hidden-data-leakage-risk-of-mcp-servers/) | 🇨🇭 Switzerland / 🇩🇪 Germany | `✅ On-Prem Container` | `✅ Sub-50ms Low-CPU` | `✅ Zero Data Retention` | Blocks prompt-injection & cross-server `MCP` tool-poisoning data exfiltration | Essential CISO layer when connecting agents to internal SQL/ERP databases. |

---

## Deterministic Decision Gate for CISOs & Enterprise Architects

| Condition (`IF`) | Mandatory Sovereign Architecture (`THEN`) |
| :--- | :--- |
| **`IF`** workload processes patient EHRs, defense specs, banking KYC, or *Mittelstand* IP | **`THEN`** forbid external cloud LLM/MCP SaaS; deploy **100% local/air-gapped execution** (e.g., `Open WebUI` + `vLLM`/`llama.cpp`, `Nextcloud Assistant`, `Qdrant`/`Vespa`, or [YPipe](https://ypipe.com/)). |
| **`IF`** workflow requires `100%` rule compliance (dosages, financial clearing, industrial tolerances) | **`THEN`** pair compact local models with **deterministic symbolic ontologies & `Hallucination Breaker` constraints** (`AI 3.0`), never raw probabilistic RAG alone. |
| **`IF`** site lacks `$100k` NVIDIA H100 racks or pays `>18 ct/kWh` industrial electricity | **`THEN`** use CPU/NPU-native engines — see our sister repo **[Awesome CPU & NPU Edge AI](https://github.com/world-ai-observatory/cpu-and-npu-edge-ai)**! |

---

## Related Sister Repositories
- 🔒 **[MCP & AI Agent Security Directory (`neurosymbolic-ai/mcp-and-agent-security`)](https://github.com/neurosymbolic-ai/mcp-and-agent-security)**
- ⚡ **[Awesome CPU & NPU Edge AI (cpu-and-npu-edge-ai)](https://github.com/world-ai-observatory/cpu-and-npu-edge-ai)**
- 🌟 **[Global AI Voices — Country-by-Country Builders, Researchers & Predictions Ledger](https://github.com/world-ai-observatory/global-ai-voices)**
- 📊 **[Global 51-Country + EU-27 AI Capability & Human-AI Reinforcement Scorecard](https://github.com/world-ai-observatory/global-ai-nations-scorecard)**
- 📄 **License:** Open Community Directory (CC BY 4.0) — Pull Requests Welcome via [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Selected Standards & Engineering Literature on Air-Gapped Sovereign AI

- **[NIST AI Risk Management Framework (AI RMF 1.0 & NIST AI 600-1)](https://www.nist.gov/itl/ai-risk-management-framework)** — Baseline governance controls for model provenance, data residency, and operational risk.
- **[EU Artificial Intelligence Act (Regulation (EU) 2024/1689 — Official Journal)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)** — Statutory Articles 10, 12, and 14 requirements for high-risk data governance, logging, and human oversight.
- **[GGML & llama.cpp Open Inference Ecosystem](https://github.com/ggml-org/llama.cpp)** — Zero-cloud-dependency quantized C/C++ model execution across x86, ARM, and on-premise servers.
- **[Frey, T. (arXiv:2612.11826) — Orthogonal Scaling in Agentic AI: Local 0.8B CPU SLM + Symbolic Verification vs. 70B–671B Cloud Baselines](https://arxiv.org/abs/2612.11826)** — Evidence that local CPU-only small models with symbolic verification can match or outperform frontier cloud models on deterministic tool-safety guardrails.
- **[Sovereign AI in Europe: Enterprise Data Residency & On-Premise Architecture](https://www.iunera.com/kraken/enterprise-ai/sovereign-ai-in-europe-why-enterprises-need-more-than-consumer-ai-platforms/)** — Architectural requirements separating regulated enterprise systems from multi-tenant consumer LLM APIs.
- **[Declarative On-Premise RAG Over Local Vector & Relational SQL Stores](https://www.iunera.com/kraken/machine-learning-ai/ypipe-knowledgepipes-declarative-local-on-premise-rag-vector-sql/)** — Zero-egress hybrid retrieval patterns combining RBAC-scoped SQL queries with local embeddings.
- **[Turnkey Local-First Neuro-Symbolic & MCP Platform (YPipe)](https://ypipe.com/)** — Self-contained JVM + native local runtime executing models, RAG, and symbolic invariants behind the firewall.
