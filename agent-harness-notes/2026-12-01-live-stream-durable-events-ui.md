# 第 07 期｜一段回答已经显示，为什么刷新后会变？

2026-12-01 · 阅读约 8 分钟

手机助手正在生成明早的出行建议。用户看到「建议 7:20 出发」，网络随即断开。换到另一台设备后，系统可能拿到完整建议，也可能只知道这次生成被打断。**实时流回答“现在生成到哪”，会话记录回答“恢复时能信什么”。** 对长任务还要再问一句：出行建议已经生成，路线有没有真的保存？业务完成需要自己的回执。

## Codex：实时文本通知更新展示，完成项进入会话

模型输出 `ResponseEvent::OutputTextDelta` 时，采样循环按当前活动项处理文本，普通 Agent 消息走文本解析与发送逻辑。协议转换从 `AgentMessageContentDelta` 生成 `AgentMessageDelta` 通知，附带线程、轮次、条目 ID 和文本增量。TUI 可以合并连续且属于同一条目的增量。测试也验证了即使文本连续到达，不同线程或条目的内容仍各自保留。[采样处理](https://github.com/openai/codex/blob/8c04e2529c7793ab55d4d29457f2aef3fbdb4125/codex-rs/core/src/session/turn.rs#L3867-L3894) · [协议映射](https://github.com/openai/codex/blob/8c04e2529c7793ab55d4d29457f2aef3fbdb4125/codex-rs/app-server-protocol/src/protocol/event_mapping.rs#L371-L379) · [终端缓冲测试](https://github.com/openai/codex/blob/8c04e2529c7793ab55d4d29457f2aef3fbdb4125/codex-rs/tui/src/app/thread_event_buffer_tests.rs#L63-L119)

完成响应项则走另一条路径。`record_completed_response_item_with_finalized_facts()` 把完整响应项交给 `record_annotated_conversation_items()`，再准备并记录为会话历史。TUI 所查的重连路径会调用 `resume_thread()`，用恢复所得的轮次重新构建活动视图。对集成方来说，流式通知适合减少首字等待，恢复时可以重新以服务端会话为基础渲染。本文核对的是常规响应与这条 TUI 重连路径，当前证据未验证所有宿主都能恢复尚未结算的逐字增量。[完成项入口](https://github.com/openai/codex/blob/8c04e2529c7793ab55d4d29457f2aef3fbdb4125/codex-rs/core/src/stream_events_utils.rs#L93-L113) · [保存路径](https://github.com/openai/codex/blob/8c04e2529c7793ab55d4d29457f2aef3fbdb4125/codex-rs/core/src/session/inject.rs#L270-L286) · [重连入口](https://github.com/openai/codex/blob/8c04e2529c7793ab55d4d29457f2aef3fbdb4125/codex-rs/tui/src/app/reconnect.rs#L78-L95) · [视图重放](https://github.com/openai/codex/blob/8c04e2529c7793ab55d4d29457f2aef3fbdb4125/codex-rs/tui/src/app/reconnect.rs#L633-L651)

## DeepSeek Harness：每次生成都有身份，流结束对齐会话事件

`AssistantStreamAttempt.start()` 发出开始帧，`push()` 先把片段交给累积器与内容装配器，再发布带 `attemptId`、revision、片段索引的实时帧。正常完成时，`settle()` 先追加会话里的 `assistant/message`，再发出带事件类型与序号的 `end`。若会话追加失败，代码发送 `abandoned`。这里的提交顺序描述 Session 事件，底层存储的刷盘保证还取决于持久化配置。[实时帧及结算](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/assistant-stream.ts#L49-L110)

异常也有明确含义。取消时，若代码能组成已输出的部分内容，就会把它记为 `interrupted: true` 的助手消息。无可保留内容或部分失败路径会写 `assistant/attempt`，保存紧凑的流记录供检查，但这类尝试记录不会进入模型历史。如果进程在结算前直接丢失，也可能没有这次尝试的持久流可恢复。区分用户看到过的文字、用来诊断的记录和下一次模型的上下文，能避免模型把失败尝试当成已经给出的完整答复。[取消与失败分支](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/agent.ts#L476-L564) · [会话日志说明](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/docs/architecture.md#L130-L138)

重连还有一层。`SessionAssistantStreamAccumulator` 在宿主进程仍持有活跃尝试时，能提供一份基线，带尝试身份、已看到的 durable 序号、片段内容与下一索引。Web 客户端收到基线时重建前缀，后续增量按索引接续。遇到已知尝试的索引缺口或结算对不上时，返回 `rebaseline` 重新对齐。收到未知尝试的增量时，客户端可以忽略这一后缀，等待持久结果。测试覆盖了基线重建、索引不匹配和完成事件未能精确配对。这是所查 Web Session-follow 链路，宿主组件重启和传输断开具有不同的恢复条件。[宿主基线](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/api/session-controller/src/assistant-stream.ts#L27-L100) · [客户端对齐](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/api/session-controller/src/client/sessions/assistant-stream.ts#L129-L195) · [缺口与结算测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/api/session-controller/tests/assistant-stream.client.spec.ts#L195-L244)

| 产品问题 | Codex 所查路径 | DeepSeek Harness 所查路径 |
|---|---|---|
| 界面用什么显示正在生成的内容？ | 以线程、轮次、条目身份消费文本增量。 | 以尝试身份、revision 和片段索引消费实时流。 |
| 刷新或断线以后以什么为准？ | TUI 重连通过恢复轮次重放视图。 | Web 可把持久窗口和仍在宿主进程里的活跃流基线对齐。 |
| 何时可以把临时展示转为最终消息？ | 完成响应项进入会话记录。 | 匹配的会话结算事件先追加，实时结束帧随后携带类型和序号。 |

取舍是，**只重建会话历史实现较简单，恢复时可能丢失尚未提交的前缀。增加活跃流基线能让换端更连贯，但要处理重复、缺口、旧流以及结算竞争。** 是否值得做，取决于用户换端的频率、生成时长和可见内容丢失的代价。

## 写进 PRD：出行建议在换端后怎么继续

任务触发后，客户端以消息或尝试 ID 展示临时文本，标签为「正在生成」。如果产品支持跨端接续，服务端给新设备返回已提交会话和仍有效的活跃尝试基线。重复片段按尝试 ID 和序号去重，遇到缺口则重新读取。最终建议一旦确认提交，用它替换临时展示。若两端都查不到结算、宿主也没有活跃流，显示「上次生成中断」并保留已经确认的历史。保存路线应另以业务回执标记完成。

| 验收用例 | 预期 |
|---|---|
| 内容生成过半时切换设备，宿主仍在执行 | 新端恢复正确前缀并继续增长，不重复显示。 |
| 丢了第 4 个片段，第 5 个先到 | 重新拉取基线或等待最终结算，不能拼出缺字的最终建议。 |
| 最终消息先到，旧片段随后重发 | 最终消息只显示一次，旧片段不能覆盖。 |
| 宿主在结算前退出 | 如实显示中断，不把临时内容当成完整建议。 |
| 建议已生成，保存路线请求仍等回执 | 「建议已生成」和「路线已保存」分别更新。 |

指标按用户事件定义：**首个可见文本 P95、重连到正确视图 P95、重复展示率、首次显示完整内容后仍发生替换的比例**。恢复测试同时记录是否仍有活跃宿主，以免把传输掉线与进程退出混成一个成功率。

## 近 24 小时默认分支更新

北京时间 11 月 30 日 09:43 至 12 月 1 日 09:43。以下为默认分支提交精选，实际安装版本需另行核对。

- **Codex #64822｜导出对话遇到同名文件时可以选择。** 可以换名、替换或取消，换名预填带编号的文件名。回归覆盖需要明确替换以及目标变化后的拒绝。变更属于对话导出体验，实时流语义未因这项提交改变。[提交与测试](https://github.com/openai/codex/commit/3496c2f99ca91eb90c8d83cb79bbfa824253d6c9)
- **Codex #64804｜持久 token 用量记录标注模型。** 同轮切模型后，已完成和未完成响应都能按该采样步骤所用模型归因，压缩仍按轮开始时的模型归因。测试覆盖切换、输出限额与累计用量。与本期相关的是记录的可解释性，不改文字增量协议。[提交与测试](https://github.com/openai/codex/commit/b26c32c84315c0a103ca619843d90fc015987458)
- **Codex #64839｜持久线程创建可接收单次预准备对象。** 存储层可把启动前获得的准备状态交给正式创建，包括持久分支。临时线程与恢复线程会拒绝这种参数，未实现接口的存储返回不支持。分支回归验证了请求抵达新接口。这项改动主要面向存储集成。[提交与测试](https://github.com/openai/codex/commit/8c04e2529c7793ab55d4d29457f2aef3fbdb4125)
- **DeepSeek Harness｜窗口内默认分支无新提交。** `master` 仍指向 11 月 28 日 19:40 合入的 `0.2.3-alpha.3` 版本变更。[当前提交](https://github.com/deepseek-ai/deepseek-harness/commit/841f76d3c51966375ebed9b25512ebce4ac02079)
