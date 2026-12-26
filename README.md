# Awesome AI Scientists

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-ai-scientists/actions/workflows/validate.yml/badge.svg)

> Open systems, deep-research tools and benchmarks that let AI agents read, hypothesize, experiment and discover.

AI for science is more than a literature chatbot. The emerging “AI scientist” stack spans idea generation, cited retrieval, code execution, laboratory tools and automated evaluation of whether a claimed discovery is actually new and correct.

This list separates end-to-end research agents from the literature and domain tools they call. Star counts are a 2026-12-26 snapshot. A demo paper is not a validated discovery; check whether experiments were executed and independently reviewed.

**Snapshot 2026-12-26** · **25 entries** · **4 sections** · **25 GitHub repositories**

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

## Contents

- [End-to-end autonomous research systems](#end-to-end-autonomous-research-systems)
- [Literature search and deep research](#literature-search-and-deep-research)
- [Environments and benchmarks](#environments-and-benchmarks)
- [Domain agents and scientific models](#domain-agents-and-scientific-models)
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
