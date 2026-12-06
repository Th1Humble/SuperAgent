# SuperAgent 完整学习手册

这是一套面向初学者的 **从 0 到 1 学习 AI Agent** 指南。为了避免概念原理和源码细节搅在一起看花眼，手册拆成了两个独立板块（随时可通过页面右上角导航栏切换）：

| 板块 | 路由入口 | 你会学到什么 | 适合什么时候看 |
| --- | --- | --- | --- |
| **理论篇** | [进入理论篇 →](./theory/README.md) | Agent 六大支柱、大模型底层机制、Context Engineering、RAG/记忆失效模式、Multi-Agent 本质、Harness 与框架选型 | 想先搞明白 **“为什么 Agent 必须这么设计”**，建立跨产品的底层直觉 |
| **实践篇** | [进入实践篇 →](./practice/README.md) | 逐章拆解 SuperAgent 约 7,000 行 TypeScript 真实源码（`00`～`09` 章）+ 18 组动手实验 + 命令/Mock 口令速查附录 | 想边跑代码边看 **“每一层具体怎么用 TypeScript 写出来”** |

## 总体演进主线

整套学习路线其实在回答同一个问题——**怎么把一个“只会接话的模型”一步步改造成“能干活、守规矩、可排查的小型系统”**（点击图片可放大）：

![SuperAgent 演进主线](./assets/readme-evolution.svg)

## 推荐学习节奏

1. **先花 30～40 分钟刷一遍** [**理论篇**](./theory/README.md)：先把无状态、KV Cache / Prompt Cache、Just-In-Time Context、上下文隔离这些底层心法装进脑子；
2. **切到** [**实践篇**](./practice/README.md) **边跑边拆源码**：用 Mock 模式零成本跑通 `pnpm start`，对照着 `00`～`07` 章翻开对应的 `.ts` 文件（单文件大多一两百行，读起来无压力）；
3. **亲手做完** [**18 组动手实验**](./practice/08-hands-on-labs.md)：从看懂 Trace 日志，一路做到亲手加工具、写插件、接通 `--continue` 历史恢复；
4. **合上文档答章末自检题**：每章末尾都配了折叠参考思路，能用自己的话说清楚，才算真正吃透。

## 本地预览手册

在仓库根目录执行后打开 `http://localhost:8000/docs/learning/`（直接双击本地 HTML 会被浏览器跨域拦截）：

```bash
python3 -m http.server 8000
```
