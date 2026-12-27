# Awesome AI Scientists

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-ai-scientists/actions/workflows/validate.yml/badge.svg)

> Open systems, deep-research tools and benchmarks that let AI agents read, hypothesize, experiment and discover.

AI for science is more than a literature chatbot. The emerging “AI scientist” stack spans idea generation, cited retrieval, code execution, laboratory tools and automated evaluation of whether a claimed discovery is actually new and correct.

This list separates end-to-end research agents from the literature and domain tools they call. Star counts are a 2026-12-26 snapshot. A demo paper is not a validated discovery; check whether experiments were executed and independently reviewed.

**Snapshot 2026-12-26** · **30 entries** · **5 sections** · **30 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| Generate a full research paper from an idea | [AI Scientist v2](https://github.com/SakanaAI/AI-Scientist-v2) |
| Ask cited questions over a pile of scientific PDFs | [PaperQA](https://github.com/Future-House/paper-qa) |
| Turn a topic into a cited long-form report | [STORM](https://github.com/stanford-oval/storm) |
| Run an iterative web research agent | [GPT Researcher](https://github.com/assafelovic/gpt-researcher) |
| Automate data-and-model R&D loops | [RD-Agent](https://github.com/microsoft/RD-Agent) |
| Explore a biomedical research agent | [Biomni](https://github.com/snap-stanford/Biomni) |
| Evaluate data-driven hypothesis discovery | [DiscoveryBench](https://github.com/allenai/discoverybench) |
| Benchmark agents on ML engineering | [MLE-bench](https://github.com/openai/mle-bench) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [End-to-end autonomous research systems](#end-to-end-autonomous-research-systems)
- [Literature search and deep research](#literature-search-and-deep-research)
- [Environments and benchmarks](#environments-and-benchmarks)
- [Domain agents and scientific models](#domain-agents-and-scientific-models)
- [Scientific skills, agents and lab interfaces](#scientific-skills-agents-and-lab-interfaces)
- [Curation notes](#curation-notes)

## End-to-end autonomous research systems

Systems that attempt multiple stages of the scientific loop, from idea and code to experiments and write-up.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [AI Scientist](https://github.com/SakanaAI/AI-Scientist) | End-to-end pipeline that generates research ideas, writes experiments, runs them and drafts papers for automated review. | 15.2k |
| [AI Scientist v2](https://github.com/SakanaAI/AI-Scientist-v2) | Agentic tree search over experiments with progressive agent-managed paper writing; reports workshop-level automated discoveries. | 7.7k |
| [AI Scientist v3](https://github.com/SakanaAI/AI-Scientist-v3) | Explores orchestrating coding agents for automated scientific co-discovery; inspect scope and validation status in the repo. | 910 |
| [ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve) | Sample-efficient program evolution framework for open-ended discovery and optimization tasks. | 1.6k |
| [Agent Laboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | Autonomous research workflow that takes a research idea through literature review, experimentation and report writing with human checkpoints. | 6.0k |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | Microsoft framework for automating data-driven and model-driven R&D loops, including factor and model evolution. | 15.9k |
| [AlphaEvolve](https://github.com/google-deepmind/alphaevolve) | Google DeepMind's released resources for evolutionary coding agents that discover improved algorithms and mathematical objects. | 143 |
| [Robin](https://github.com/Future-House/robin) | Multi-agent system that automates scientific discovery loops, including hypothesis generation and experiment analysis. | 775 |

## Literature search and deep research

Retrieval and report-writing agents that ground answers in papers, web sources or private documents.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [PaperQA](https://github.com/Future-House/paper-qa) | High-accuracy RAG for scientific documents with citation-grounded answers and agentic search over full text. | 9.8k |
| [STORM](https://github.com/stanford-oval/storm) | Knowledge-curation system that simulates expert questioning and writes long-form, cited Wikipedia-style articles. | 32.1k |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | Autonomous deep-research agent that plans queries, scrapes sources and produces cited research reports. | 31.3k |
| [Deep Research (dzhng)](https://github.com/dzhng/deep-research) | Minimal iterative deep-research agent that refines questions while combining search, scraping and LLMs. | 20.0k |
| [Open Deep Research (Firecrawl)](https://github.com/nickscamara/open-deep-research) | Open-source deep-research agent that reasons over web data gathered with Firecrawl. | 6.3k |
| [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) | Local and encrypted research assistant supporting local/cloud LLMs, arXiv, PubMed and private documents. | 9.9k |
| [Open Deep Research (LangChain)](https://github.com/langchain-ai/open_deep_research) | LangChain's open deep-research agent implementation; archived as a reference, still useful for reading the architecture. | 12.7k |

## Environments and benchmarks

Evaluate whether the system discovers something real, not just whether it writes plausible prose.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Aviary](https://github.com/Future-House/aviary) | Language-agent gym of challenging scientific tasks across chemistry, biology and related domains. | 293 |
| [ASTA-Bench](https://github.com/allenai/asta-bench) | Benchmark suite for AI agents performing data-driven scientific research workflows. | 148 |
| [DiscoveryBench](https://github.com/allenai/discoverybench) | Benchmark for discovering data-driven hypotheses in the wild, with datasets and reproducible discovery tasks. | 169 |
| [MLE-bench](https://github.com/openai/mle-bench) | Kaggle-derived machine-learning engineering benchmark measuring end-to-end model development by agents. | 1.8k |
| [LAB-Bench](https://github.com/Future-House/LAB-Bench) | Evaluation dataset for capabilities foundational to biology research, from literature reasoning to protocol design. | 138 |

## Domain agents and scientific models

Representative domain-specific systems in biomedicine, chemistry and protein science.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [AlphaFold 3](https://github.com/google-deepmind/alphafold3) | Inference pipeline for AlphaFold 3, predicting joint structures of proteins, nucleic acids, ligands and ions. | 8.9k |
| [BioEmu](https://github.com/microsoft/bioemu) | Inference code for scalable emulation of protein equilibrium ensembles; archived code release for research use. | 899 |
| [ChemCrow](https://github.com/ur-whitelab/chemcrow-public) | LLM chemistry agent augmented with expert-designed tools for synthesis planning, molecular analysis and safety checks. | 979 |
| [Biomni](https://github.com/snap-stanford/Biomni) | General-purpose biomedical AI agent that orchestrates tools and code across genomics, cell biology and drug discovery tasks. | 4.2k |
| [Agentic Data Scientist](https://github.com/K-Dense-AI/agentic-data-scientist) | End-to-end data-science agent that plans analyses, writes and executes code and reports results. | 856 |
| [DeepLense AI Scientist](https://github.com/ML4SCI/DeepLense-AI-Scientist) | Multi-agent framework orchestrating gravitational-lensing scientific workflows with Pydantic AI. | 52 |

## Scientific skills, agents and lab interfaces

Reusable skill packs, expert-agent profiles and instrument-control bridges that turn a general coding agent into a scientific worker.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) | Large library of ready-to-use scientific Agent Skills plus connectors to biological, chemical and medical databases for coding agents. | 61.8k |
| [Scientific Agents](https://github.com/K-Dense-AI/scientific-agents) | AGENTS.md profiles that instruct coding agents to reason with senior-scientist habits in specific disciplines. | 290 |
| [Science Superpowers](https://github.com/K-Dense-AI/science-superpowers) | Composable computational-science methodology skills for AI research agents, emphasizing pre-registration before execution. | 391 |
| [Lab Instrument MCPs](https://github.com/K-Dense-AI/lab-instrument-mcps) | Open MCP servers that let agents operate real laboratory instruments with safety limits, read-only modes, audit trails and simulators. | 47 |

## Curation notes

- Separate idea generation, execution and review. A single model grading its own discovery is a weak evaluation loop.
- Every literature claim needs a citation you can open; every numeric result needs runnable code or data.
- Check whether benchmark tasks are held out. Scientific discovery benchmarks are especially vulnerable to contamination once solutions enter training data.
- Domain tools need lab validation. Protein, chemistry and biomedical outputs are hypotheses for wet-lab testing, not clinical advice.
- For high-stakes research, log model version, prompts, code commits and random seeds so an expert can audit the trace.

## Contributing

One project per PR. State whether it is an end-to-end discovery system, literature tool, domain model or benchmark, and name the scientific domain and validation evidence.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).
