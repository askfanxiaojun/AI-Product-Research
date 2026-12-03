# 每日 Agent 源码课 · 第 09 期｜停车位可能已订，Agent 崩溃后该不该重试？

2026-12-03 · 崩溃恢复与去重 · 阅读约 8–10 分钟

你对出行助手说：「订明早机场停车位，订好后把入口发到车机。」停车服务可能已经创建订单，但助手进程在记录回执前退出。手机重连，车机也加载任务。两端都看见“未完成”，该重新预订，还是只补发入口？

**先恢复证据，再决定是否执行。** 会话里有工具调用记录、业务系统确认订单、用户收到入口，是三个不同的事实。两套框架都能保存中断前的历史。Codex 的受管重启路径满足条件时会尝试发起续跑，提示模型先核对现实状态。DeepSeek Harness 在持久化会话恢复时先把未结算的调用标记为结果未知。预订系统仍需提供自己的查询、幂等或对账能力。

## 四个时间点决定重启后能信什么

1. **用户输入被接纳。** 这条逻辑请求进了会话或队列。客户端可以用同一请求身份重试。
2. **工具调用意图已持久化。** 系统知道曾准备执行或开始调度预订。它还需要外部回执来确认是否创建了订单。
3. **外部系统过账。** 订单可能已经存在，即便本地还没有结果。
4. **回执可恢复。** 重启后能查到订单号，后续可以只补发停车场入口。

最危险的断点在第 3 和第 4 项之间。对于带副作用的调用，业务方案必须处理“已发出、结果未知”，尤其是供应商成功但响应丢失的情况。

## Codex｜受管重启先校验旧轮，满足条件才启动续跑

