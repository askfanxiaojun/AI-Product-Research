# 第 08 期｜按下停止后，Agent 什么时候真的停了？

2026-12-02 · 阅读约 8–10 分钟

手机助手收到「查一下明早去机场的实时路况，推荐出发时间」。它正在等路况服务，用户又排队发了「顺便查机场停车」。等了几秒，用户点「停止」。这时有四件事可能发生在不同时间：界面收到了点击、执行器收到了取消信号、当前轮次写入了终态、下游实际停工。若任由其中任一件事代表“已停止”，手机与车机就可能显示不同状态，后台也可能在用户离开后继续推进任务。

**结论**：取消是一条有作用域的请求，超时是一条有责任归属的截止规则。界面用目标轮次的终态确认停止。可写业务动作另有执行回执，已经完成的动作是否能撤回，由业务接口决定。

## 同一个问题，两条代码链

### OpenAI Codex｜按轮次 ID 中断，等待目标进入终态

1. **接收请求。** App Server v2 的 `turn_interrupt_inner()` 读取 `thread_id` 和 `turn_id`，校验目标，挂起带目标 ID 的 RPC 响应，再提交 `Op::Interrupt`。若传空轮次 ID，走启动阶段的例外分支，提交后直接应答。普通带 ID 的中断响应可能由 `TurnComplete` 或 `TurnAborted` 解挂，因此数据库或客户端只看 RPC 成功，会漏掉“执行恰好先完成”的情况。[turn_processor.rs 1590–1675](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/app-server/src/request_processors/turn_processor.rs#L1590-L1675) · [正常完成解挂](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/app-server/src/bespoke_event_handling.rs#L194-L213) · [中断解挂](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/app-server/src/bespoke_event_handling.rs#L1236-L1252)
2. **收尾并发布。** `interrupt()` 进入 `interrupt_task()`，取走活动任务并释放准入锁。`handle_task_abort()` 先发取消令牌，再等并行的中断与发布步骤就绪，然后给任务句柄 100 ms 协作退出，逾时调用 `handle.abort()` 并等待句柄。之后写出 `TurnAborted` 并尝试 flush，本地 App Server 将其映射为 `turn/completed`、`status: interrupted`。100 ms 只覆盖句柄等待，整条用户链路还包含回调、事件与传输。额外中断活跃 Code Mode 单元需要 `CodeModeInterrupt`。[提交入口](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/session/handlers.rs#L165-L167) · [取走任务](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/tasks/mod.rs#L670-L686) · [100 ms 常量](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/tasks/mod.rs#L84-L89) · [取消与收尾](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/tasks/mod.rs#L1218-L1278) · [终态与 flush](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/tasks/mod.rs#L1373-L1390) · [协议终态](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/app-server/src/bespoke_event_handling.rs#L1567-L1590)
3. **单项超时有独立分类。** 在所查的本地进程执行路径，`ExecExpiration::wait_with_outcome()` 区分 `TimedOut` 和 `Cancelled`。两支同时可就绪时，该处有偏置地先检查取消。执行器在超时时终止子进程组，并将超时归一为退出码 124 和带输出的 `SandboxErr::Timeout`。取消分支则先请求进程组退出，短暂等待后清理剩余进程。这里的进程超时、取消后的任务句柄宽限期，各自约束不同对象。[到期原因](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/exec.rs#L158-L184) · [退出码常量](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/exec.rs#L67-L75) · [执行器收尾](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/exec.rs#L986-L1043) · [超时结果](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/core/src/exec.rs#L782-L803)

**测试证据。** 运行中用错误轮次 ID 会被拒绝，正确 ID 得到 `Interrupted`，本例终态后重发会报“无活动轮次”。另一个 App Server 测试在中断之后核对两个显式排队项都保留。所查 Queue 协议有实验握手要求。[中断协议测试](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/app-server/tests/suite/v2/turn_interrupt.rs#L125-L174) · [队列保留测试](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/app-server/tests/suite/v2/thread_queue.rs#L646-L702) · [实验握手测试](https://github.com/openai/codex/blob/b1387dd6cc9480eb654c394ed66c652eb3afd64b/codex-rs/app-server/tests/suite/v2/thread_queue.rs#L67-L116)

### DeepSeek Harness｜Web 先确认收到，Agent Loop 异步收尾

1. **接收请求。** 普通 Web 会话按 `sessionId` 调用 `session.cancel`。 `SessionCommandController.cancel()` 查找已附着的普通 Agent，调用 `agent.cancel({kind: 'user'}, {keepInbox: true})`，直接返回 `{accepted: true}`。客户端对子 Agent 地址使用单独路由。这个普通端点按会话定位当前活动工作，参数里没有供调用方校验的目标轮次 ID。[客户端路由](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/api/session-controller/src/client/sessions/session.ts#L371-L388) · [Host 入口](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/api/session-controller/src/commands.ts#L545-L564)
2. **收尾并保留队列。** Agent Loop 的 `cancel()` 同步发出 AbortController 信号，默认会清 inbox，Web 显式传入的 `keepInbox: true` 保留它。轮次捕获取消原因并向会话追加 `turn/end`，原因是 `aborted/user`。已流出的可结算文本可用 `interrupted: true` 保存。退出前送达、且要求唤醒的新输入会登记唤醒，等旧驱动退出后再运行。 `whenIdle()` 会追踪活动 promise 的换代，因此等待整个 Agent 空闲可能跨到下一轮。[发送信号](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/agent.ts#L188-L198) · [唤醒与收尾](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/agent.ts#L223-L283) · [记录终态](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/agent.ts#L376-L409) · [部分输出](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/agent.ts#L471-L505)
3. **单项超时由策略插件执行。** `timeout-policy` 读工具声明的 `timeoutMs`，把上游取消与自己的计时器合成 `exec.signal`，等待工具返回。若自身计时器先触发，结果改为结构化 `TOOL_TIMEOUT`。上游先取消时保留上游取消语义。工具没有声明预算时，插件直接委托。Base CLI 的组合文档列出该插件，自定义宿主需核对是否加载。执行器若忽略信号，这层 wrapper 仍会等待，配置的毫秒数无法给 UI 提供硬性的返回承诺。[策略实现](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/guard/timeout-policy/src/index.ts#L52-L80) · [合成信号](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/util/timeout/src/index.ts#L99-L120) · [组合文档](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/apps/cli/composition.md#L165-L171)

**测试证据。** 保留队列的测试覆盖两种时序。已排的工作在停止后停放，直到下一次唤醒。新请求若在 abort 到 idle 之间到达，则随后运行，旧轮 `aborted/user`，新轮 `completed`。Web 端到端用例检查点击或键盘停止后仍有两个队列项。超时插件测试分别锁定“用户先取消”和“工具超时先触发、清理期间用户才取消”。[收尾竞态测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/tests/cancel.spec.ts#L197-L245) · [Web 测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/apps/web/tests/queue-actions.e2e.ts#L288-L306) · [两个到期顺序](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/guard/timeout-policy/tests/timeout-policy.spec.ts#L151-L212)

## 架构取舍

| 同一问题 | Codex App Server v2 | DeepSeek Harness 普通 Web |
|---|---|---|
| 停止请求指向谁 | 普通请求携带线程与轮次 ID，拒绝错轮 ID | 以会话 ID 查找已附着 Agent，取消该 Agent 的当前工作 |
| RPC 成功代表什么 | 普通请求等目标终态后应答，实际结果读终态通知 | `accepted: true` 代表已请求取消，轮次结果等会话事件 |
| 下游卡死怎么办 | 所查本地进程执行器能清理进程组，轮次句柄也有强制中止路径 | 所查工具超时插件靠工具响应信号，仍等待分发返回 |
| 停止后第二条请求怎么办 | 实验 Queue 用例验证保留显式排队项 | 普通 Web 显式保留 inbox，旧尾项与之后显式触发的新输入有不同唤醒行为 |

两种 RPC 设计分别把状态确认的成本放在请求应答和后续事件上。早应答让 UI 更容易把“已收到”及时展示出来，也要求 UI 订阅可靠的终态。等待终态能减少客户端推断，仍要处理事件丢失、控制请求绕路和正常完成抢先。这里核对的是 App Server v2、普通 Web 与列出的执行器，外部供应商是否停止计算、第三方写入是否过账，需要沿其自身链路核对。公开样例使用假想的路况服务，源码部分验证的是通用控制机制。测试结论来自阅读仓库中的断言。

## 可直接写进 PRD 的规则

**停止按钮默认只针对当前轮次，保留待办。** 手机与车机共享服务端任务状态。每次发起取消携带 `taskId`、`turnId` 与幂等请求 ID。点停止后本地立即显示“正在停止”，停止播放这轮的后续文本。服务端进入取消中后，禁止该轮发起新的业务调用。收到该 `turnId` 的取消终态后，两端显示“已停止”，排队的“查机场停车”保留并由用户手动继续。路况工具先超时且轮次仍在工作时，可以用带时间戳的路线估算继续，并明确标注“实时路况获取超时”。若结果先于取消完成，展示实际结果并说明为何仍看得到它。若等待超过 3 秒，提示“正在确认是否停止”，重连后按轮次对账。

| 验收时序 | 预期 |
|---|---|
| A 等路况时停止，在 A 收尾前发送新的明确指令 B | A 终态后才允许 B 执行。双端只更新各自匹配的轮次。延迟的 A 停止请求不得作用于 B |
| 路况工具先超时，工具在清理期间用户点停止 | 工具调用保留 `timed_out`，轮次可因用户停止成为 `cancelled`。页面解释最终轮次状态，日志可追踪两个原因 |
| 取消返回后网络断开，车机先恢复 | 车机读取 A 的权威状态。缺少终态时保持待确认，迟到结果不能覆盖已确认的终态 |
| 若扩展为“保存路线”，外部动作已过账时才收到停止 | 已保存状态由业务回执决定。保留成功记录，并提供单独的撤回入口（业务支持时） |

**上线验收建议值**：点按到本地“正在停止” P95 ≤ 200 ms。可取消的在线只读调用，服务端收到取消到终态 P95 ≤ 2 s。以双端在线样本计，权威终态到另一端正确展示 P95 ≤ 1 s。竞态回归中错停新轮次、误报已停止、重复业务写入均为 0。埋点分别记录 `stop_requested`、`cancel_accepted`、`turn_terminal` 和供应商回执时间。

## 最近 24 小时默认分支更新

北京时间 **2026-12-01 09:13:39 至 2026-12-02 09:13:39**，按默认分支可达提交的提交者时间查询。

**Codex `main`**，HEAD [`b1387dd6cc9480eb654c394ed66c652eb3afd64b`](https://github.com/openai/codex/commit/b1387dd6cc9480eb654c394ed66c652eb3afd64b)。窗口内 83 条，以下精选 4 条。

- **本地 Unix CLI 的输出堵住也能中断。** 把输出写入移至专用线程，处理 SIGTERM，并限制停止后等待写出的时间。测试覆盖 JSON stdout、人类可读 stderr 和最后消息输出的阻塞，且检查正在运行的命令及子进程退出。直接相关，终止控制不再被这条输出路径拖住。[#65099](https://github.com/openai/codex/commit/6cc6cee6c501e3d319c0014f0394f78af897353d)
- **取消后，迟到的批准不会放行旧终端输入。** 审批返回后同时检查工具令牌与轮次令牌，取消时拦截非空 `write_stdin`，空轮询仍可读缓冲。回归涵盖直接调用和 Code Mode，以及退出后仍保留的远端输出。直接相关，取消检查延伸到实际提交副作用前。[#65036](https://github.com/openai/codex/commit/3da5a55b5b0b78ce71b2e610113e7509f4105845)
- **TUI 把“正在打开”进度放到任务行。** 原先 footer 的转圈可能远离任务。现在贴着对应任务状态展示，行放不下或不可见时回退到 footer。测试覆盖内联与回退。与取消状态机无直接关系。[#65126](https://github.com/openai/codex/commit/4487f684803e4832c77cd1f5d05005530b78970c)
- **压缩时保持活跃上下文的原始顺序。** 恢复留存历史时可能把当前心跳的上下文挪到更早、已回答的用户问题前。改动按源顺序保留活跃上下文，回归覆盖轮中压缩与重复消息 ID 等场景。与取消状态机无直接关系，用户感知是长会话压缩后上下文时序更稳定。[#65128](https://github.com/openai/codex/commit/b1387dd6cc9480eb654c394ed66c652eb3afd64b)

**DeepSeek Harness `master`**，HEAD [`841f76d3c51966375ebed9b25512ebce4ac02079`](https://github.com/deepseek-ai/deepseek-harness/commit/841f76d3c51966375ebed9b25512ebce4ac02079)，北京时间 11 月 28 日 19:40:37。窗口内无新提交。HEAD 包含 `0.2.3-alpha.3` 的版本号变更。上述更新与主课均以默认分支源码为准，未核验各客户端发布或部署状态。
