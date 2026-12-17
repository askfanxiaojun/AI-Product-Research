# 每日 Agent 源码课 · 第 23 期｜会话分支的历史截点与状态继承

北京时间 2026 年 12 月 17 日

你在手机上做了周末自驾计划，原会话里已确认走高速，后来还加入了酒店附件。上车后你说「保留原方案，从选高速以前另试一条走国道的路线。」系统需要知道从哪里截断，酒店附件是否随分支继承，以及自动任务是否可执行。用户要的成果是一个可以比较的备选方案。

**核心结论。** 分支至少有三个可独立验收的边界：历史截点、独立状态继承和执行授权。Codex 的 App Server 支持按轮截断，回归覆盖后来加入的线程附件仍被继承。DeepSeek 的普通 Session fork 可按存储事件精确截断，测试可排除后来出现的标题与模型选择，并显式关闭被截断的工具和轮次。产品要把这些差异写进分支继承规则。

GitHub 默认分支 HEAD：[Codex main `f12b2a89fd3044bae94badbae16c3b1872f661c0`](https://github.com/openai/codex/commit/f12b2a89fd3044bae94badbae16c3b1872f661c0) · [DeepSeek Harness master `d87fa15ef2c744cab21b4684eb7bd3d882c36a39`](https://github.com/deepseek-ai/deepseek-harness/commit/d87fa15ef2c744cab21b4684eb7bd3d882c36a39)。

## Codex｜轮次截点与线程状态分别处理

1. App Server `thread_fork_inner` 接受 `lastTurnId`（保留到指定已结束轮）或 `beforeTurnId`（排除指定轮及之后），二者互斥。分页存储把它们变成 `ThroughTurn` 或 `BeforeTurn`，交给 `prepare_fork`。旧 rollout 调用对应的截断函数。协议将 `beforeTurnId` 标为实验性，`lastTurnId` 在此定义中没有该标记。[参数 L645–656](https://github.com/openai/codex/blob/f12b2a89fd3044bae94badbae16c3b1872f661c0/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L645-L656) · [分页路径 L5788–5848](https://github.com/openai/codex/blob/f12b2a89fd3044bae94badbae16c3b1872f661c0/codex-rs/app-server/src/request_processors/thread_processor.rs#L5788-L5848) · [旧路径 L6002–6034](https://github.com/openai/codex/blob/f12b2a89fd3044bae94badbae16c3b1872f661c0/codex-rs/app-server/src/request_processors/thread_processor.rs#L6002-L6034)
2. 历史截点与关联状态可以不同步。集成测试先把附件加入原线程，再按更早的轮截断，确认新线程仍继承那条附件记录，且附件有自己的新 ID。测试也检查来源线程 ID 和原文件内容。由此可见，按轮回到过去只决定此次继承的历史窗口，关联资源有独立规则。[thread_fork.rs L747–861](https://github.com/openai/codex/blob/f12b2a89fd3044bae94badbae16c3b1872f661c0/codex-rs/app-server/tests/suite/v2/thread_fork.rs#L747-L861)
3. 对符合条件的持久分支，实验性 `deferGoalContinuation` 可携带源线程**当前**目标并延后初次自动续跑，下一次显式 turn 会接管目标生命周期。该选项和 ephemeral 互斥，目标继承路径还检查 Goals 开启及状态库可用。它关乎目标续跑，这个字段的证据范围并不覆盖所有后台能力。[目标继承 L6155–6180](https://github.com/openai/codex/blob/f12b2a89fd3044bae94badbae16c3b1872f661c0/codex-rs/app-server/src/request_processors/thread_processor.rs#L6155-L6180) · [协议 L727–732](https://github.com/openai/codex/blob/f12b2a89fd3044bae94badbae16c3b1872f661c0/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L727-L732)

## DeepSeek Harness｜精确到存储事件，截到进行中也会收尾

1. `fork` 将 `atSeq` 变成精确的包含式事件边界。省略时，`resolveForkBoundary` 取最后一个已闭合轮，再纳入其后符合条件的独立事件，遇到下一轮、下一步或排入的输入即停止。精确截点只取请求指定的存储事件，冷读在内存生成的收尾记录不参与选边界。[commands.ts L233–253](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/packages/api/session-controller/src/commands.ts#L233-L253) · [独立事件规则 L24–43](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/packages/api/session-controller/src/fork-cut.ts#L24-L43) · [边界解析 L81–97](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/packages/api/session-controller/src/fork-cut.ts#L81-L97)
2. `forkSession` 被动观察源会话，读取存储前缀，生成新的 Session ID，调用 `source.data.fork` 持久化，再按源 Agent preset 组装并发布新 Agent。分支可挂到源工作区，应用应另外定义外部资源隔离。两个测试验证精确切点排除后来标题，以及模型路由从截点内的请求头重建，忽略后来的模型切换。[创建实现 L271–319](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/packages/api/session-controller/src/commands.ts#L271-L319) · [标题测试 L686–699](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/packages/api/session-controller/tests/session-fork.host.spec.ts#L686-L699) · [模型继承测试 L775–812](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/packages/api/session-controller/tests/session-fork.host.spec.ts#L775-L812)
3. 截到工具正在运行的存储事件时，冷分支测试断言源 Agent 没有恢复，子会话加入 `session/end-seed`、工具结果未知及 `turn/end: forked`。结果未知需要应用按证据处理。装载 goal driver 时，恢复的 active 目标在分支上保持 disarmed，直到获得显式授权恢复。[截断测试 L745–771](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/packages/api/session-controller/tests/session-fork.host.spec.ts#L745-L771) · [driver 行为 L53–57](https://github.com/deepseek-ai/deepseek-harness/blob/d87fa15ef2c744cab21b4684eb7bd3d882c36a39/packages/goal/goal-round-driver/README.md#L53-L57)

本期核对源码与测试断言，未本地运行测试。上述为普通线程与会话的指定实现路径，侧聊和子 Agent 有自己的入口与规则。

## 取舍与用户体验

| 问题 | Codex 所查路径 | DeepSeek 所查路径 |
| --- | --- | --- |
| 从哪儿分 | 按命名轮次包含或排除 | 按存储事件序号，普通默认取闭合轮加独立事件尾部 |
| 业务状态跟着历史走吗 | 附件和可选目标快照各有继承规则 | 截点内模型事件可决定模型选择，preset 和 Workspace 另读 |
| 在途工作如何呈现 | 选已闭合轮可避开在途历史，目标有试验性延后续跑参数 | 精确切开在途执行可生成结果未知和 forked 收尾 |

**产品推断。** 轮次边界更容易映射到用户能指出的一条回复。事件边界更适合调试或精准编辑。两边都说明分支创建成功只证实形成了新的会话分支，跨端业务状态需要另外核对。对已发出的酒店预约，应先按原操作号查状态。

## PRD｜国道方案先进入草稿，用户采用后再车端生效

- 触发：用户从某条回复选择「从这里另试方案」。产品校验该点是已完成的历史版本，以来源会话 ID、版本和操作 ID 幂等创建新分支。
- 继承：携带仍获授权的起终点和预算。实时路况重新查。酒店确认单在有效权限下可作为只读参考，原订单不进入分支的写入计划。新分支的定时任务、预订、导航切换和长期记忆写入均需明确授权。
- 反馈：分支落库后显示「已创建国道备选，正在核对路况」。完成来自有效路线、出发与预计到达时间。用户点击采用后，以原行程版本做并发校验，只有导航收到新路线回执才显示「已切换」。
- 主验收：父会话正在写入酒店预约，客户端在早一个完成轮并发发送两次相同分支请求。断言只生成一个草稿，原预约回执只归父任务，新分支执行零次下单。再测手机修改原路线后，座舱提交旧的采用请求，服务应发现版本冲突并展示当前方案。
- 建议指标：各故障点注入 1,000 次，重复分支、跨分支写入、未确认导航切换均 0 次。正常网络下，分支请求至两端可见草稿 P95 ≤ 2 秒。路线计算耗时独立记录。

## 最近 24 小时默认分支更新

北京时间 **2026-12-16 09:20:05 至 2026-12-17 09:20:05**。Codex `main` 81 个提交，DeepSeek Harness `master` 16 个提交，按默认分支可达提交时间统计，含合并与普通提交。以下为精选。

- **Codex · 分支 Agent 避免冗余推理档位更新**。没有继承基线时，用首个请求的档位建立基线。测试覆盖继承 medium 并仅在改为 high 时追加配置更新。直接涉及分支 Agent 的请求构造。 [97e38a4](https://github.com/openai/codex/commit/97e38a422d6c5eb733f07b22487090cb354bcf98)
- **Codex · 本地 rollout 支持可选图像分离存储**。默认继续内联。开启 rollout_image_blobs 后写引用，关闭开关仍可读已有引用。回归覆盖分支间图像归属、按需读取与删除失败。直接涉及带附件的会话分支。 [f12b2a8](https://github.com/openai/codex/commit/f12b2a89fd3044bae94badbae16c3b1872f661c0)
- **DeepSeek · 多步工具任务可提示简短进度**。挂载 progress-updates 插件时向系统提示注入自然节点汇报规则，测试验证挂载后的提示项。作用是引导模型反馈，独立于分支机制。 [4ed4fe5](https://github.com/deepseek-ai/deepseek-harness/commit/4ed4fe5b487a51dd168529f8b611c230fffb59af)
- **DeepSeek · Linux AppImage 启动入口处理文件移动**。调整挂载隔离和启动器移动处理。回归覆盖确认期间移动 AppImage、仅在准备已批准重启时锁定。属于桌面部署可靠性。 [3f68b58](https://github.com/deepseek-ai/deepseek-harness/commit/3f68b580dd0cc0446f2ec805396773d8015084b5)

以上是源码合入。窗口内另有 Codex [v0.180.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.2) 等预发布及 DeepSeek [v0.3.0-rc.3 候选版](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.3)。精选提交与安装包的包含关系未逐项核验。
