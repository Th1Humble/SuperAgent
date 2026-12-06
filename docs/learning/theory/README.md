# 理论篇：AI Agent 底层原理

这一板块不急着讲具体代码，先把 **AI Agent 为什么必须这样设计** 讲透。建立起这 4 篇底层直觉后，不管是看本仓库的 `SuperAgent` 源码，还是看 Claude Code、Manus、OpenClaw 等真实产品，你都能一眼看穿背后的工程取舍。

## 章节目录

| 章节 | 标题 | 核心解决的问题 |
| --- | --- | --- |
| 01 | [认知地图与大模型底层机制](./01-llm-and-pillars.md) | 建立六大支柱心智模型；看清 Token、无状态、注意力、Function Calling 和随机性如何倒逼出 Agent 架构 |
| 02 | [Context Engineering 核心心法](./02-context-engineering.md) | 彻底分清 Context Rot、KV Cache 与 Prompt Cache；理解 Just-In-Time 按需加载与 `Mask Don't Remove` 取舍 |
| 03 | [知识检索、记忆与 Multi-Agent](./03-knowledge-memory-multi-agent.md) | 理解“语义相似 ≠ 任务相关”、文件派 vs 数据库派记忆、5 种记忆失效模式，以及“拆 Agent = 拆上下文” |
| 04 | [Harness Engineering 与框架选型](./04-harness-and-frameworks.md) | 看懂模型外围的护栏、观测、调度与离线评测（Eval），并用六大支柱透视原生 Loop 与 LangGraph 等框架 |

![AI Agent 六大工程支柱全景图](../assets/theory-01-six-pillars.svg)

## 怎么搭配实践篇

- 如果你是 **第一次系统学 Agent**：按 `01 → 04` 顺着读完（约 30～40 分钟），再点右上角切换到 **[实践篇](../practice/README.md)** 边跑代码边拆源码；
- 如果你已经 **在看代码时卡在某个概念上**：每篇实践章开头都有直达链接，随时切回对应理论篇补课。
