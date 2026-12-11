# 每日 Agent 源码课 · 第 17 期｜子 Agent 的委派、边界与结果回传

北京时间 2026 年 12 月 11 日

## 一份行程，两路调查，谁有权说「安排好了」？

你对手机助手说「明天 9 点到会场，帮我比较自驾和高铁，先别下单，上车后告诉我怎么走。」主 Agent 委派两项只读调查。高铁子 Agent 查到班次和进站时间，自驾子 Agent 先回了一条交通信息，停车入口仍在核实。你上车时问「可以出发了吗？」这时主 Agent 已收到消息，也可能已经从等待工具返回。能不能给出最终建议，要看主 Agent 是否拿到了满足任务约束的证据。

**核心结论。** 委派回执、子 Agent 消息、子任务终态和父任务交付是四个事件。Codex V2 的自动回报走父线程邮箱；DeepSeek 的本地委派在收尾时组装结算通知，投向直接父 Agent。两边的等待工具都可能被其他输入唤醒。用户可见的完成应由父 Agent 根据任务契约判定，不能从「收到事件」推导。

默认分支与快照：[Codex main `a40ef12df07a0f47fdccf1894287a14c147bd72d`](https://github.com/openai/codex/commit/a40ef12df07a0f47fdccf1894287a14c147bd72d) · [DeepSeek Harness master `da0d9842537f4ce472691d53ad9467eaa5a0b0a8`](https://github.com/deepseek-ai/deepseek-harness/commit/da0d9842537f4ce472691d53ad9467eaa5a0b0a8)。前 16 期已归档，本期聚焦父子责任，不重讲第 5 期的工具并行调度。

## Codex V2｜派发时绑定父子线程，自动结果进入父邮箱

1. **发任务。** `handle_spawn_agent` 把任务名、消息、角色和 fork 选项传给线程启动器。`thread_spawn::prepare` 用父路径拼接任务名，并记录父线程和子代深度。成功回给模型的是任务名等引用，实际结果之后才到。[spawn.rs L109–145](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L109-L145) · [thread_spawn.rs L171–198](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/src/thread_spawn.rs#L171-L198)
2. **划边界。** 所查 V2 工具省略 `fork_turns` 时默认为 `all`，`none` 走无历史 fork 分支；传正整数也按全历史兼容处理。无历史 fork 仍有环境、插件等继承逻辑，不能当成最小权限。出行产品若只需起终点和到达时间，可以显式选无父历史，并在业务层绑定只读工具能力。[参数 L231–257](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L231-L257) · [历史选择 L882–909](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/src/agent/control/spawn.rs#L882-L909) · [环境与插件 L739–761](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/src/agent/control/spawn.rs#L739-L761)
3. **收结果。** `notify_parent_of_terminal_turn` 依据线程来源找到直接父线程并格式化结果，走 `InterAgentCommunication`，类型为 `Result`、`trigger_turn=false`。成功时还可向发起线程发单独的完成活动项。V2 的 `wait_agent` 在邮件活动、用户插话或超时后返回，等待结果本身描述唤醒原因。测试验证父请求收到 `agent_message`，用例分别覆盖成功和终态错误。此处是 V2 链路；同一控制器明确跳过 V3 成功自动回报，由该版本的 worker 自行报告。该 SHA 中 `multi_agent_v2` 标记 Stable，默认值 false，实际路径取决于配置和运行模式。[完成活动 L53–92](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/src/agent/control/completion.rs#L53-L92) · [结果路由 L95–143](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/src/agent/control/completion.rs#L95-L143) · [等待 L65–107](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/src/tools/handlers/multi_agents_v2/wait.rs#L65-L107) · [测试断言 L2909–2925](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/core/tests/suite/subagent_notifications.rs#L2909-L2925) · [开关 L1867–1878](https://github.com/openai/codex/blob/a40ef12df07a0f47fdccf1894287a14c147bd72d/codex-rs/features/src/lib.rs#L1867-L1878)

## DeepSeek Harness｜由 provider 选上下文，本地运行时负责结算

1. **发任务。** `tool-subagent` 根据挂载的 provider 注册工具。执行时把 prompt、父 Agent、可选 preset 与深度上限交给 `startActivation`，指定 `delivery: 'parent'`，返回 activation 名称。本地 manager 记录子会话身份、准备上下文并把委派消息放进子 Agent 队列。[tool-subagent/src/index.ts L340–380](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent/src/index.ts#L340-L380) · [manager.ts L355–438](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/manager.ts#L355-L438)
2. **划边界。** 本地 spawn provider 不复制父对话，fork provider 则复制到父会话最后一个 `turn/end` 的事件前缀。manager 在异步启动前捕获权限设置，并计算子代深度。审批服务存在时，本地子会话种入 `never` 审批策略，约束其申请扩大范围。数值深度限制要求 provider 声明可执行该限制，也可把预算交给 provider 管理。这些事实限于所读的本地 provider 路径，外部 provider 的执行契约需另查。[spawn L38–59](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent-spawn-in-process/src/index.ts#L38-L59) · [fork L46–77](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent-fork-in-process/src/index.ts#L46-L77) · [权限 L237–279](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/child-agent.ts#L237-L279) · [深度 L39–58](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/child-agent.ts#L39-L58) · [工具配置 L152–179](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent/src/index.ts#L152-L179)
3. **收结果。** 收尾后 `notifySettlement` 对 `delivery: 'parent'` 查找仍有效且同根的直接父 Agent。`createSettlementMessage` 附停止原因、最后的文本及可用结构化结果，并保留子会话来源。父 Agent 空闲时通常走 queue，忙时走 steer。选装控制工具 `wait_agent` 等的是父 Agent 的下一步输入，返回 `timedOut`。测试验证子 Agent 不调用 `send_message` 也能送回最后答案；通过带 `outputSchema` 的服务调用还验证了结构化结果。该结构化路径的测试不能证明模型侧 `subagent` 工具默认要求结构化输出。[结算投递 L1305–1345](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/manager.ts#L1305-L1345) · [停止原因 L106–128](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/continuation-messages.ts#L106-L128) · [通知 L141–175](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/src/continuation-messages.ts#L141-L175) · [等待 L84–118](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/tool-subagent-control/src/wait-agent.ts#L84-L118) · [父端测试 L16–74](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/subagent/subagent/tests/parent-result.spec.ts#L16-L74)

以上为默认分支的源码与测试断言，未本地运行测试。

## 同一个出行问题下的取舍

| 问题 | Codex V2 | DeepSeek 本地 provider |
| --- | --- | --- |
| 子 Agent 看到多少历史 | 在 spawn 工具调用时选；当前实现省略即全量 | 由接入的 provider 决定；spawn 无父对话，fork 只复制已结束轮的前缀 |
| 子任务结果怎样回父级 | 线程来源绑定接收方，自动结果进入父线程邮箱，不主动开启新轮 | 结算消息带来源和停止原因，按父 Agent 状态排队或引导 |
| 等待返回时可以播报吗 | 邮箱活动或用户输入都可能唤醒；要检查具体任务结果 | 有新输入也可能是其他消息；要检查具体任务结果 |

推断：逐次选择上下文更灵活，接入层固定 provider 更便于产品把委派模板绑定到特定能力范围。调用层的无历史模式、只读角色、数据访问和授权是不同控制面。对子 Agent 结果应保留来源与业务状态，父级才能区分「拿到返程班次」和「整份行程已经可执行」。

## PRD｜父 Agent 持有出行任务，子 Agent 返回带证据的选项

- **触发。** 用户要求比较两种方式时创建父任务与两个只读子任务。委派输入只含到达时间、必要起终点和约束，默认不含完整聊天、联系人或购票权限。用 `task_id + assignment_id + revision` 标识结果归属。
- **状态。** 委派被接受后显示「正在比较」。只有满足字段契约的终态才把一个选项标为「已核实」。关键字段为预计到达、时间来源和更新时间。子 Agent 的进度、失败或无字段终态独立记录。若用户将到达时间改为 8:30，递增 revision，旧版本的迟到结果只进历史。
- **反馈与完成。** 手机和座舱读取同一父任务快照。两种方案都已核实，且主 Agent 完成对比，才报「比较完成」。到了播报时限只有一条有效路线，可以给建议并说另一条还没核实，父任务标为「部分完成」。用户原要求先别下单，整个比较任务不授予写权限。
- **主验收。** 自驾子 Agent 先发进度，再卡在停车入口。高铁子 Agent 交回终态。等候期间用户把到达时间改成 8:30，随后旧版自驾结果到达。断言进度和等待唤醒都不触发完成播报，旧结果不覆盖新版本，座舱只显示当前版本的已核实方案。
- **边界验收。** 子 Agent 成功结束但没有关键字段、重复发进度和终态、直接父 Agent 不可用，分别检查部分结果保留、终态合并去重、父任务不被无证据推进。同时断言零次预订调用。
- **建议指标。** 每个故障场景注入 1,000 次。误报完成率、旧版本结果污染率、越权写入次数均为 0；父服务接收有效终态到在线手机和座舱一致展示，P95 ≤ 2 秒。

## 最近 24 小时默认分支更新

北京时间 **2026-12-10 09:26:11 至 2026-12-11 09:26:11**。按 GitHub 默认分支的提交时间查询。Codex `main` 77 个提交，精选 4 项。DeepSeek Harness `master` 无新提交。[Codex 提交记录](https://github.com/openai/codex/commits/main/) · [DeepSeek 提交记录](https://github.com/deepseek-ai/deepseek-harness/commits/master/)

- **独立子 Agent 压缩成功不再报任务完成**。单独的上下文压缩可以顺利结束，却没有回答父 Agent。现在跳过这种成功回报，压缩失败仍沿原路径报告，轮内压缩留在原轮。托管子线程回归同时检查普通空回复有报告、单独压缩无额外报告。直接影响本期结果回传。 [提交 fa16aac](https://github.com/openai/codex/commit/fa16aac8053cba61278a31911cd0ea63971f950a)
- **codex exec --json 补齐子 Agent 与工具活动**。缺少专门线程项的工具尝试以前可能漏报。现在补通用事件，避免和专门事件重复，并输出更多协作与子 Agent 活动；通用项省略参数和结果。测试覆盖去重、未结束调用及 CLI 输出。影响集成可观测性。 [提交 5a580e6](https://github.com/openai/codex/commit/5a580e67d958dfea33c32f32091c602ccfbd057d)
- **TUI 切换会话时保留子 Agent 视图**。运行期间切走再回来，可保留符合条件的子 Agent 视图、事件订阅和侧聊草稿。旧实现从历史重建，可能遗漏尚未持久化的流式输出。测试覆盖草稿、流式内容、订阅清理和模型访问元数据。影响用户查看进度。 [提交 524f768](https://github.com/openai/codex/commit/524f768e2328f24cafd5103570be723bf342a8a8)
- **打开 Cloud 任务时先显示只读预览**。Command Center 打开任务的等待期间可滚动看近期消息；展示前重验登录，切换实时流前可取消。测试覆盖预览、取消边界及缓存撤回。影响 Cloud 打开体验，与子 Agent 的结果投递独立。 [提交 a40ef12](https://github.com/openai/codex/commit/a40ef12df07a0f47fdccf1894287a14c147bd72d)

以上为默认分支合入。JSONL 项需使用 `codex exec --json`，Cloud 预览属于 Command Center 的 Cloud 任务入口。窗口内 GitHub 发布了 Codex [rust-v0.177.0 稳定版](https://github.com/openai/codex/releases/tag/rust-v0.177.0) 和 [rust-v0.178.0-alpha.2 等预发布](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.2)。精选提交与安装包的包含关系未逐项核验。DeepSeek 最近的 [dsh-v0.2.3-alpha.4 预发布](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.4) 在窗口前。
