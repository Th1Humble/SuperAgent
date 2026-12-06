# 实践篇：SuperAgent 源码拆解与动手实验

这一板块完全对着当前仓库约 7,000 行 TypeScript 真实代码来写，带你从入口 `src/index.ts` 一路拆到 `agentLoop`、工具锁、RAG、记忆、安全、Cron 和子 Agent，并配了 18 个由浅入深的动手实验。

> 阅读时建议始终区分清楚：**“已经跑通主流程的”** 和 **“写好了模块但还没接进主线的”**。文档会在每一章如实标明教学边界，不把 Demo 包装成生产方案。

## 源码拆解路线

| 章节 | 文档 | 重点搞明白什么 |
| --- | --- | --- |
| 00 | [阅读指南与整体架构](./00-guide-and-architecture.md) | 建立全局地图，看清一条终端消息穿过哪些模块 |
| 01 | [从模型调用到 Agent Loop](./01-model-and-agent-loop.md) | 流式事件、多步循环、重试退避、死循环检测 |
| 02 | [工具系统](./02-tool-system.md) | `ToolDefinition`、读写锁、截断、Hook 和 `tool_search` |
| 03 | [上下文工程](./03-context-engineering.md) | `PromptBuilder` 管道、Prompt Cache、压缩与三层防线 |
| 04 | [记忆与 RAG](./04-memory-and-rag.md) | 混合检索（向量 + BM25 + MMR）与 Markdown 长期记忆 |
| 05 | [Skills、Plugins、MCP 与 Channel](./05-extension-and-channel.md) | 四种扩展边界，以及飞书/Dashboard 怎么复用主循环 |
| 06 | [安全、Cron 与 Multi-Agent](./06-security-cron-multi-agent.md) | 纵深防御、定时调度生命周期、子 Agent 并行分治 |
| 07 | [配置、命令、启动与可观测性](./07-runtime-and-observability.md) | 启动关闭顺序、命令行分发、Trace 排查故障 |
| 08 | [18 组实践实验](./08-hands-on-labs.md) | 从零启动到动手加工具、写插件、接通历史恢复 |
| 09 | [现状、限制与演进路线](./09-limitations-and-roadmap.md) | 盘点 Mock 项、未接线配置和生产化缺口 |
| 附录 | [命令、工具、Mock 口令与源码索引](./appendix-reference.md) | 查命令、查环境变量、查 Mock 触发词、按文件找章节 |

## 动手前先避开这 5 个常见坑

项目锁定 **Node.js 22** 与 **pnpm 10.33.0**（版本不符可先执行 `corepack enable`），无 API Key 即可启动：

```bash
pnpm install
pnpm start
```

1. **为什么启动时 3000 端口报错（`EADDRINUSE`）？**
   即使没配飞书，3000 端口的本地模拟调试页也会默认启动。在 `.env` 里写 `FEISHU_PORT=3001` 即可换端口。
2. **为什么在 `.env` 填了 `DASHSCOPE_API_KEY`，启动后还是 Mock 模式？**
   程序看的是 `super-agent.config.json` 里的 `model.apiKey`。没跑 `pnpm run init` 生成 `"${DASHSCOPE_API_KEY}"` 引用时默认仍为空字符串。反之如果 JSON 里写了 `"${FOO}"` 而 `.env` 没定义 `FOO`，会保留原字面量导致误走真实接口报错。最稳的做法是 `cp -n example.env .env` + `pnpm run init` 且向导里留空 Key。
3. **为什么有些命令带 `/`，有些不带 `/`？**
   主功能命令多带 `/`（如 `/context`、`/memory`、`/lint`、`/rag`、`/role`），几个早期调试和快捷命令不带 `/`（如 `ingest <路径>`、`defend`、`sim`、`status`、`exit`）。完整清单见[附录](./appendix-reference.md#a2-交互命令)。
4. **为什么在 Mock 模式下，我自由提问它总回默认问候语？**
   `src/mock-model.ts` 不是语言模型，只按**固定关键词**模拟工具调用（如 `测试并发`、`读取 package.json`），且不含 Cron 和 Sub-Agent 规则。完整触发词见[附录 Mock 口令表](./appendix-reference.md#a4-mock-模式触发口令速查)。
5. **为什么 `docs/` 顶层还有 `api-design.md` 和 `deployment-guide.md`？**
   那两份是**故意放进去的假业务文档**，专门给启动时的 RAG 知识库提供测试语料。启动代码只扫 `docs/` 第一层 `.md`，不会把本手册扫进知识库。
