# Open Radar 开源项目周报：2026-11-26 至 2026-12-02（W49 选期）

审核时间：2026-12-03 11:14（UTC+08:00）。观察窗口按北京时间，固定上游证据截止 2026-12-02 23:59（UTC+08:00）。

本版是对原 W49 候选进行**一手证据审核的研究提案**，不是 GitHub Trending 官方增长榜，也不是完成部署验证的采用报告。未独立复核的“近七日增 Star”、累计 Star 或宣传中的性能数字**不写为历史机器观测**；没有为缺失的 Radar Score 补零。所有提案需人工审阅后才可正式入库。

## 本周 Top Picks

1. **Pi（P0 / research）**：研究最小 Agent Harness 的 Loop、状态持久化与权限边界。
2. **AG-UI（P0 / research）**：研究 Agent 与界面的标准化事件流；验证 Java 后端适配。
3. **Magpie（P0 / research）**：研究多供应商模型订阅池与客户端配置代理，重点审查凭证、出网和供应商条款。

另外推荐对 **Firecrawl、Matt Pocock Skills、Diagram Design** 进行隔离试用评估（adopt-candidate / P1），**并未决定采用**。

## 候选与本周可核验信号

| 项目 | 研究建议 | 官方近期信号 | 源码许可 |
| --- | --- | --- | --- |
| [Pi](../data/projects/pi.yaml) | research / P0 | [2026-11-27 发布 v1.7.0，涉及兼容终端的会话恢复](https://github.com/earendil-works/pi/releases/tag/v1.7.0) | [MIT](https://github.com/earendil-works/pi/blob/fad055892ebb07742d01380b2745814d620c429e/LICENSE) |
| [AG-UI](../data/projects/ag-ui.yaml) | research / P0 | [2026-12-01 官方发布包集合（含 Python ADK 集成版本）](https://github.com/ag-ui-protocol/ag-ui/releases/tag/release/2026-12-01) | [MIT](https://github.com/ag-ui-protocol/ag-ui/blob/d80e95424fe96f1957c975033fc814c0752bf008/LICENSE) |
| [Magpie](../data/projects/magpie.yaml) | research / P0 | [2026-12-02 在发行仓库发布 v0.1.5424，改进图像/视频模型列表选择；源码同日持续更新](https://github.com/yetone/magpie-releases/releases/tag/v0.1.5424) | [MIT](https://github.com/yetone/magpie/blob/bf32d5d361106a4c192284e19bc95561086688da/LICENSE) |
| [Firecrawl](../data/projects/firecrawl.yaml) | adopt-candidate / P1 | [2026-12-02 提交升级 fast-xml-parser 最低版本以修复安全公告 GHSA-7cfw-w2rf-f3jc](https://github.com/firecrawl/firecrawl/commit/6e271214211ef7a9f248f64326ee169475955d79) | [AGPL-3.0](https://github.com/firecrawl/firecrawl/blob/6e271214211ef7a9f248f64326ee169475955d79/LICENSE) |
| [Matt Pocock Skills](../data/projects/matt-pocock-skills.yaml) | adopt-candidate / P1 | [2026-11-30 更新 implement/code-review 工作流：先提交再执行代码评审](https://github.com/mattpocock/skills/commit/fe3b143d813e0d9f0b22531e4e4c5f239745d643) | [MIT](https://github.com/mattpocock/skills/blob/fe3b143d813e0d9f0b22531e4e4c5f239745d643/LICENSE) |
| [Diagram Design](../data/projects/diagram-design.yaml) | adopt-candidate / P1 | [2026-12-01 将 Agent Plugin manifest 更新至 2.6.192](https://github.com/cathrynlavery/diagram-design/commit/8a6398c954b61fd98e0a7cfbd4f384ec10e1b7d6) | [MIT](https://github.com/cathrynlavery/diagram-design/blob/8a6398c954b61fd98e0a7cfbd4f384ec10e1b7d6/LICENSE) |

上表信号是**发布记录或提交**；不是七日增长值。源码许可不代表云服务及第三方依赖拥有相同授权；安装前需核实供应商服务条款。

## 项目分析与研究计划

### Pi — research / P0

- **仓库与固定版本：** [earendil-works/pi](https://github.com/earendil-works/pi) · [README@fad05589](https://github.com/earendil-works/pi/blob/fad055892ebb07742d01380b2745814d620c429e/README.md) · [LICENSE](https://github.com/earendil-works/pi/blob/fad055892ebb07742d01380b2745814d620c429e/LICENSE)
- **解决的问题及实现依据：** 轻量可扩展 Agent Harness，monorepo 区分统一模型 API、Agent Loop、工具执行、状态与 TUI/CLI；官方明确不内置进程/文件/网络/凭证权限隔离。
- **研究价值与验证任务：** 研究会话恢复、Agent Loop 与工具边界，在测试代码库中比较同类 SDK，不把无隔离权限当作生产默认。
- **成熟度、运维和风险：** 持续维护且有正式版本；属于开发者工具而非企业安全运行时。安装插件和执行命令可能获得宿主权限，应使用容器/沙箱。

### AG-UI — research / P0

- **仓库与固定版本：** [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) · [README@d80e9542](https://github.com/ag-ui-protocol/ag-ui/blob/d80e95424fe96f1957c975033fc814c0752bf008/README.md) · [LICENSE](https://github.com/ag-ui-protocol/ag-ui/blob/d80e95424fe96f1957c975033fc814c0752bf008/LICENSE)
- **解决的问题及实现依据：** 面向用户应用与 Agent 的双向事件协议；官方 AG-UI 1.0 规范稳定，支持流式消息、工具调用、共享状态及人工交互。
- **研究价值与验证任务：** 在独立 Java/Spring Boot 测试端构造 RunAgentInput 与流式事件最小适配器，验证顺序、幂等、断线重连与审批一致性。
- **成熟度、运维和风险：** 协议层不等于 MCP 或 A2A；官方 README 主推 TypeScript、Python、.NET SDK，Java 适配及协议 1.0 互操作需单独验证。

### Magpie — research / P0

- **仓库与固定版本：** [yetone/magpie](https://github.com/yetone/magpie) · [README@bf32d5d3](https://github.com/yetone/magpie/blob/bf32d5d361106a4c192284e19bc95561086688da/README.md) · [LICENSE](https://github.com/yetone/magpie/blob/bf32d5d361106a4c192284e19bc95561086688da/LICENSE)
- **解决的问题及实现依据：** 本地模型订阅/账号汇聚与路由入口，面向多款 Coding Agent 统一配置模型访问并管理额度/回退。官方说明隐私脱敏开关默认关闭。
- **研究价值与验证任务：** 与正规企业模型网关分开评估；测试账号切换、请求脱敏、密钥本地化及供应商订阅条款，必要时与 LiteLLM/Higress 对照。
- **成熟度、运维和风险：** 近期活跃，但依赖订阅账号授权方式与供应商条款；凭证、代理日志、脱敏开关及安装更新链路存在风险。不能直接视为企业级合规网关。

### Firecrawl — adopt-candidate / P1

- **仓库与固定版本：** [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · [README@6e271214](https://github.com/firecrawl/firecrawl/blob/6e271214211ef7a9f248f64326ee169475955d79/README.md) · [LICENSE](https://github.com/firecrawl/firecrawl/blob/6e271214211ef7a9f248f64326ee169475955d79/LICENSE)
- **解决的问题及实现依据：** Web 页面提取、Markdown 转换、结构化采集基础设施；官方区分 Local、自托管 Server 和 Cloud，搜索与扩展数据源等功能有部署差异。
- **研究价值与验证任务：** 针对明确允许采集的技术博客做 20 页对照试验，比较成功率、内容准确度、更新监控与运维成本；GitHub 元数据继续调用官方 API。
- **成熟度、运维和风险：** AGPL-3.0 对网络服务改造与源码义务有影响；云服务和自托管能力不等同，抓取还涉及站点条款、隐私、版权和反爬限制。

### Matt Pocock Skills — adopt-candidate / P1

- **仓库与固定版本：** [mattpocock/skills](https://github.com/mattpocock/skills) · [README@fe3b143d](https://github.com/mattpocock/skills/blob/fe3b143d813e0d9f0b22531e4e4c5f239745d643/README.md) · [LICENSE](https://github.com/mattpocock/skills/blob/fe3b143d813e0d9f0b22531e4e4c5f239745d643/LICENSE)
- **解决的问题及实现依据：** 面向 Coding Agent 的可组合工程 Skills，包括需求澄清、术语对齐、实现与代码评审流程，作者主张少量独立可修改规则。
- **研究价值与验证任务：** 选择适合 Java 工程的需求澄清和评审方法做小规模试用，基于实际项目规范改写，不直接复制作者的技术栈假设。
- **成熟度、运维和风险：** MIT 许可且本周有提交；Skills 会影响代理执行行为，应审查脚本、外部依赖及自动更新；偏通用工程方法，不能认定已有 Java 专用能力。

### Diagram Design — adopt-candidate / P1

- **仓库与固定版本：** [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) · [README@8a6398c9](https://github.com/cathrynlavery/diagram-design/blob/8a6398c954b61fd98e0a7cfbd4f384ec10e1b7d6/README.md) · [LICENSE](https://github.com/cathrynlavery/diagram-design/blob/8a6398c954b61fd98e0a7cfbd4f384ec10e1b7d6/LICENSE)
- **解决的问题及实现依据：** 用于 Coding Agent 的静态图表 Skill，生成可自包含的 HTML+SVG 图表，官方 README 说明 54 类图表及配色/品牌适配。
- **研究价值与验证任务：** 用 Kafka 分区/消费者组/副本学习图表对照 Mermaid 与手绘 SVG，核验术语与数据流正确性，并评估可编辑性。
- **成熟度、运维和风险：** 这是图表生成技能，不提供技术结论正确性保障；安装可能包含脚本与联网行为，需审阅官方 PRIVACY.md 和输出安全性。


## 值得保留的技术洞察

### Agent Harness 与安全执行是两层

Pi 将 Agent 核心能力、终端交互和模型供应商抽象拆为独立模块；它明确说明不提供内置的文件系统、进程、网络或密钥权限隔离。因此，评估 Agent Harness 时必须同时评估外置 Sandbox/权限门禁，避免把 Prompt 指令误当作安全边界。

### Agent-UI 与工具协议职责不同

AG-UI 侧重 Agent 和前端之间的事件流、共享状态及 Human-in-the-loop。MCP 连接工具，A2A 处理 Agent 间互操作；这些协议互补而非互相替代。对于 Java 后端，先做最小化事件适配器，不预设官方 Java SDK 已成熟。

### 模型订阅路由不是企业合规网关

Magpie 主要提供跨客户端模型订阅/账户管理、请求路由及额度切换。它不意味着所有付费订阅的任意跨客户端使用都符合供应商条款；其 README 表示隐私掩码默认关闭。企业使用需独立验证授权、密钥保护和日志保留，不把它直接定位为已经成熟的企业级 Gateway。

### 采集与 Skills 都需要供应链审核

Firecrawl 的 Local、Self-hosted、Cloud 功能范围不同且源码采用 AGPL-3.0；不得从云端宣传推断自部署必然具备相同能力。Skills 可能附带脚本/安装器、网络请求、自动更新，采用前应固定版本与审核权限。生成图表的视觉表现不能证明技术关系正确性。

## 建议执行的最小验证

| 候选 | 实验范围 | 验收重点 |
| --- | --- | --- |
| Pi | 非生产 Coding Agent 沙箱 | 会话恢复、状态回放、工具权限 |
| AG-UI | Java 测试服务 + TS 客户端 | 事件顺序、断线恢复、审批一致性 |
| Magpie | 隔离的测试账号与本地客户端 | 授权方式、密钥存储、日志脱敏、路由回退 |
| Firecrawl | 20 个允许采集的公开页面 | Markdown 准确率、资源开销、许可证边界 |
| Matt Pocock Skills | 一个非敏感代码评审任务 | 代码质量改善、脚本安全、额外成本 |
| Diagram Design | Kafka 核心概念架构图 | 术语/箭头正确性、SVG 可维护性、数据外发 |

## 数据、审核和隐私边界

- 沿用现有 Project Schema / Taxonomy；本期六个 `research_stage: researching`，`decision: undecided`，`tracking: weekly`，研究建议的 `adopt-candidate` 不是数据库的 `adopt` 决策。
- 六个候选的规范 GitHub Repository ID 已核验；同名重定向按规范仓库处理。
- 研究事实/更新信号/意见分别以来源绑定方式追加至 [Research Evidence](../research/evidence.jsonl)，不回填到历史 `data/observations/`。
- 不写入个人环境密钥、公司项目上下文、内部系统地址及私有数据。
- 本报告 JSON 为回溯审核版 ReportSnapshot：审核时点为 `cutoff_at`，原选题范围不是机器历史采样点；摘要基于按 id 排序的六个项目与按 evidence_id 排序的十八条证据计算，UTF-8 JSON 使用 `ensure_ascii=False, sort_keys=True, separators=(',', ':')`，键名 `projects`、`evidence`。
- 后续修订另发新版本，不覆盖已发布报告。未经过真实 PoC 的项目不得标记生产 Adopt。
