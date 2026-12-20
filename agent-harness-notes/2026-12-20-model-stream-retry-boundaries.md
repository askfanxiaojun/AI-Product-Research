# 每日 Agent 源码课 · 第 26 期｜模型流中断后的重试边界

北京时间 2026 年 12 月 20 日

你上车问「去机场，最迟几点出发？」座舱刚显示「建议 7 点 20 分……」，模型连接就断了。几秒后它恢复生成。用户需要知道这段数字是否已确认，助手也需要知道下一次调用该如何处理已经出现的文字。

**核心结论。** 两个框架都可以在原轮内继续，但给下一次模型调用的历史不一定一样。Codex 的测试显示，一项已入历史的片段可随重试送回模型，原前序声明失效。DeepSeek 的标准恢复路径把失败流写成独立 attempt，再按已提交历史重跑失败 step。座舱可把可撤回的屏幕草稿与不可撤回的语音播报分别处理。

默认分支 HEAD：[Codex main `07dbaa63b2fbff7a0e8540b8ac07541613435d9f`](https://github.com/openai/codex/commit/07dbaa63b2fbff7a0e8540b8ac07541613435d9f) · [DeepSeek Harness master `9e7a0955611d0ce6ad198b8b750cbb90ee1d120b`](https://github.com/deepseek-ai/deepseek-harness/commit/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b)。此前讲过 MCP 通道重连、取消和回归夹具，本课聚焦模型流失败后的输入基线与输出归属。

## Codex｜发生过输出就重置前序声明

1. Sampling 结束后如果 `saw_output`，说明异常前可能已有输出进历史。代码把 lineage 标为未知并清空 `previous`。上下文超限和用量上限等终态直接返回；普通失败才进入重试处理。等待受用户取消和插话抢占约束。[turn.rs L2315–2356](https://github.com/openai/codex/blob/07dbaa63b2fbff7a0e8540b8ac07541613435d9f/codex-rs/core/src/session/turn.rs#L2315-L2356) · [L2390–2419](https://github.com/openai/codex/blob/07dbaa63b2fbff7a0e8540b8ac07541613435d9f/codex-rs/core/src/session/turn.rs#L2390-L2419)
2. `handle_response_stream_error` 根据错误能否提供重试延迟、provider 流预算和 Retry-After 处理；符合条件可切至 HTTPS 并重置计数，切换仍应遵守已收到的等待时间。快速重连与长等待的提示有不同规则。启用 `UnboundedConnectionRetries` 时只有特定连接故障和适用会话走单独路径。[responses_retry.rs L143–246](https://github.com/openai/codex/blob/07dbaa63b2fbff7a0e8540b8ac07541613435d9f/codex-rs/core/src/responses_retry.rs#L143-L246)
3. SSE 测试返回一条已成形的片段后断流，设置重试上限为 1。断言总请求数为 2，第二次输入含该片段，但不再声明已知前序。证据限于该 sampling 路径中已经进入历史的片段，逐字补齐与前端展示需按各自入口核查。[retry_after.rs L51–94](https://github.com/openai/codex/blob/07dbaa63b2fbff7a0e8540b8ac07541613435d9f/codex-rs/core/tests/suite/retry_after.rs#L51-L94)

## DeepSeek Harness｜保留失败尝试的诊断记录，从已提交历史重跑

1. 模型流以 error 或 aborted 的 finish 结束时，Agent Loop 先落 `assistant/attempt`，再触发 `agent/request-error`，交出 provider、failure、retryPolicy 与取消信号。只有 recovery 返回 retry 且取消未生效，才继续同一个 step。失败流记录与正常 assistant 消息在不同分支。[agent.ts L523–546](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/core/agent-loop/src/agent.ts#L523-L546)
2. 挂载 `dsh-llm-retry` 后，插件按 provider 解析的策略判断错误码、次数和等待。先写 `llm/retry`，等可取消计时，再写 `llm/retry-started`。默认 normal 有限预算；超过策略允许的 Retry-After 时交给下游处理。always 模式先问下游，另有无限重试风险。直接调用 `ctx.llm.stream()` 的消费者不经过此插件的 step 恢复。[index.ts L155–238](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/llm/llm-retry/src/index.ts#L155-L238) · [配置与路径 L28–58](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/llm/llm-retry/README.md#L28-L58)
3. 测试让两个失败请求都在 turn 1、step 1 上返回 retry，第三次成功，并断言只有一个 turn start。取消测试覆盖取消优先于恢复决定。测试用 mock，源码和断言已核对，本次未运行测试。[request-error.spec.ts L58–129](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/core/agent-loop/tests/request-error.spec.ts#L58-L129)

## 对照和取舍

| 座舱刚显示半句 | Codex 所查 sampling 路径 | DeepSeek 标准恢复路径 |
| --- | --- | --- |
| 下一请求从哪继续 | 已入历史的片段可进入新请求，前序声明变为未知 | 失败流留在 attempt 日志，重跑依据已提交历史 |
| 等待依据 | provider 流预算、错误可重试性和服务端等待 | provider 策略，由插件记录安排与开始 |
| 用户看见什么 | 快速重连可能安静，较长服务端等待可通知 | 可用重试事件给界面表示安排与启动，最终要看 turn 结果 |

**推断。** 保留片段可以帮助模型接着解释。重跑 step 便于从稳定输入重建。产品端要为临时文字、事件归属与正式结果单独建模。重试记录显示尝试状态，路线经业务工具确认后才适合播报关键数字。

## PRD｜先显示可撤回草稿，确认后播报出发时间

- 触发：流中断且可恢复后，将当前尝试标为失败，按产品交互期限进入重试。提示「连接中断，正在重新核对」；允许用户取消。
- 状态与反馈：为提问、尝试和已确认的业务结果分别编号。文本草稿允许替换。语音可播报进度，具体出发时间等关键字段等待已确认结果。只有当前活动尝试且依附有效业务证据的完成回执才能交付。
- 验收：让第一尝试流出 7:20 后断开，第二次确认 7:35，再让第一尝试迟到一个完成事件。屏幕只以 7:35 为最终状态，具体出发时间只播报一次。另测在 Retry-After 等待期间取消以及超过产品等待预算，取消后零次新尝试，超时后显示暂未核实和可重试入口。
- 建议指标：每种故障注入 1,000 次，旧尝试覆盖、错误或重复关键语音播报、取消后新尝试均为 0。故障到可见反馈 P95 ≤ 1 秒，实际服务端等待与最终完成耗时单独统计。

## 最近 24 小时默认分支更新

北京时间 **2026-12-19 09:12:42 至 2026-12-20 09:12:42**。按可达提交的提交时间核对，Codex main 有 13 个提交，以下精选 4 项。DeepSeek Harness master 无新提交。窗口与上一期重叠，已介绍的提交不再列入精选。

- **完整 MCP 状态查询复用已有连接**。匹配连接避免重复启动 stdio 进程，资源仍每次发现。测试覆盖进程启动次数、OAuth 和休眠线程。属于工具接入。 [07dbaa6](https://github.com/openai/codex/commit/07dbaa63b2fbff7a0e8540b8ac07541613435d9f)
- **TUI 流式回复期间维持工作状态行**。保持输入区稳定并提示轮仍在运行，计划流有不同显示规则。测试覆盖布局与最终回复重放。关联本课反馈边界。 [9df7cb4](https://github.com/openai/codex/commit/9df7cb4824b379204d87786667fd2273c89412aa)
- **动态工具同义更新减少历史写入**。等价更新复用已保存的排序，名称碰撞仍保留顺序语义，刷盘失败后下一次重新写。测试覆盖重复更新与冲突优先级。属于会话可靠性。 [228aae5](https://github.com/openai/codex/commit/228aae5e05dec4fc82fef2cac39c74659d197b25)
- **单模型 ETag 失配时刷新目录**。只用匹配的目录 ETag 延长整个目录缓存；单模型失配触发刷新。测试覆盖头部优先级和 WebSocket。属于模型发现。 [2a2b041](https://github.com/openai/codex/commit/2a2b04163ea87a6eb750136439166ad538b16403)

GitHub Release 列表中两仓窗口内均无新发布。最近所见 [Codex v0.180.0-alpha.8 预发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.8) 与 [DeepSeek v0.3.0-rc.4 候选版](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4) 均早于窗口。上表为源码合入，具体能力取决于对应路径和配置。
