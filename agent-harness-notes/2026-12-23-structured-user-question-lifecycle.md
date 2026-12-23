# 每日 Agent 源码课 29｜提问后可以先做别的事吗？

2026-12-23（北京时间）

用户在手机上说：“明早去机场接人，查一下停车点和出发时间。”助手查到两个航站楼，问“接 T1 还是 T2？”用户上车才回答“T2”。行程依赖目的地，路况等信息却可以先查。这堂课比较运行时怎么知道 T2 是哪次提问的答案、什么时候释放原调用，以及何时可以更新任务。

**结论**：结构化问答有两个独立的时点：前台工具停止等待，与问题真正得到答案。Codex 所核对的同步工具等到答案才返回，Default 模式的非阻塞标记改变客户端呈现。DeepSeek Harness 的计时模式允许先返回待答，稍后用带原调用 ID 的用户消息收答案。

## 核对范围

- [OpenAI Codex main HEAD](https://github.com/openai/codex/commit/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d)
- [DeepSeek Harness master HEAD](https://github.com/deepseek-ai/deepseek-harness/commit/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b)
- [既有归档](https://github.com/askfanxiaojun/AI-Product-Research/tree/main/agent-harness-notes)。本期聚焦结构化问题的答复和结算，与运行中普通用户指令、权限确认、会话重连分别讨论。

## Codex｜答复作为原工具结果

1. 模型调用 `message_user.request_user_input`。`RequestUserInputHandler::handle_call` 校验根线程和协作模式、规范化问题，把 Plan 标成 `is_blocking: true`，并且对这条调用设 `auto_resolution_ms: None`。随后等待 `prompt_user`。 [handler，41–101 行](https://github.com/openai/codex/blob/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d/codex-rs/core/src/tools/handlers/request_user_input.rs#L41-L101)
2. `Session::prompt_user` 在活跃 turn 下注册等待对象，发出含 `reply_id`、`call_id`、`turn_id` 和问题的事件，再等待接收。 `answer_question` 按答复 UUID 从活跃 turn 取出对应等待项。 [会话，4198–4261 行](https://github.com/openai/codex/blob/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d/codex-rs/core/src/session/mod.rs#L4198-L4261)
3. 客户端以 App Server 的请求 ID 提交按问题 ID 索引的答案。handler 将答复序列化成原调用的成功工具结果。App Server 测试分别覆盖 Plan 阻塞呈现和开启开关的 Default 非阻塞呈现，并验证请求携带 thread、turn、item ID，`serverRequest/resolved` 先于 `turn/completed`。核心测试也断言后续模型请求含对应调用结果。 [App Server 测试，49–173 行](https://github.com/openai/codex/blob/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d/codex-rs/app-server/tests/suite/v2/request_user_input.rs#L49-L173) · [核心测试，181–239 行](https://github.com/openai/codex/blob/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d/codex-rs/core/tests/suite/request_user_input.rs#L181-L239)

Default 支持依赖 `features.default_mode_request_user_input`，在此快照为开发中且默认关闭。仓库还含独立异步 handler，其代码发出携带问题的异步助手消息并返回 `accepted: true`。本文核对的异步 handler 范围仅覆盖发出消息及工具返回，原调用早已返回后的答复投递能力不能由这段代码推出。 [模式选择](https://github.com/openai/codex/blob/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d/codex-rs/tools/src/tool_config.rs#L6-L15) · [开关](https://github.com/openai/codex/blob/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d/codex-rs/features/src/lib.rs#L2690-L2696) · [异步消息，130–150 行](https://github.com/openai/codex/blob/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d/codex-rs/core/src/tools/handlers/request_user_input_async.rs#L130-L150)

## DeepSeek Harness｜计时模式允许分两次结算

1. `tool-ask-user.apply` 选一个 schema。随附 preset 使用 legacy，`execute` 把问题交给 `UserQuestionService.ask`，等待注册的 answerer 返回，再生成 `answers[]`。显式配置 `mode: timed` 后，默认前台期限为 120 秒，可配置，也可由单次工具调用传入；`-1` 表示无限等待。 [模式与 legacy 工具](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/tool-ask-user/src/index.ts#L16-L43) · [legacy execute](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/tool-ask-user/src/index.ts#L98-L119) · [配置与 preset](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/tool-ask-user/README.zh.md#L25-L43)
2. 正数期限调用 `askTimed`，及时答复成为原工具结果。前台实际到期时返回 `{pending: true, callId}`，模型可以继续做独立工作。没有客户端承接时也会等到期限再返回 pending；普通取消、显式跳过与 pending 有各自的语义。Web 可以附着实时等待，实际期限以 Host 为准。 [timed execute](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/tool-ask-user/src/timed.ts#L194-L210) · [askTimed](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/user-questions/src/index.ts#L307-L339) · [超时与无客户端测试](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/tool-ask-user/tests/tool-ask-user.spec.ts#L482-L559)
3. 会话投影从记录的 schema 确认 timed 工具，将对应调用从 `open` 变成 `continued`。Web 订阅问题与 Inbox 投影，以 session ID 和 call ID 挂回卡片，点击提交走 `userQuestions.answer`。Host 核对活跃根、问题归属、重复排队和答复项，再 `agent.steer` 一条带 `user-question-reply` 与原 call ID 的用户消息。消息被接纳并写入会话事件后，投影才结算。入队可以先隐藏可编辑卡片，结算仍要等接纳。 [投影，236–300 行](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/user-questions/src/projection.ts#L236-L300) · [Web，336–389 行](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/client/ui-user-questions/src/client/index.ts#L336-L389) · [answer，207–251 行](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/user-questions/src/index.ts#L207-L251) · [重复排队及接纳失败测试](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/interaction/user-questions/tests/user-questions.spec.ts#L740-L853)

两边都将运行时问题与工具调用关联，也约束委派调用方。Codex 的请求和回答在等待对象内闭环，适合必须先拿到决定才能推进的一步。DeepSeek 的 timed 链跨越工具返回，需要会话投影、迟到回复路由及去重，换来并行推进独立工作和稍后答题。跨设备身份、座舱交互和行程提交仍是产品设计。上述测试为源码检查。

## PRD｜手机发起、座舱补答

- 触发：航班信息和已有行程无法唯一确定航站楼时，创建一条业务待答记录。记录含任务 ID、问题 ID、版本、允许值和有效期。手机和座舱显示同一记录。
- 前台等待 30 秒后，在未收到回答时切到“稍后可答”。路况可先查，停车点和依赖航站楼的预计时间保持待计算。上车时仅在交互条件允许且问题仍有效时提示一次。
- 服务端原子接受每个问题版本的首个有效回答，提交后先显示“已收到，正在更新”。后台以该版本续跑。只有 T2 对应停车点及出发时间成功写入行程且两端可读取，才显示“已更新”。
- 验收：手机提交 T1 与车机提交 T2 并发，只有一次写入与一次续跑，另一端显示实际已生效的选择。航班变更生成新版本时，拒绝旧卡片回包，保留当前任务数据。排队后服务重启时可查询并重试同一提交，行程成功更新前两端都显示更新中。数据查询失败显示失败并重试，延迟期间一直保留已接受答案。
- 建议目标：联网下答案接收到双端状态一致 P95 ≤ 2 秒；接收后到首个续跑动作 P95 ≤ 3 秒；并发、重试、断线重放各 1 万次，错误归属、重复行程提交、提前显示完成均为 0。

## 默认分支过去 24 小时

北京时间 2026-12-22 09:24:56 至 2026-12-23 09:24:56。按默认分支提交者时间筛查并检查精选差异和测试。

**Codex main，共 50 条，精选 4 条**

- 12-23 09:12，核心在接纳普通用户输入时分配 UUID；文字和客户端 ID 均相同的两次 steering 也可关联到各自 UI 消息及模型输入。测试覆盖同文输入、空输入和原始条目。影响普通输入追踪，结构化提问仍依答复请求标识。 [#70194](https://github.com/openai/codex/commit/eb8a1ed9c8a50a519e054ccc6f07c9e3f173be8d)
- 12-22 23:37，启用即时打断时，在工具准备之后、续步请求之前再次查输入队列，及时纳入迟到的普通 steering，减少刚发出就中断的模型请求。回归覆盖开关两态和首请求。与迟到输入时序相关，结构化问答链未改。 [#70124](https://github.com/openai/codex/commit/d66344e076a485a3e2097364a365dd93a22a14e0)
- 12-23 04:25，开启 `apps_resource_links` 时，将符合条件的 MCP 资源链接和来源调用关联，读取同 URI 时可定位原应用账户，拒绝过期或不匹配来源。测试覆盖账户碰撞与链接保留；开关开发中、默认关闭。与本课无直接关系。 [#70172](https://github.com/openai/codex/commit/06f0c6eff1c3c9974f6012df2246c8189870dd16)
- 12-23 04:44，对技能目录遍历及相关文件读取分别加 60 秒上限；卡住的根或文件给出告警，健康技能继续发现。测试覆盖遍历和读取停滞、健康技能及替代审查技能的退出配置。与本课无直接关系。 [#70175](https://github.com/openai/codex/commit/aa2d599e1ebd22ade648dd5a04847d6e965a0df0)

上述为默认分支源码合入。GitHub 在窗内发布了 [rust-v0.181.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.3) 等预发布，alpha.3 标签指向 `a1b1b55d72ee88dff76d531a357d041e04ea1162`；核对时最新稳定版为 [rust-v0.179.0](https://github.com/openai/codex/releases/tag/rust-v0.179.0)。

**DeepSeek Harness master**。窗口内无新提交。公开 Releases 列表最新为 12-17 的 [dsh-v0.3.0-rc.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4)，标签指向 `22a53e17f6b4c38096bfa655da76c46f2f9887b3`。本文按 master HEAD 核查，timed 仍由 preset 选择。
