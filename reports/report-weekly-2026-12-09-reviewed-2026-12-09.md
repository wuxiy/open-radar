# Open Radar 开源项目周报：2026-12-03 至 2026-12-09（W50 选期）

观察期为 12 月 3—9 日，跨 ISO W49/W50，并非完整 ISO W50。下列官方信号为 12 月 9 日 UTC 15:14 左右核验的当前快照；不是观察期内增长证明。项目能力均为上游文档自述，未运行上游代码。

## 候选及官方信号

| 项目 | 用户指定状态 / 优先级 | 许可 | 最新 GitHub Release | 默认分支最近提交（UTC） |
| --- | --- | --- | --- | --- |
| [Ephyra](../data/projects/ephyra.yaml) | research / P0 | [MIT](https://github.com/datadog-labs/ephyra/blob/d39a4cfd46596fa921cd5526084b44ca78187368/LICENSE) | [未找到 GitHub latest Release（404）](https://github.com/datadog-labs/ephyra/releases) | [2026-12-07](https://github.com/datadog-labs/ephyra/commit/d39a4cfd46596fa921cd5526084b44ca78187368) |
| [Agentgateway](../data/projects/agentgateway.yaml) | research / P0 | [Apache-2.0](https://github.com/agentgateway/agentgateway/blob/bfcb7f63ab8a4d6e6fb55c64633df8e536ee0df2/LICENSE) | [v1.8.1（2026-12-01）](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) | [2026-12-08](https://github.com/agentgateway/agentgateway/commit/bfcb7f63ab8a4d6e6fb55c64633df8e536ee0df2) |
| [Orca](../data/projects/orca.yaml) | research / P0 | [MIT](https://github.com/stablyai/orca/blob/7944d3bbaa4c97062ce5dd01f6206a9da62df1bc/LICENSE) | [v1.4.301（2026-12-09）](https://github.com/stablyai/orca/releases/tag/v1.4.301) | [2026-12-09](https://github.com/stablyai/orca/commit/7944d3bbaa4c97062ce5dd01f6206a9da62df1bc) |
| [OpenUI](../data/projects/openui.yaml) | research / P1 | [MIT](https://github.com/thesysdev/openui/blob/ac5a1fbcaefc6eee2c3227bff465798a17e3344a/LICENSE) | [@openuidev/server@0.8.0（2026-12-09）](https://github.com/thesysdev/openui/releases/tag/%40openuidev/server%400.8.0) | [2026-12-09](https://github.com/thesysdev/openui/commit/ac5a1fbcaefc6eee2c3227bff465798a17e3344a) |
| [Langfuse](../data/projects/langfuse.yaml) | adopt-candidate / P1 | [主体 MIT；企业目录和第三方组件另有许可](https://github.com/langfuse/langfuse/blob/1d567122e64814c763eb8150aabe6d3856710bee/LICENSE) | [v4.95.0（2026-12-08）](https://github.com/langfuse/langfuse/releases/tag/v4.95.0) | [2026-12-09](https://github.com/langfuse/langfuse/commit/1d567122e64814c763eb8150aabe6d3856710bee) |
| [DeepEval](../data/projects/deepeval.yaml) | research / P1 | [Apache-2.0](https://github.com/confident-ai/deepeval/blob/65ccce3dfb35ac7ef7ebaed07cbd72c36dbd328a/LICENSE.md) | [python-v4.2.4（2026-09-22）](https://github.com/confident-ai/deepeval/releases/tag/python-v4.2.4) | [2026-12-04](https://github.com/confident-ai/deepeval/commit/65ccce3dfb35ac7ef7ebaed07cbd72c36dbd328a) |

六个仓库在核验时均未归档；最近提交仅是维护活动信号，不保证维护质量。Ephyra 的 GitHub latest Release 返回 404，不代表不存在包版本或标签。OpenUI 的 Release 是单个 server 包版本。DeepEval 的 GitHub latest Release 不等于各包注册表最新版本。Langfuse 的 [LICENSE](https://github.com/langfuse/langfuse/blob/1d567122e64814c763eb8150aabe6d3856710bee/LICENSE) 对企业目录和第三方组件分别规定许可，须按实际使用范围核查。

## 研究方向和风险

- **Ephyra — Agent 属性测试与覆盖率反馈闭环**：评估业务不变量、生成器优化和缺陷复现；对照无反馈基线，核算成本。 [官方 README](https://github.com/datadog-labs/ephyra/blob/d39a4cfd46596fa921cd5526084b44ca78187368/README.md)。
- **Agentgateway — curafuse 企业级 MCP 网关**：与 Higress 等对比，验证租户隔离、审计及凭证管理。 [官方 README](https://github.com/agentgateway/agentgateway/blob/bfcb7f63ab8a4d6e6fb55c64633df8e536ee0df2/README.md)。
- **Orca — Multica Agent 编排与工作空间隔离**：对比 Multica 的会话、worktree、远程执行和审查；验证隔离与认证。 [官方 README](https://github.com/stablyai/orca/blob/7944d3bbaa4c97062ce5dd01f6206a9da62df1bc/README.md)。
- **OpenUI — Generative UI 与 AG-UI 协议协同**：验证事件传输与 UI 表达的协同及组件、操作白名单。 [官方 README](https://github.com/thesysdev/openui/blob/ac5a1fbcaefc6eee2c3227bff465798a17e3344a/README.md)。
- **Langfuse — OpenScope AI 专项可观测性**：在测试环境验证 OpenTelemetry 关联、资源成本、功能授权及脱敏。 [官方 README](https://github.com/langfuse/langfuse/blob/1d567122e64814c763eb8150aabe6d3856710bee/README.md)。
- **DeepEval — FullScopeTest LLM 评估体系**：研究 Golden Dataset、评估回归和裁判偏差；医疗结论须人工复核。 [官方 README](https://github.com/confident-ai/deepeval/blob/65ccce3dfb35ac7ef7ebaed07cbd72c36dbd328a/README.md)。

## 增长数据更正

原稿给出 Ephyra +252、Orca +17k、OpenUI +5.8k 的七日增长以及 DeepEval +133 的日榜信号，均缺少可复核的同一口径起止快照；不作为已证实增长写入。原稿的 Star 总量也属于历史第三方快照，不用当前总量倒推增长。T3 Code 和 Harbor 留在原周报背景中，未列入本次六项收录。

## 原周报背景与判断

原稿还讨论了 T3 Code 的跨设备 Agent 交互、Harbor 的制品供应链，以及 Agent 控制平面、验证和治理三个趋势。这些是背景与主观判断，未纳入本次项目记录；原稿中的 T3 Code 增长数字未经复核，Harbor 不被表述为本周新增热点。

建议关注业务不变量、评估数据和人工复核，并在采用新网关或平台前比较现有方案。上述技术分层是研究假设，不代表项目之间已验证兼容。

## 人工审核边界

状态和优先级保留用户指定值。现有项目 Schema 使用 researching / undecided / weekly；adopt-candidate 不等于 adopt。所有技术适配、医疗安全、生产采用和关系判断仍待人工审核，未建立未经验证的项目关系或虚构评分。评估结果和 LLM 裁判不能代替临床判断。