- **保存交接。** `daemon_recovery_snapshot()` 选择可持久化、非临时的根线程。核心 `interrupted_turn()` 只记录已写入输入的普通活动轮次，并要求单一本地环境，使用线程配置。新进程的 `start_recovery()` 读交接快照后移除文件，再后台恢复线程。交接文件读走后又退出，是一次需要业务另行对账的窗口。本文查的是受管 daemon 的交接路径，突然掉电或无交接文件的重启不在这条自动续跑的证据范围内。[快照选择 · daemon_snapshot.rs 15–52](https://github.com/openai/codex/blob/9a7a72906e37b12b40e1a2d7b9360242faeac56a/codex-rs/app-server/src/request_processors/daemon_snapshot.rs#L15-L52) · [候选轮次 · daemon_recovery.rs 22–55](https://github.com/openai/codex/blob/9a7a72906e37b12b40e1a2d7b9360242faeac56a/codex-rs/core/src/session/daemon_recovery.rs#L22-L55) · [消费交接 · daemon_thread_recovery.rs 31–49](https://github.com/openai/codex/blob/9a7a72906e37b12b40e1a2d7b9360242faeac56a/codex-rs/app-server/src/daemon_thread_recovery.rs#L31-L49)
- **校验并续跑。** `continue_daemon_turn()` 重读 rollout。快照轮次必须仍是最后启动的轮次，且还没有匹配的完成或中断事件。找不到此前上下文、当前本地环境与快照不符，或权限配置有变化，都会退出这条续跑路径。满足条件后，先为旧轮追加 `TurnAborted(Interrupted)`，再以内部上下文请求 `continue_turn_if_idle()`，指导模型从保存的对话继续，并在重做可能已完成的动作前检查状态。准入锁下还检查预期前序轮次与活动槽，已有替代工作或当前忙碌时跳过。这里的去重针对恢复候选与续跑准入。[旧轮校验 · daemon_continuation.rs 23–90](https://github.com/openai/codex/blob/9a7a72906e37b12b40e1a2d7b9360242faeac56a/codex-rs/app-server/src/request_processors/daemon_continuation.rs#L23-L90) · [旧轮终态和续跑 · daemon_continuation.rs 91–141](https://github.com/openai/codex/blob/9a7a72906e37b12b40e1a2d7b9360242faeac56a/codex-rs/app-server/src/request_processors/daemon_continuation.rs#L91-L141) · [准入保护 · turn_input.rs 703–729](https://github.com/openai/codex/blob/9a7a72906e37b12b40e1a2d7b9360242faeac56a/codex-rs/core/src/session/turn_input.rs#L703-L729)
- **测试可见行为。** 受管重启测试检查：恢复可在客户端重连前启动；旧轮为 `interrupted`，续跑轮先为 `inProgress`，随后完成；两轮 ID 不同，且续跑轮没有新增用户消息项。接续所用历史包含原始输入与内部继续指令。该测试核对了会话行为，供应商写入是否重复仍要看工具和业务接口。[受管重启回归 · daemon_update_recovery.rs 842–917](https://github.com/openai/codex/blob/9a7a72906e37b12b40e1a2d7b9360242faeac56a/codex-rs/app-server/tests/suite/v2/daemon_update_recovery.rs#L842-L917)

## DeepSeek Harness｜先补齐中断日志，再按层处理重试

- **先拿写权限，再修复日志。** `resumeWith()` 对同一 Session 先打开写句柄，再读持久日志。它调用 `interruptedTurnClosers()`，把合成记录通过同一个句柄追加，随后用完整前缀恢复会话。 `openTurnClosers()` 为未回答的工具请求补结果、给打开的 step 补 `step/end`、最后补 `turn/end(interrupted)`。日志已经闭合时返回空数组。回归验证活 Agent 持有写句柄时，第二个恢复者不能修复它的活动轮次。[写句柄与恢复 · index.ts 794–835](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/index.ts#L794-L835) · [合成终态 · repair.ts 53–97](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/session/src/repair.ts#L53-L97) · [并发写者与持久修复测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/tests/resume.spec.ts#L499-L542)
- **区分未见调度和结果未知。** `ToolCallRecovery.observe()` 按调用 ID 跟踪助手提出的工具请求、`tool/call` 与真实的 `tool/result`。对悬空调用，`results()` 将缺少调用记录的请求标为 `TOOL_NOT_STARTED`，已有调用记录、缺结果的请求标为 `TOOL_OUTCOME_UNKNOWN`。如果加载 `session-checkpoint-policy` 且走有 Agent 的顶层工具路径，插件在工具体运行前 flush，flush 失败时不下发。硬崩溃测试先看到副作用标记，再读到持久调用与合成的 unknown 结果。自定义宿主应核对插件与持久化后端。无调用记录只能在已验证的调度前持久化契约下作为自动补发依据。[调用与结果归因 · repair.ts 105–193](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/session/src/repair.ts#L105-L193) · [副作用前检查点 · index.ts 53–82](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/session/session-checkpoint-policy/src/index.ts#L53-L82) · [副作用已发生但回执缺失的测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/session/session-checkpoint-policy/tests/crash-recovery.e2e.ts#L106-L120)
- **去重分两层。** 若领走了输入但还没打开 step，恢复流程调用 `inbox.restoreInterrupted()`，按消息 ID 跳过队列里已有的项。测试验证恢复后它只出现一次，Agent 保持 idle，后续唤醒按顺序执行。普通 Web prompt 的 `hasPromptRequest()` 则从会话的 inbox 插入或用户消息事件重建请求收据，同一 Session 内匹配到已有 `requestId` 时返回 `accepted: true`，避免再次接纳。它只能匹配读到的历史，接纳应答也不表示工具已执行。[恢复时返还输入](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/index.ts#L621-L635) · [按消息 ID 跳过已排队项](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/inbox.ts#L158-L180) · [输入返还一次的测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/tests/resume.spec.ts#L545-L579) · [Web prompt 入口](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/api/session-controller/src/commands.ts#L336-L345) · [请求收据与去重](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/api/session-controller/src/commands.ts#L385-L436)

## 同一个停车预订，两种恢复策略

| 需要回答的问题 | Codex 受管 daemon 路径 | DeepSeek Harness 持久化恢复路径 |
|---|---|---|
| 旧轮次如何结束 | 满足续跑条件时，为旧轮追加 Interrupted | 用写句柄补齐中断轮次及缺失工具结果 |
| 会不会自动推进 | 满足前序、空闲、环境与权限条件时尝试新轮 | 所查的恢复函数修复并重新发布会话。尚未进入 step 的输入可返队，测试中等待下一次唤醒 |
| 能证明哪种去重 | 快照一次消费，拒绝已终结或被替代的旧轮续跑 | 写所有权阻止并发修复，消息 ID 和请求 ID 解决各自范围内的重复 |
| 外部订单结果未知 | 给模型检查实际状态的内部指令 | 为悬空工具调用提供显式 unknown 结果，携带核对或向用户确认的指引 |

**架构推断。** 自动续跑降低受管重启后的用户等待，但自主恢复越积极，越需要工具层能查询或安全重试。先补齐会话事实便于 UI 显示“结果待核实”，代价是恢复链路还要决定由谁唤醒、何时推进。两个框架都没有在所查链路中替外部预订 API 提供一次性执行保证。这里阅读了 Codex 的交接快照、rollout、续跑准入与测试，以及 DeepSeek Harness 的恢复、日志修复、checkpoint、inbox 和 Web prompt 收据。测试均为仓库断言的阅读结果。

## 可写入出行助手 PRD 的规则

**跨端共用一条预订操作记录。** 用户确认时，服务端先保存稳定 `operationId`、确认过的参数、当前阶段与供应商幂等键。参数不可在同一操作身份下悄悄变化。调用前把意图写入持久存储。进程重启、客户端重连或响应超时后，如果看到已发出且缺少最终回执，统一进入「正在核实预订」，用原订单关联号或原幂等键向供应商核对。查到已订便保存订单号、继续发送入口。查询结果仍可能受最终一致性影响，按供应商约定继续核实，不能用一次“查无”直接提交新订单。供应商提供可靠幂等时才允许按规则用原键重试；其他情况保持待核实，提供人工确认路径。

| 故障注入 | 验收 |
|---|---|
| 调用前崩溃，日志只有预订意图 | 在确认未下发且原确认有效时，用原操作 ID 恢复。两端看到同一条预订 |
| 供应商已创建订单，助手持久化回执前崩溃 | 两端先显示核实中。对账认领原订单，只补发入口，不生成第二张订单 |
| 手机与车机同时发起恢复，且供应商第一次查询超时 | 恢复只推进一次，界面保持结果待核实，不出现“预订成功”或“预订失败” |
| 同一操作 ID 被用于不同时间或停车场 | 服务端返回冲突，要求用户确认新的预订操作 |

完成条件是**查到或收到供应商的最终回执并持久化订单号**。车机交付记录单独用同一操作 ID 关联，UI 可显示「已预订 · 入口待同步」。建议验收值：在供应商查询正常的故障注入样本中，恢复到可核实状态或已核实结果 P95 ≤ 3 秒，成功对账后双端状态同步 P95 ≤ 1 秒；重复订单、无回执误报成功均为 0。按供应商统计结果未知占比与未知状态停留时长。

## 最近 24 小时默认分支更新

北京时间 **2026-12-02 09:10:49 至 2026-12-03 09:10:49**，按默认分支可达提交的提交者时间核对。

**OpenAI Codex `main`** HEAD `9a7a72906e37b12b40e1a2d7b9360242faeac56a`，窗口内 76 条。以下精选 4 条，均核对提交差异和相关测试改动。

- **在排队与恢复中保留客户端轮次 ID。** 队列编辑、手动或自动启动、恢复同一轮时能把来源 ID 带到轮次归因。Steer 保留原活动轮次 ID，内部续跑不用客户端 ID。覆盖队列持久化、旧历史和并发。与本期直接相关，改善客户端对账，业务幂等仍依赖独立凭证。[50372d4b24e7237949b9567b9a3be506e7c87101](https://github.com/openai/codex/commit/提交 #65369)
- **TUI 重连只处理受影响的后端。** 原先一个后端重连可能丢掉另一个后端的待处理请求。现在保留其他连接的工作，并拒绝退役连接的迟到回调。回归覆盖跨后端待办与陈旧完成回调。与本期相关，作用在客户端连接恢复。[ed3ccd4c217d3c22eb963467fc87c5e4bd054642](https://github.com/openai/codex/commit/提交 #65154)
- **MCP 支持会话级审批复用。** 宿主配置审批存储后，符合条件的宿主工具授权可跨恢复复用，按成员、线程、工具注册与关联账户约束，调用前重验。测试覆盖恢复、压缩、分叉隔离及存储失败。与本期相关，恢复后可少弹一次审批，仍需校验现有授权。[40c425a380d5bf66808036a7c075934766c06dc2](https://github.com/openai/codex/commit/提交 #65348)
- **切换 Cloud 线程时并发加载首屏历史。** 原先条目页等轮次元数据页。准备恢复时可并行请求，测试验证两条读取重叠，并保留真正的条目读取失败。改善切换体验，和本期的进程崩溃续跑是不同路径。[53052950cb8564d5d570eb3121a686f491d50820](https://github.com/openai/codex/commit/提交 #65364)

**DeepSeek Harness `master`** HEAD [`841f76d3c51966375ebed9b25512ebce4ac02079`](https://github.com/deepseek-ai/deepseek-harness/commit/841f76d3c51966375ebed9b25512ebce4ac02079)，北京时间 11 月 28 日 19:40:37。窗口内无新提交。该 HEAD 有 `0.2.3-alpha.3` 版本号变更。上面的结论以合入源码为准，客户端发布或部署状态未核验。
