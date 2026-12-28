# 每日 Agent 源码课 34｜任务执行中换模型，什么时候生效？

2026-12-28（北京时间）

助手已经开始规划机场接机，正在查停车和充电信息。用户说：“这次可以慢点，用更强的模型把备选路线想清楚。”已经发出的请求正在运行。什么时候能切过去？行程结束后，下一条普通请求还用新模型吗？

**结论**：两个实现都把路由固定在步骤边界。Codex 的 Python SDK 能针对指定运行轮提议更新，后续轮保留原设置。DeepSeek Harness 的会话选择写入会话记录，下一次步骤准备读取新选择，之后各轮也沿用会话选择。用户看到“已受理”时，新模型可能尚未实际处理任何请求。

[Codex main HEAD](https://github.com/openai/codex/commit/966b4b198f0ab6743ef3b98460abec5cd198d910) · [DeepSeek Harness master HEAD](https://github.com/deepseek-ai/deepseek-harness/commit/a27af8b2726eccfcbdbffc1c79b5100248bb81bc)。核对源码与测试，未执行测试。相较前期模型路由与模型列表刷新，本期只看执行中的切换边界。

## Codex｜指定运行轮，更新后续步骤

1. Python `TurnHandle.set_model` 和异步对应方法用 thread ID 与 turn ID 调用客户端，发出 `turn/settings/update`。该路径需启用实验协议和 `features.step_model_switching`。后者开发中且默认关闭。[同步入口](https://github.com/openai/codex/blob/966b4b198f0ab6743ef3b98460abec5cd198d910/sdk/python/src/openai_codex/api.py#L1226-L1232) · [RPC](https://github.com/openai/codex/blob/966b4b198f0ab6743ef3b98460abec5cd198d910/sdk/python/src/openai_codex/client.py#L1333-L1348) · [功能开关](https://github.com/openai/codex/blob/966b4b198f0ab6743ef3b98460abec5cd198d910/codex-rs/features/src/lib.rs#L3039-L3045)
2. `Session::apply_turn_settings` 先按轮 ID 找活跃目标，准备并验证设置，再在发布前核对原轮仍运行、基准设置未被并发改写。若目标已消失，返回 `TargetUnavailable`。该路径还会拒绝部分状态下的更新，例如正在进行特定 fallback 重试时。发布只改变目标轮的后续步骤设置。[目标与校验](https://github.com/openai/codex/blob/966b4b198f0ab6743ef3b98460abec5cd198d910/codex-rs/core/src/session/step_activation.rs#L267-L320) · [并发校验与发布](https://github.com/openai/codex/blob/966b4b198f0ab6743ef3b98460abec5cd198d910/codex-rs/core/src/session/step_activation.rs#L388-L466)
3. Python 集成测试在第一条模型请求在途时发切换。并行线程、已过期的轮句柄和目标线程的下一轮都保持原模型，目标轮消费工具结果的后续请求使用新模型。SDK 返回 true 仅表示接受更新，若轮先结束，可能没有后续请求实际使用。[验证实际请求模型](https://github.com/openai/codex/blob/966b4b198f0ab6743ef3b98460abec5cd198d910/sdk/python/tests/test_turn_model.py#L157-L196) · [配置与语义](https://github.com/openai/codex/blob/966b4b198f0ab6743ef3b98460abec5cd198d910/sdk/python/docs/api-reference.md#L992-L1022)

## DeepSeek Harness｜写入会话选择，在下一次步骤准备读取

1. Web Host 的 `selectModel` 按会话 ID 校验模型与路由后调用 `agent.model.select`，另在后台尝试保存默认值。后者即使失败，已经记录的当前会话选择仍可成立。`AgentModel.select` 追加 `model/selection`；投影把它保存为 pending，收到匹配的 `request/header` 时更新 lastUsed 并清除 pending。[会话选择入口](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/api/session-controller/src/commands.ts#L174-L201) · [模型投影和写入](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/core/agent/src/model-selection.ts#L73-L121)
2. `preStep` 在组装提示前调用 `model.current()`，一次捕获本步选择。执行和同一步重试用 `decision.selection`，所以变更在新的步骤捕获时进入，而已捕获的步骤继续用旧路由。此 Web 入口以 session ID 为目标，持久选择延续到后续轮。[步骤捕获](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/core/agent-loop/src/agent.ts#L291-L316) · [请求和重试](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/core/agent-loop/src/agent.ts#L430-L466)
3. 测试覆盖模型选择绑定于具体 Agent 和写入会话事件。以上证据覆盖 Web 的会话选择与循环，未在这条入口核对到等价的指定 turn、一次性覆盖。[模型投影测试](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/core/agent-loop/tests/model.spec.ts#L54-L102)

两者都让一条已发出的模型请求沿其原路由执行。Codex 的精确目标便于表达“只这次”，也要处理过期轮与并发更新。DeepSeek 的会话投影区分待用与实用，便于让后续工作延续同一个选择。还有一个时差：路由可在请求发出前就被步骤捕获，所以“等待下一步生效”比依赖用户感觉的“马上”更准确。

## PRD｜语音切档默认只作用于本轮

识别到“这次用更强模型”时，用任务 ID 和活跃 turn ID 提交本轮覆盖。后端只在该轮仍有更新资格时接受。先反馈“已受理，将从后续步骤使用深度模式”。只有模型请求记录确认目标 turn 实际采用新路由后，才显示“已使用深度模式”。若轮已结束，反馈“本次已结束，未使用深度模式”。会话设置中的持久选择用独立操作。

验收：让 A 在途并产生一个查停车工具结果，再切到 B。A 的请求保持原路由，下一次尚未捕获的步骤用 B，下一轮回到 A。迟到的旧 turn 更新不影响新轮。受理后若当前轮直接答完，不能播报已经切换。建议指标：1 万组切换、终止和迟到回放中，错轮变更、跨轮串档、未使用却宣称生效均为 0。在线 P95 接收到受理或失败反馈 ≤ 800 毫秒，以实际请求记录关联生效。

## 默认分支过去 24 小时

北京时间 2026-12-27 09:24:23 至 2026-12-28 09:24:23，按默认分支提交者时间核对。

**Codex main，92 条，精选 5 条**

- Python SDK 新增轮内换模型接口，后续步骤可用新模型，测试覆盖功能开关、过期轮和下一轮设置。直接影响本课。[#71218](https://github.com/openai/codex/commit/cc7c7bcc2f43b77de252b64e25e157ce07318474)
- Python SDK 支持在空闲线程补充上下文。文字按工具输出追加，供以后使用，当下不启动轮。测试覆盖恢复与活跃期间拒绝。与切换路由是独立路径。[#71130](https://github.com/openai/codex/commit/f4cdf3492036193a59baa0f91a5fd5903ead706b)
- Python SDK 新增隔离工具任务。临时线程需确认工具隔离、空环境和无指令文件，再发提示。测试覆盖缺确认和内置工具调用被拒，要求 CLI 至少 0.179.0。与本课无直接关系。[#71220](https://github.com/openai/codex/commit/bce74f8dcd9704c69ed2561071344195ad0f154c)
- TypeScript SDK 新增结构化结果的客户端校验与一次可选修复，保留原始文本，修复不重跑工具。测试覆盖隔离任务的本地修复。与本课无直接关系。[#71131](https://github.com/openai/codex/commit/7cff95a6cc35b42dfdb1a3a5a4b7d73ac8a6aee4)
- TypeScript SDK 修正重试后可能返回旧最终答复，测试覆盖新答复、空替换和只有进度的重试。影响最终文本选择，与模型切换独立。[#71217](https://github.com/openai/codex/commit/9e7ae8456a033f0850f6684b8007642e56185d72)

上述是源码合入。窗口内另发布 [rust-v0.181.0-alpha.32](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32) 等预发布。Python 切换仍需实验协议和开发中开关。

**DeepSeek Harness master，窗口内无新提交。** 公开 Releases 最近是北京时间 12 月 27 日 00:14:27 发布的 [dsh-v0.4.0-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-rc.1)，属于预发布，早于本窗口。
