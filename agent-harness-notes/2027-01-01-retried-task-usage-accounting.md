# 每日 Agent 源码课 38｜任务重试后，用量怎么算？

2027-01-01（北京时间）

用户在手机发起“比较三个接机停车点”，上车时任务已完成。运行中一次模型请求失败后重试，过程页还收到了重复用量。用户打开任务详情，想知道最终用了多少 token、估算费用包括哪些工作。完整答复可以已经交付，用量仍可能等待上报。

**结论**：按单位核算时，同一次尝试的更新应替换，已独立结算的新尝试应累加，缺失上报应保留为未知。Codex TypeScript SDK 在已知区间两端核算用量差额并按应用给出的费率估算。DeepSeek Harness 的 token-meter 从持久会话事件折叠已报告用量，明确区分同次更新与重试。本课不将 SDK 估算或 token 投影当作账单。

[Codex main HEAD](https://github.com/openai/codex/commit/cfbdbdcc4a6308425c91e70d30fca332f1bdd530) · [DeepSeek Harness master HEAD](https://github.com/deepseek-ai/deepseek-harness/commit/c66d0951286d8351e85186dc50d660ae2703ba4c)。静态核对源码和测试。

## Codex｜差额、分类、估算

1. TypeScript SDK 的 `estimateCost` 接收 before/after 用量，或明确声明无此前用量的 `new`。单模型 turn 路径要由调用方给出覆盖全区间的模型；account 路径按模型、速度和推理档分组，它没有轮次 ID，仍会给出 `snapshot_lag`，因为更新可能延迟或夹带并发工作。[输入与结果合同](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/typescript/src/cost.ts#L25-L64) · [来源与完整性检查](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/typescript/src/cost.ts#L161-L216)
2. `tokens` 从包含缓存的输入总数减去 cache read 和 write，得到独立桶。推理已计入输出，不重复加。`usageDeltas` 匹配前后分组，任何组缩小或消失都会拒绝用该区间报价，避免分组重分配被当作新增。`costUsd` 计算各桶增量乘每百万 token 费率。缺模型、费率或用量时返回原因；完全无可报价组时金额为 null，有可报价组时返回小计。重叠或未经确认独立的子 Agent 用量会被略过。[分桶、差额与金额](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/typescript/src/cost.ts#L95-L157) · [归因与小计](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/typescript/src/cost.ts#L168-L239)
3. 测试覆盖去掉既有用量、子 Agent 重叠和分组重排。费率由调用方提供，helper 自身不取价格，也不提供供应商结算证明。本文只讨论该 TS helper。[区间和重叠测试](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/typescript/tests/cost.test.ts#L37-L126) · [SDK 用法](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/sdk/typescript/README.md#L487-L512)

## DeepSeek Harness｜从事件重放累计用量

1. `usageOf` 从已持久化的 `assistant/message` 或 `assistant/attempt` 读取已报告用量，优先取消息自带用量，否则读取 stream 的最后一个 usage 样本。缺样本时投影维持原状态。`bucketsFrom` 接收已归一化的非缓存输入、缓存读、缓存写、输出，输出中的推理不另计。[用量分类](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/llm/token-meter/src/usage-projection.ts#L21-L43) · [事件取样](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/llm/token-meter/src/usage-projection.ts#L81-L86)
2. `tokenUsageProjectionDefinition` 对同 turn、同 step 的开放替换槽，将旧样本从累计值减去，再加入新样本，避免重复计算。匹配的 `llm/retry-started`，或带 finish 的 `assistant/attempt`，关闭原替换槽，使下一次尝试另行累加。测试覆盖重复终值、样本替换、重试累加及没有最终助手消息仍保留样本。[事件折叠](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/llm/token-meter/src/usage-projection.ts#L104-L148) · [重试回归](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/llm/token-meter/tests/token-usage-projection.spec.ts#L141-L282) · [无最终消息仍保留用量](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/llm/token-meter/tests/token-usage-projection.spec.ts#L320-L331)
3. 证据覆盖挂载 token-meter 的会话投影。初始化时投影为零桶，缺用量事件不会增加；因此零桶不能作为已结算零费用的证据。已查投影及计量服务，未在该路径核对到按 USD 费率生成金额。用于预计下一个请求压力的测量另有逻辑。[请求压力测量](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/llm/token-meter/src/index.ts#L129-L184)

共同点是每个计量单位只应计一次。Codex 的快照法适合应用做指定区间预算归因，但依赖两个一致的端点和可用费率。DeepSeek 的事件法使同一步重试可以按已观测的尝试重建，依赖事件完备性。示意：尝试 A 的输出样本从 20 更新为 30，结算后尝试 B 报告 40，这两次输出合计 70。若 B 未报告，只能确认 30，且标记覆盖不全。

## PRD｜任务完成和用量确认各自推进

触发：接机停车点任务开始时记录任务 ID，为每次逻辑模型尝试记录 attempt ID、路由、用量样本和终态。跨端显示“结果已就绪”和独立的“用量待同步／部分估算／估算可用”。价格用版本化费率，仅报已匹配完整用量与费率的小计，供应商对账另有状态。责任端按任务和尝试去重，不让手机和座舱分别累计同一次调用。判断完成：任务结果写回后即可使用；承诺覆盖范围内的用量齐全、对应费率匹配后才展示完整估算。

验收：A 先报 20 再报 30，随后重复回放 30；B 重试报 40。两端均显示 70。若 B 用量缺失，结果仍可看，估算只标注已确认 30 及覆盖不全。若迟到用量回补，更新同一任务估算版本。建议指标：1 万组双端重放和重复事件中，重复计量与缺失被当成零费用均为 0；最后必要用量到达后两端状态一致 P95 ≤ 2 秒。

## 最近 24 小时默认分支更新

北京时间 2026-12-31 09:38:58 至 2027-01-01 09:38:58。逐仓按默认分支提交者时间查询，均无新提交。

- Codex main。最新公开发布 [rust-v0.181.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34) 为北京时间 12 月 29 日 01:39:14 的预发布，早于窗口。
- DeepSeek Harness master。最新公开发布 [dsh-v0.4.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.1) 为北京时间 12 月 29 日 21:06:03 的预发布，早于窗口。
