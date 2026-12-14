# 每日 Agent 源码课 · 第 20 期｜把一次失误变成可复现的 Agent 回归

北京时间 2026 年 12 月 14 日

## 用户说「关第三排右边」，助手说对了，工具却调用错了

你对座舱说「关掉二排左侧座椅加热」，车机开始处理。工具尚未发出时，你补了一句「等一下，我说的是第三排右边」。界面最终说「已关闭第三排右侧」，线上记录却显示执行层还调用了第二排左侧。只检查最终文案，这个回归会通过。

**核心结论。** 要排查这种问题，固定模型返回的事件，再运行真实 Agent，检查用户补充何时入模、实际工具参数和设备回执。Codex 的案例在 HTTP/SSE 边界脚本化模型响应，并对下一次模型请求做断言。DeepSeek 把已录制的会话转为模型调用脚本，用真实运行时重放，比较新产出的会话日志和协议输出。回放证明的是「给定这些输入和模型事件，运行时怎样处理」，真实模型能否理解用户改口需要独立评测。

默认分支和快照：[Codex main `f97d449bb661d270561823fe276e7682b2496064`](https://github.com/openai/codex/commit/f97d449bb661d270561823fe276e7682b2496064) · [DeepSeek Harness master `bb6cdc38265d7e445b9ae6e18ff025cc918a9b87`](https://github.com/deepseek-ai/deepseek-harness/commit/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87)。本期聚焦回归夹具如何形成证据，衔接第 2 期的执行中指令和第 7 期的流与持久事件。

## Codex｜手写协议响应，检查实际请求

1. `mount_sse_sequence` 在本地 mock server 顺序返回预先构造的 Responses SSE，同一次测试限定精确调用次数。用例 `partial_answers_preserve_phase_across_sampling_continuation` 让第一次响应输出片段并设置 `end_turn=false`，后续给进度和最终回答，再模拟用户追问。[responses.rs L1700–1738](https://github.com/openai/codex/blob/f97d449bb661d270561823fe276e7682b2496064/codex-rs/core/tests/common/responses.rs#L1700-L1738) · [用例输入 L13–60](https://github.com/openai/codex/blob/f97d449bb661d270561823fe276e7682b2496064/codex-rs/core/tests/suite/scenarios_partial_answers.rs#L13-L60)
2. 真实 core 跑完后，测试同时看对外事件和实际发给模型的请求。第一条开始事件应保留 `PartialAnswer`；模型请求共 3 次；第二次输入仅含此前的 partial，第三次输入保有 partial、commentary、final。即使最终文案相同，提前结束、重复请求或丢阶段都会被发现。[用例断言 L62–108](https://github.com/openai/codex/blob/f97d449bb661d270561823fe276e7682b2496064/codex-rs/core/tests/suite/scenarios_partial_answers.rs#L62-L108)
3. `format_request_history_snapshot` 将捕获的请求组成可审阅快照。快照按输入是否延伸或设置变化分窗口，不从服务端窗口 ID 推断边界。它补足明确断言之外的请求差异。本用例依赖本地 mock 网络，`skip_if_no_network!` 是仓库测试条件；它没有调用生产模型。[context_snapshot.rs L277–305](https://github.com/openai/codex/blob/f97d449bb661d270561823fe276e7682b2496064/codex-rs/core/tests/common/context_snapshot.rs#L277-L305)

## DeepSeek Harness｜从会话日志派生模型脚本，再核对新产物

1. `deriveReplayScript` 从会话的 `assistant/message` 和 `assistant/attempt` 展开已保存的响应流，每次模型调用对应一条脚本。标记为本地模型调用的压缩摘要有专门分支。遇到缺失 finish 的非空流，不猜测错误类型，要求显式 `replay.override.json`。真实录制与无密钥回放分属不同测试模式。[llm-replay/src/index.ts L468–508](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/test-support/llm-replay/src/index.ts#L468-L508) · [夹具与模式 L71–87](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/test-support/session-snapshot/README.md#L71-L87)
2. `installLlmReplay` 根据配置使用 replay adapter 或 `llm/stream` hook。实际调用超过脚本时立即报错，`assertConsumed` 可检测未绑定会话或调用不足。两项测试分别覆盖脚本耗尽和未绑定脚本。[回放 L1045–1109](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/test-support/llm-replay/src/index.ts#L1045-L1109) · [耗尽测试 L1631–1656](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/test-support/llm-replay/tests/llm-replay.spec.ts#L1631-L1656) · [未绑定测试 L1814–1842](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/test-support/llm-replay/tests/llm-replay.spec.ts#L1814-L1842)
3. ACP 路径的 `runScenario` 驱动输入步骤，关闭子进程的 stdin 等待持久化收尾，再采集 stdout、父子会话日志和工作区快照。suite 将规范化后的 stdout 和新写出的日志逐一对比。仓库另有手写故障夹具，例如等待首个工具已经开始再取消，最后等待轮结束。[harness.ts L325–368](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/test-support/session-snapshot/src/harness.ts#L325-L368) · [suite.ts L1465–1489](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/test-support/session-snapshot/src/suite.ts#L1465-L1489) · [取消夹具 L1–12](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/snapshots/acp/cancel-tool-calls/input.json#L1-L12)

已阅读实现与测试断言，未运行仓库测试。两个引用用例都不是量产座椅测试；座椅用例是依据机制设计的产品验收。

## 取舍｜用不同证据定位同一个失误

| 问题 | Codex 所查路径 | DeepSeek 所查路径 |
| --- | --- | --- |
| 固定哪一层 | 本地 HTTP/SSE 协议响应 | 已录会话派生或显式覆盖的模型调用事件 |
| 哪些信号揭示回归 | 精确调用数、事件阶段、实际下一次模型输入 | 回放脚本消费情况、实时输出、重跑后持久会话 |
| 适合定位 | 明确知道哪条协议事件可能使流程走错 | 已经有一份可脱敏的完整问题样本 |
| 无法单独回答 | 新模型面对口语改口的正确率 | 活服务的网络节奏、真实模型的理解与决策 |

推断：手写脚本能把竞态压缩成很小的案例。录制回放能保留更丰富的会话和工具背景，但要维护录制格式、稳定化规则和脱敏策略。夹具升级应由人工审核，尤其不能用刷新快照掩盖执行参数、顺序或次数的变化。

## PRD｜座椅指令改口的可执行验收

- 触发：用户先说二排左侧，再说第三排右侧。测试在工具实际提交之前注入第二条，用可控同步点固定先后，日志记录两次输入、模型轮、工具目标和执行回执。模拟控制器，无需在实车故障注入。
- 状态与反馈：改口收到后把待执行对象更新到新座位。旧调用仍在队列时，必须失效；新调用尚未获回执时可提示「正在关闭第三排右侧」。收到针对该座位的成功回执，才播报已关闭。
- 主断言：旧座位实际写调用 0 次，新座位恰好 1 次，参数为第三排右侧；设备回执前成功播报 0 次。固定模型事件分别注入正常回执、超时与重复回执。超时时保留结果未知，不宣称关闭成功。
- 边界：如果旧座位在改口前已经执行，记录真实副作用并如实反馈。任何旧动作的补偿必须按另行定义的控制策略，不能靠刷新期望快照把已执行历史抹掉。
- 指标：每个调度点重复 1,000 次，错误座位写入、重复执行、无回执成功播报均为 0。另用真实模型跑口语改口样本，单列目标槽位准确率和误执行率。线上案例进夹具前先做授权与脱敏，保留相对事件顺序和必要实体，不保留原始可识别的出行数据。

## 最近 24 小时默认分支更新

北京时间 **2026-12-13 09:13:40 至 2026-12-14 09:13:40**。按默认分支提交时间核对，Codex `main` 21 个提交，以下精选 4 项；DeepSeek Harness `master` 无新提交。[Codex 提交记录](https://github.com/openai/codex/commits/main/) · [DeepSeek 提交记录](https://github.com/deepseek-ai/deepseek-harness/commits/master/)

- **Cloud 报告需获得当前线程的历史分享同意**。一次性授权绑定到当前线程，提交时重新校验；回执只发原线程。测试覆盖线程不匹配、无本地文件暂存、无效回执和重连失败。直接关联生产故障样本的采集边界。 [a7bb008](https://github.com/openai/codex/commit/a7bb0088b71ee078364f8c5a94bfb3596878019d)
- **Cloud 语音通话绑定原后端和账号**。切换本地与云端工作区时，语音请求仍走通话的原归属。连接等待移出 UI 循环，启动时可取消。测试覆盖跨后端路由、启动取消、挂断被拒和已排队字幕。适合纳入跨端语音回归。 [4626d1e](https://github.com/openai/codex/commit/4626d1e3a6bd2a1b303fc89665c8ba83403cfb51)
- **企业托管 Guardian 审核使用实时模型目录**。避免旧目录让模型不变却沿用过时审核元数据。保持宿主模板优先，独立验证审核模型请求头，并在请求头模型变化时更新客户端。测试覆盖元数据和策略独立变化。影响审核相关回归的前置配置。 [52c2762](https://github.com/openai/codex/commit/52c2762786b45d64fad34cde2c0611208e4af008)
- **macOS TUI 识别语音期间系统休眠**。休眠通知可能晚于断连，新增休眠观测去区分。测试覆盖重复、过期通知以及唤醒通知入队前的识别。属于语音故障恢复。 [31cc1e2](https://github.com/openai/codex/commit/31cc1e26364623a7c47959bfba8cd4a03337f9f5)

以上为源码合入，适用范围见各项。核对到的两个 GitHub Release 列表在窗口内均无新发布。Codex 最新所见 [v0.177.4 稳定版](https://github.com/openai/codex/releases/tag/rust-v0.177.4) 与 DeepSeek 最新所见 [v0.3.0-rc.1 候选版](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1) 均早于窗口。
