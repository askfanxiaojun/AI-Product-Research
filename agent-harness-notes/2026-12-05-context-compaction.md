# 每日 Agent 源码课 · 第 11 期｜对话压缩以后，Agent 为什么还能接着做？

2026-12-05 · 上下文压缩 · 阅读约 8–10 分钟

你在手机上和出行助手规划两天自驾。对话里积累了十几轮酒店比较、路线查询与地图工具结果，最后酒店已订、路线已确认。上车后你说：「照原计划，只帮我找沿途能用的快充站。」这次请求接近模型窗口上限。若摘要只留下“规划酒店和充电”，助手就可能把已完成的预订误当成待办。若下一次请求仍带着全部搜索响应，它又可能继续超窗。

**把压缩理解为替换模型接下来读取的历史。** 压缩要同时回答两件事：旧内容能否收敛成更小的检查点，关键承诺与在途工作是否仍然可辨认。Codex 的本地路径组合了摘要、近期用户输入、固定保留项和重建的前缀。DeepSeek Harness 选中一段可安全切分的旧历史，用摘要检查点替换，同时保留近期后缀。酒店订单的真值应来自工具回执或订单服务。

## 如何判断压缩完成

1. **触发。** 框架在下一次模型请求前看到上下文压力，或者模型明确返回上下文溢出。
2. **生成候选。** 通常选择旧历史作为摘要输入，并按规则留出原始条目或近期后缀。
3. **安装。** 生成摘要后仍要把它安装到模型视角的历史。安装前后需要处理新输入、版本、工具调用边界和失败。
4. **继续。** 从新历史组装下一次请求。压缩完成属于执行框架状态，原任务完成仍以用户要的结果为准。

## Codex｜重建一份可继续采样的替换历史

