# Awesome AI Scientists

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-ai-scientists/actions/workflows/validate.yml/badge.svg)

> 让 AI Agent 读文献、提假设、做实验、做发现的开放系统、深度研究工具与基准。

AI for Science 不止是文献聊天机器人。正在成形的“AI 科学家”技术栈包括想法生成、带引用的检索、代码执行、实验室工具，以及判断所谓发现是否真的新颖正确的自动评估。

本清单把端到端研究 Agent 与它们调用的文献、领域工具分开。Star 数是 2026-12-26 快照。Demo 论文不等于经过验证的发现，请核对实验是否真实执行、结果是否经独立复核。

**快照日期 2026-12-26** · **30 个条目** · **5 个分节** · **30 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 从想法自动生成完整研究论文 | [AI Scientist v2](https://github.com/SakanaAI/AI-Scientist-v2) |
| 对一批科研 PDF 做带引用问答 | [PaperQA](https://github.com/Future-House/paper-qa) |
| 把一个主题写成带引用的长报告 | [STORM](https://github.com/stanford-oval/storm) |
| 运行迭代式 Web 研究 Agent | [GPT Researcher](https://github.com/assafelovic/gpt-researcher) |
| 自动化数据与模型研发循环 | [RD-Agent](https://github.com/microsoft/RD-Agent) |
| 尝试生物医学研究 Agent | [Biomni](https://github.com/snap-stanford/Biomni) |
| 评估数据驱动假设发现 | [DiscoveryBench](https://github.com/allenai/discoverybench) |
| 评测 Agent 的机器学习工程能力 | [MLE-bench](https://github.com/openai/mle-bench) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [端到端自主研究系统](#端到端自主研究系统)
- [文献检索与深度研究](#文献检索与深度研究)
- [环境与基准](#环境与基准)
- [领域 Agent 与科学模型](#领域-agent-与科学模型)
- [科研 Skills、Agent 配置与实验接口](#科研-skillsagent-配置与实验接口)
- [收录原则](#收录原则)

## 端到端自主研究系统

尝试覆盖科研闭环多个阶段的系统，从想法、代码到实验与写作。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [AI Scientist](https://github.com/SakanaAI/AI-Scientist) | 端到端流水线：生成研究想法、编写并运行实验、起草论文并自动评审。 | 15.2k |
| [AI Scientist v2](https://github.com/SakanaAI/AI-Scientist-v2) | 对实验做 Agent 树搜索，并由 Agent 逐步管理论文写作；报告达到 workshop 级别的自动发现。 | 7.7k |
| [AI Scientist v3](https://github.com/SakanaAI/AI-Scientist-v3) | 探索编排编码 Agent 做科学共同发现；具体范围与验证状态以仓库为准。 | 910 |
| [ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve) | 面向开放式发现与优化任务的样本高效程序进化框架。 | 1.6k |
| [Agent Laboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | 自主研究工作流，从研究想法推进文献综述、实验与报告写作，并保留人工检查点。 | 6.0k |
| [RD-Agent](https://github.com/microsoft/RD-Agent) | 微软的研发自动化框架，覆盖数据驱动与模型驱动的研发循环，包括因子和模型演化。 | 15.9k |
| [AlphaEvolve](https://github.com/google-deepmind/alphaevolve) | Google DeepMind 公开的进化式编码 Agent 资源，用于发现更优算法与数学对象。 | 143 |
| [Robin](https://github.com/Future-House/robin) | 多 Agent 系统，自动化假设生成、实验分析等科学发现环节。 | 775 |

## 文献检索与深度研究

把回答建立在论文、网页或私有文档之上的检索与报告写作 Agent。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [PaperQA](https://github.com/Future-House/paper-qa) | 科研文档高准确率 RAG，提供带引用落点的回答，并可对全文做 Agent 检索。 | 9.8k |
| [STORM](https://github.com/stanford-oval/storm) | 知识整理系统，模拟专家提问并生成长篇、带引用的类百科文章。 | 32.1k |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | 自主深度研究 Agent，规划查询、抓取来源并生成带引用的研究报告。 | 31.3k |
| [Deep Research (dzhng)](https://github.com/dzhng/deep-research) | 极简迭代式深度研究 Agent，结合搜索、抓取与 LLM 持续细化问题。 | 20.0k |
| [Open Deep Research (Firecrawl)](https://github.com/nickscamara/open-deep-research) | 开源深度研究 Agent，对 Firecrawl 采集的网页数据进行推理。 | 6.3k |
| [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) | 本地且加密的研究助手，支持本地/云端 LLM、arXiv、PubMed 与私有文档。 | 9.9k |
| [Open Deep Research (LangChain)](https://github.com/langchain-ai/open_deep_research) | LangChain 的开源深度研究 Agent 实现，现已归档，仍适合作为架构参考。 | 12.7k |

## 环境与基准

评估系统是否真的发现了有效结果，而不只是写出貌似合理的长文。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Aviary](https://github.com/Future-House/aviary) | 包含化学、生物等领域的挑战性科研任务的语言 Agent 训练与评测环境。 | 293 |
| [ASTA-Bench](https://github.com/allenai/asta-bench) | 评估 AI Agent 完成数据驱动科研工作流的基准套件。 | 148 |
| [DiscoveryBench](https://github.com/allenai/discoverybench) | 在真实数据中发现假设的基准，提供数据集与可复现的发现任务。 | 169 |
| [MLE-bench](https://github.com/openai/mle-bench) | 来自 Kaggle 的机器学习工程基准，衡量 Agent 的端到端模型开发能力。 | 1.8k |
| [LAB-Bench](https://github.com/Future-House/LAB-Bench) | 评估生物科研基础能力的基准数据集，覆盖文献推理到实验方案设计等任务。 | 138 |

## 领域 Agent 与科学模型

生物医学、化学与蛋白质科学领域的代表性系统。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [AlphaFold 3](https://github.com/google-deepmind/alphafold3) | AlphaFold 3 推理管线，预测蛋白、核酸、配体与离子的联合结构。 | 8.9k |
| [BioEmu](https://github.com/microsoft/bioemu) | 可扩展模拟蛋白平衡构象集合的推理代码；已归档的研究发布。 | 899 |
| [ChemCrow](https://github.com/ur-whitelab/chemcrow-public) | 用专家工具增强的 LLM 化学 Agent，覆盖合成规划、分子分析与安全检查。 | 979 |
| [Biomni](https://github.com/snap-stanford/Biomni) | 通用生物医学 AI Agent，在基因组学、细胞生物学和药物发现任务中编排工具与代码。 | 4.2k |
| [Agentic Data Scientist](https://github.com/K-Dense-AI/agentic-data-scientist) | 端到端数据科学 Agent，规划分析、编写并执行代码、汇报结果。 | 856 |
| [DeepLense AI Scientist](https://github.com/ML4SCI/DeepLense-AI-Scientist) | 用 Pydantic AI 编排引力透镜科研工作流的多 Agent 框架。 | 52 |

## 科研 Skills、Agent 配置与实验接口

把通用编码 Agent 变成科研工作者的可复用 Skill 包、专家 Agent 配置与实验室仪器接口。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 面向编码 Agent 的大型科研 Skill 库，附带生物、化学与医学数据库连接，可用于药物发现等流程。 | 61.8k |
| [Scientific Agents](https://github.com/K-Dense-AI/scientific-agents) | 用 AGENTS.md 配置让编码 Agent 按资深科研人员的方式在特定学科中推理。 | 290 |
| [Science Superpowers](https://github.com/K-Dense-AI/science-superpowers) | 面向 AI 研究 Agent 的可组合计算科学方法学 Skills，强调执行前先做预注册。 | 391 |
| [Lab Instrument MCPs](https://github.com/K-Dense-AI/lab-instrument-mcps) | 开放 MCP 服务器，让 Agent 在安全限值、只读模式、审计日志与模拟器约束下操作真实实验室仪器。 | 47 |

## 收录原则

- 把想法生成、执行和评审分开。同一个模型给自己的发现打分，是很弱的评估闭环。
- 每条文献结论都要有能打开的引用，每个数值结果都要有可运行代码或数据。
- 核对基准任务是否留出。科学发现基准尤其容易被污染，因为解法一旦进入训练数据就不再公平。
- 领域工具需要实验验证。蛋白、化学与生物医学输出是待湿实验检验的假设，不是临床建议。
- 高风险研究要记录模型版本、提示词、代码提交和随机种子，让专家能审计全过程。

## 参与贡献

每个 PR 只加一个项目。注明它是端到端发现系统、文献工具、领域模型还是基准，并写清科学领域与验证证据。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).
