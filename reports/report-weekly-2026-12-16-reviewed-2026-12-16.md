# Open Radar 2026-W51 开源项目周报

本期选题覆盖 2026 年 12 月 10 日至 16 日（北京时间），跨 ISO 第 50、51 周。仅保留四个指定项目。审核截止为 2026-12-16T15:31:43Z，下表的发布时间和提交时间统一使用 UTC。

优先验证两个问题。Context Mode 能否减少长日志占用的上下文，同时保留定位故障的关键行？Hindsight 能否在后续任务里召回经更正的决策，并提供可查的来源？建议先分别验证，再评估组合使用。临时工具输出进入长期记忆前，应先确认其来源、有效期和适用项目。

## 版本与维护记录

| 项目 | 优先级与建议 | 根目录许可 | 核对到的最新正式版 | 默认分支最近提交 |
| --- | --- | --- | --- | --- |
| [Context Mode](../data/projects/context-mode.yaml) | P0 research | [Elastic License 2.0](https://github.com/mksglu/context-mode/blob/1a9fab59ae436c1eaaf306b5521d6650206fe0c2/LICENSE) | [v2.2.21](https://github.com/mksglu/context-mode/releases/tag/v2.2.21) · 12-16 12:58 | [12-16 13:05](https://github.com/mksglu/context-mode/commit/1a9fab59ae436c1eaaf306b5521d6650206fe0c2) · 修正 OpenCode 版本说明 |
| [Hindsight](../data/projects/hindsight.yaml) | P0 research | [MIT](https://github.com/hindsightai/hindsight/blob/f61278adf2a30b7377d2b85bff7b13956af4c977/LICENSE) | [v1.3.2](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2) · 12-10 17:25 | [12-16 14:17](https://github.com/hindsightai/hindsight/commit/f61278adf2a30b7377d2b85bff7b13956af4c977) · 修复重复追加文本 |
| [Archify](../data/projects/archify.yaml) | P1 adopt-candidate | [Apache-2.0](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/LICENSE) | [v3.3.5](https://github.com/tt-a1i/archify/releases/tag/v3.3.5) · 12-06 12:27 | [12-15 17:48](https://github.com/tt-a1i/archify/commit/694919b8b402137380e97b4f65f0f9ae244cf622) · 增加双语架构审阅案例 |
| [Ponytail](../data/projects/ponytail.yaml) | P1 research | [MIT](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/LICENSE) | [v5.4.0](https://github.com/DietrichGebert/ponytail/releases/tag/v5.4.0) · 12-12 04:23 | [12-14 17:44](https://github.com/DietrichGebert/ponytail/commit/c01848810e995f356b91dfcf5d1d24fa8c5dda67) · 调整子代理用量展示 |

四个仓库核查时均未归档。Archify 的正式版早于本期，期内提交补充了网站案例。Hindsight 的发行时间换算为北京时间是 12 月 11 日。Context Mode 的 GitHub 许可标识为 `NOASSERTION`，上表依据实际许可文件标为 ELv2，按源码可见项目研究。

## 试验设计与判断依据

### Context Mode

[官方说明](https://github.com/mksglu/context-mode/blob/1a9fab59ae436c1eaaf306b5521d6650206fe0c2/README.md) · 本地插件将工具输出分块写入 SQLite FTS5 索引，按需向编码 Agent 返回相关片段。

用带已知故障位置的构建日志对照全文输入与分块检索，记录输入量、漏掉的关键行和回查原文所需的次数。本地插件和托管 Gateway 分开评估。根目录许可限制向第三方提供可访问软件实质性功能的托管或管理服务，集成前需核对具体交付方式。

### Hindsight

[官方说明](https://github.com/hindsightai/hindsight/blob/f61278adf2a30b7377d2b85bff7b13956af4c977/README.md) · 通过 retain、recall、reflect 保存、检索并综合记忆，可按用户或项目划分记忆库。

在两个记忆库中写入相互冲突的测试决策，再更正其中一条。检查跨任务召回是否引用正确来源，是否串库或继续返回旧结论。记忆可用于提示历史经验。涉及已批准的决策时，仍需回查项目文档及其版本。

### Archify

[官方说明](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/README_ZH.md) · 将代码、方案和变更说明转成交互式架构图、单页说明或演示内容的 Agent Skill。

用公开示例仓库生成架构图和变更讲解页，逐条对照模块、依赖方向和源文件，检查离线展示及更新检查产生的网络请求。图示供人工审阅，不能据此判定合并安全。单独发布的 DeepSeek 适配器另用 MIT，见 [NOTICE](https://github.com/tt-a1i/archify/blob/694919b8b402137380e97b4f65f0f9ae244cf622/NOTICE#L5-L14)。

### Ponytail

[官方说明](https://github.com/DietrichGebert/ponytail/blob/c01848810e995f356b91dfcf5d1d24fa8c5dda67/README.md) · 引导编码 Agent 优先复用已有实现与标准库，减少多余依赖和抽象，同时保留必要校验与错误处理。

对同一缺陷做有无该 Skill 的对照，比较依赖增量、改动范围与回归结果。若精简删掉异常处理或必要校验，判为不通过。先在只读场景评估建议质量。上游另有可创建 PR 和发表评论的流程，本次未启用。

## Star 增量核对

下表记录两个第三方周榜各自报告的增量。[GitHub Trending Weekly](https://githubtrending.today/weekly/) 标注采集于 12 月 16 日 07:35 UTC，[Rank Radar](https://zhuikan.com/b/weekly) 标注为 12 月 16 日快照。两处链接会随日期更新。

| 仓库 | Trending Weekly | Rank Radar |
| --- | ---: | ---: |
| mksglu/context-mode | +5,826 | +6,342 |
| hindsightai/hindsight | +8,856 | +6,783 |
| tt-a1i/archify | +4,680 | +4,461 |
| DietrichGebert/ponytail | +6,805 | +6,846 |

原稿引用的 Hindsight 增量 +8,313 未能在上述两份快照中复核。Rank Radar 还列出另一个 owner 下的同名条目，这里仅采用所选仓库路径对应的一行。由于缺少同一窗口起止两端的 GitHub 官方观测，无法确定精确七日净增。两榜不相加、不据此排名或评分。

## 审核与复核

四项均为 `researching / undecided / weekly`。Archify 的 adopt-candidate 只表示建议试用。未运行上游代码，未验证性能或生产适用性。人工合并收录后再按跟踪周期采集，第三方周榜数据不写入机器观测。

[研究证据](../research/evidence.jsonl)按项目分别记录文档、许可、发布、提交和研究建议。配套快照的输入摘要覆盖四份项目记录与本期 20 条证据。将两组按 id 和 evidence_id 升序排列，分别置于 projects 和 evidence 键下，按 UTF-8、ensure_ascii=False、sort_keys=True、separators=(',',':') 序列化后计算 SHA-256。周榜摘录由正文摘要覆盖。