- **何时触发。** `run_pre_sampling_compact()` 在正常采样前检查 token 状态或已完成的后台候选。轮内后续请求也可触发，成功安装后继续循环。 `run_auto_compact()` 先检查当前会话是否允许，再按 provider capability 选择 Remote V2 或本地任务。启用 `TokenBudget` 时另有无需发送 provider 摘要请求的窗口重置分支。以下以本地摘要实现为主。[前置检查 · turn.rs 1775–1804](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/src/session/turn.rs#L1775-L1804) · [轮内继续 · turn.rs 791–846](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/src/session/turn.rs#L791-L846) · [按配置与能力分流](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/src/session/turn.rs#L1910-L2019)
- **摘要与保留。** 本地 `run_compact_task_inner_impl()` 从历史副本组装请求。如果摘要调用自身超窗，优先从请求用的历史副本移除最早项再试。得到摘要后，`build_compacted_history_with_limit()` 留下固定保留项，按估算预算从新到旧找原始用户消息，保留活跃输入上下文，再放入摘要。临近单条边界时只保留裁过的文本。历史原始 assistant 文本并不享受这条“近期用户消息”规则，即使业务上它很关键。[摘要请求与超窗处理 · compact.rs 289–371](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/src/compact.rs#L289-L371) · [选保留集、补活跃输入、加入摘要](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/src/compact.rs#L735-L866)
- **安装与继续。** 本地实现重建初始上下文和当前世界状态后，调用 `replace_compacted_history()`。后者更新活跃历史，并把替换版本作为 `RolloutItem::Compacted` 持久化。集成测试捕获压缩后的下一次请求，其中有摘要、原始用户消息和新问题，旧 assistant 消息不再出现，且 rollout 含可核对的替换历史。Remote V2 的保留规则、媒体预算和摘要形式独立于本地这条链。[构造并安装替换](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/src/compact.rs#L448-L479) · [安装与持久化 · session/mod.rs 5355–5416](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/src/session/mod.rs#L5355-L5416) · [下一请求与持久化回归](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/tests/suite/compact.rs#L691-L740) · [Remote V2 保留实现](https://github.com/openai/codex/blob/30a9e69edd5c433dce81f5b81f16f141e27d546f/codex-rs/core/src/compact_remote_v2.rs#L592-L638)

**映射到出行。** 用户说过的“只查快充站”有机会以原文进入替换后的历史。助手早先说过的“已订酒店”可能只剩摘要。若产品需要用这个事实决定后续操作，应从订单服务或结构化任务记录取回。

## DeepSeek Harness｜用较短检查点替换一段平衡历史

- **何时触发。** Base CLI 的组合列出 `compaction-basic`。自动监听器在该插件启用 `auto` 时注册。 `agent/pre-step` 处理正常压力和切换模型。 `resolveCompactSpec()` 给出阈值 `floor(min(W × ratio, W − O − B))`，W 是路由窗口，O 是预留输出，B 是额外余量。例：若 W=128k、O=8k、B=16k、ratio=0.8，阈值为 102.4k。越线后可先通过可选 pruner 缩短大工具结果，重新计量，仍有压力才摘要。[Base CLI 组合](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/apps/cli/composition.md#L140-L145) · [注册与前置触发 · index.ts 160–227](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/src/index.ts#L160-L227) · [压力阈值](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/src/config.ts#L153-L215) · [裁剪、摘要和再计量](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/src/index.ts#L346-L400)
- **摘要替换范围。** `selectCompactableRange()` 从尾部累加留存预算，跳过 system 首项，再向更早位置移动边界，直到工具调用与结果不会被拆开。 `compactSurfaceRegion()` 写 `compaction/start`，等待摘要，重新校验原表层，随后写摘要和带区间替换的检查点，再写 `compaction/end`。更换检查点前，`summarizeCompaction()` 比较封装后摘要与原范围的估算成本，未变小时拒绝安装。原日志事件仍在，后续模型使用的是被替换后的 Session surface。[选范围 · region.ts 118–155](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/src/region.ts#L118-L155) · [校验、提交与结束](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/src/region.ts#L205-L251) · [摘要须缩小](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/src/region.ts#L393-L428) · [原日志上的区间替换](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/src/region.ts#L497-L515)
- **超窗后的重试。** 自动钩子只在规范化的上下文溢出错误上走这一分支，有每路由重试上限。若缩短工具结果或摘要确实推进了 `replaceGeneration`，才发出重试决定。无实际替换时保留原错误处理。测试还验证，保留尾部后的模型历史里，工具结果找得到对应的调用。[超窗恢复判定](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/src/index.ts#L240-L283) · [调用与结果成对回归](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/tests/compaction-basic.spec.ts#L884-L902) · [陈旧候选与过长摘要回归](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/tests/compaction-basic.spec.ts#L1294-L1323) · [有实际缩减才重试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/compaction/compaction-basic/tests/compaction-basic.spec.ts#L2212-L2251)

## 同一个问题，两种取舍

| 问题 | Codex 本地摘要 | DeepSeek Harness Basic |
|---|---|---|
| 保留原文的单位 | 固定条目、预算内用户消息、活跃输入上下文 | 近期表层后缀，切口对齐工具对 |
| 后续模型读什么 | 安装后的替换历史与重建前缀 | 带摘要检查点的新 Session surface |
| 压缩候选不可用 | 本地摘要请求超窗时可缩短摘要输入再试 | 无安全切口、表层已变化或摘要未缩小时拒绝这次替换 |
| 给用户的意义 | 当前输入与宿主状态可以有独立保留规则 | 最近一组完整工具交互可以保留原貌 |

两端都允许历史记录和给模型的历史分开。Codex 本期核对本地摘要与分流入口，DeepSeek Harness 核对 Basic 与可选 pruner；未把一端的验证规则外推到另一端，也未把任一分支外推至所有宿主。测试结论来自仓库断言，未本地执行。

## 可写进 PRD 的一条规则

**压缩聊天历史前，把任务的已完成动作、当前约束与下一步存成可校验的任务状态。** 出行任务状态至少含已确认的路线版本、酒店订单引用、未完成动作和最新用户指令。触发压缩时记录任务版本和历史边界。压缩期间，如果用户修正过路线，重建请求前使用最新版本。跨端接续时，摘要供模型理解背景，酒店状态以真实回执为准。UI 可在额外等待超过 1 秒时显示「正在整理对话，保留当前行程」。状态装载或摘要失败时保留新指令和可追溯历史，视缺口只补查必要业务字段。出行任务完成时展示沿途快充站和数据时间。

| 故障或边界 | 验收 |
|---|---|
| 摘要省略已订酒店的事实 | 仍从权威记录读取订单，后续只查充电站 |
| 摘要生成期间收到“不走高速” | 旧候选无法覆盖新版本。下一次路线查询使用新限制 |
| 只有一个不可拆的超大地图工具结果 | 保留工具调用配对。可重取轻量道路摘要，仍超限则明确提示并保留用户指令 |
| 压缩生成长于原段或返回错误 | 不呈现“恢复完成”。按可安全推进的路径重试或回退，避免重复发起业务动作 |

建议首期验收：关键任务事实保持率 **≥99.5%**，带副作用的重复执行 **0**，压缩后首个模型请求通过上下文校验比例 **≥99%**，压缩额外耗时 **P95 ≤3 秒**。分开统计模型无关裁剪与有摘要调用的路径，避免把纯截断的时延算进摘要性能。

## 最近 24 小时默认分支更新

北京时间 **2026-12-04 09:26:46 至 2026-12-05 09:26:46**，按默认分支可达提交的提交者时间核对。

**OpenAI Codex `main`** HEAD `30a9e69edd5c433dce81f5b81f16f141e27d546f`，窗口内 74 条，以下精选 4 条，已核对提交差异及相关测试。

- **模型看到的技能目录默认省略描述。** `omit_skill_descriptions` 变为 Stable、默认开，技能名和位置仍在，设为 false 可带回描述。提示词快照与目录断言有更新。与本期相关，减少常驻前缀，作用点在技能目录。[提交 #65812](https://github.com/openai/codex/commit/30a9e69edd5c433dce81f5b81f16f141e27d546f)
- **可选缩短可重建的宿主技能路径。** 启用 `compress_skill_paths` 后对可重建路径使用根目录别名，其他路径保留完整位置。测试覆盖回退、不同根目录和预算。与本期相关，减少目录元数据。[提交 #65791](https://github.com/openai/codex/commit/75ed70fb8c90b118e8c910a5a5561a5d4013dbf0)
- **独立 Web 搜索对多数路由使用更短工具描述。** 选定模型保留使用示例，其他路由用紧凑说明，并按能力保留全文论文检索指导。部分字段从可见 schema 移除，执行层仍接受。测试覆盖模型 slug 匹配和 fallback。与本期相关，减少工具说明占用。[提交 #65811](https://github.com/openai/codex/commit/b3771f9335e0cf53510a369282d506ee191c834d)
- **TUI 切换线程时继续接收进行中的回复。** 导航期间保留运行线程订阅，返回时可用连续事件恢复已经显示的片段，断点时回到历史。测试覆盖切换中开始输出和完整结束。与压缩实现无直接关系，改善多任务切换体验。[提交 #65646](https://github.com/openai/codex/commit/592e0c28f25ad311d957f64cfcbec4a6ee73d44f)

**DeepSeek Harness `master`** 在窗口内无新提交。HEAD [`841f76d3c51966375ebed9b25512ebce4ac02079`](https://github.com/deepseek-ai/deepseek-harness/commit/841f76d3c51966375ebed9b25512ebce4ac02079) 为北京时间 11 月 28 日 19:40:37，包含 `0.2.3-alpha.3` 版本号变更。以上核对的是默认分支源码，客户端发布和部署状态未核验。
