# 每日 Agent 源码课 · 第 27 期｜结构化输出何时可以交给界面

北京时间 2026 年 12 月 21 日

你在手机上说「帮我安排明早去会场，发到车机。给我出发时间、停车入口和备选路线。」助手能写出一段顺畅的文字。车机要渲染一张可交互的行程卡，还需要明确字段、数据来源以及当前结果版本。模型给出格式正确的 07:20，也可能引用了旧路况。

**核心结论。** 格式约束、结果提交和业务验收需要各自的证据。Codex 的 App Server 把当轮 JSON Schema 传到 Responses 请求。DeepSeek Harness 的本地子 Agent 把结构化交付做成终结工具，先校验参数，再根据权威工具结果提交。座舱给用户显示「行程已就绪」前，还要自行验证路线、时间和来源。

默认分支 HEAD：[Codex main `f3db17136230eb1613c06906ee78aa6c13619c9f`](https://github.com/openai/codex/commit/f3db17136230eb1613c06906ee78aa6c13619c9f) · [DeepSeek Harness master `9e7a0955611d0ce6ad198b8b750cbb90ee1d120b`](https://github.com/deepseek-ai/deepseek-harness/commit/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b)。第 17 期介绍父子结果回传，本期关注结构化结果在何处验证与提交。

## Codex｜由调用端声明 schema，模型请求接收约束

1. `turn/start` 将 `outputSchema` 传给 `TurnStartOptions.final_output_json_schema`。采样 Prompt 读取这个字段并设置 strict 策略，基础 Guardian 会话类型是源码中可见的例外。[入口 L842–860](https://github.com/openai/codex/blob/f3db17136230eb1613c06906ee78aa6c13619c9f/codex-rs/app-server/src/request_processors/turn_processor.rs#L842-L860) · [采样 L2084–2094](https://github.com/openai/codex/blob/f3db17136230eb1613c06906ee78aa6c13619c9f/codex-rs/core/src/session/turn.rs#L2084-L2094)
2. 请求构造调用 `create_text_param_for_request`，把 schema 编入 `text.format`，类型为 json_schema，名称为 codex_output_schema，含 strict 字段。集成测试检查首轮实际发出的完整字段，下一轮没有 schema 时，`/text/format` 不再出现。证据覆盖逐轮传递与出站请求，测试使用 mock，未覆盖真实服务对所有非法内容的处理，也未核实普通 App Server 在收到最终文本后有同等的本地 schema 校验门槛。[请求构造 L1498–1502](https://github.com/openai/codex/blob/f3db17136230eb1613c06906ee78aa6c13619c9f/codex-rs/core/src/client.rs#L1498-L1502) · [格式转换 L546–567](https://github.com/openai/codex/blob/f3db17136230eb1613c06906ee78aa6c13619c9f/codex-rs/codex-api/src/common.rs#L546-L567) · [逐轮测试 L139–217](https://github.com/openai/codex/blob/f3db17136230eb1613c06906ee78aa6c13619c9f/codex-rs/app-server/tests/suite/v2/output_schema.rs#L139-L217)

## DeepSeek Harness｜本地校验通过，再等权威结果提交

1. 本地子 Agent 得到 `outputSchema` 时，manager 安装 `attachStructuredRuntime`。该函数注册 `structured_output`。工具检查参数违反 schema 的情况与待处理输入，校验通过后暂存结果、标记结束当前轮。错误参数走 INVALID_ARGS，模型可在同一轮再次提交。[挂载 L1045–1065](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/subagent/subagent/src/manager.ts#L1045-L1065) · [校验 L76–109](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/subagent/subagent/src/structured.ts#L76-L109)
2. `tools/result` 到达后才提交暂存值，工具失败则舍弃。嵌套程序化调用还要等外层成功。提交后 guard 拒绝后续工具。子任务正常结束却没有捕获到结构化值时，`captureLocalResult` 把结果改为 error。测试一让模型先交错误类型、再交正确类型，得到成功。测试二只输出自然语言，得到错误且没有自动再问。证据限于传入受支持 schema 的本地子 Agent，不推及普通聊天或其他 provider。[提交 L119–153](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/subagent/subagent/src/structured.ts#L119-L153) · [结果转换 L209–223](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/subagent/subagent/src/activation.ts#L209-L223) · [异常测试 L331–362](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/subagent/subagent/tests/structured.spec.ts#L331-L362)

本次阅读源码和测试断言，未执行测试。

## 架构取舍

| 交付边界 | Codex App Server | DeepSeek 本地子 Agent |
| --- | --- | --- |
| schema 放在哪 | 当前轮 Responses 请求的 text.format | 终结工具的参数契约 |
| 何时可观察 | 出站请求已经带上结构要求 | 参数通过后暂存，成功结果后提交 |
| 失败怎么核对 | 所查测试验证请求约束，下游应检查实际响应 | 错参可轮内再交，纯文字正常结束仍会报告结构化失败 |

**推断。** 提供方原生约束适合作为第一道格式控制，本地提交门槛适合把最终结果与工具副作用关联。跨端卡片可以采用两道校验：先检查结构，再检查数据对应的任务、版本和业务时间。即使结果已提交，也要由车机按当前数据版本验收。

## PRD｜行程卡以已核验对象发布

- 触发：用户选择发到车机，服务创建行程卡任务并绑定版本。处理中允许手机显示进度，座舱只显示「正在核对行程」。
- 状态：schema 校验要求出发时间、时区、入口标识和至少一个方案，业务校验核对当前路线版本、入口来源和路况有效期。结构过关但来源缺失时，继续核对来源。
- 完成：服务提交通过两道校验的对象，返回独立卡片 ID 与版本，两端以该对象渲染。开启导航单独等导航回执。
- 主验收：第一份 JSON 类型正确但来源属于旧路线，第二份含新版本和真实停车入口。迟到的旧结果不能覆盖。另测模型只回文字及嵌套生成失败，前端都不应出现已就绪卡片。
- 指标：故障夹具中无效卡片发布率、旧版本覆盖率、无证据完成率均为 0%。正常网络下，从业务验收到手机和座舱同版本可见 P95 ≤ 2 秒。模型生成时间独立统计。

## 最近 24 小时默认分支更新

北京时间 **2026-12-20 09:52:02 至 2026-12-21 09:52:02**。按可达提交的提交时间核对，Codex main 24 个提交，DeepSeek Harness master 无新提交。以下为精选。

- **消息完成时运行渲染器**。格式化消息的开始事件清空源内容，完成时附可选渲染。测试覆盖渲染中断后仍交付源内容。直接关联生成结果交到界面的时机。 [0519eb6](https://github.com/openai/codex/commit/0519eb6b04800c9cecbb94c262f9bb3e9b0c9b51)
- **模型可配置额外上下文的立即注入项**。启用 getter 时按目录字段选择，其余合格字段按需获取。测试覆盖定时提示、插话和模型切换。影响模型能取得的输入。 [942b33d](https://github.com/openai/codex/commit/942b33d1cd45c7ebd06d529388b29282f7bab450)
- **Code Mode 工具目录去重命名空间说明**。共享说明按命名空间发送，冲突、旧 Host 和单独搜索结果保留内联。测试覆盖大目录刷新和旧 Host。属于工具接入。 [f3db171](https://github.com/openai/codex/commit/f3db17136230eb1613c06906ee78aa6c13619c9f)
- **Command Center 无搜索时也刷新取消归档的会话**。修复会话取消归档后仍隐藏，测试覆盖面板打开期间归档再恢复。属于会话导航。 [456339c](https://github.com/openai/codex/commit/456339c5d4b87e654fb85aab080a17ba35a91ee7)

以上为源码合入。窗口内 Codex 发布 [v0.180.0-alpha.13](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.13) 和 [alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.12) 预发布。DeepSeek 无窗口内发布，[v0.3.0-rc.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4) 早于窗口。精选提交与安装包包含关系未逐项核验。
