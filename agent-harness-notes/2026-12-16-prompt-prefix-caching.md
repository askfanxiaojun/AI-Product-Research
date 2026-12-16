# 每日 Agent 源码课 · 第 22 期｜提示前缀缓存

北京时间 2026 年 12 月 16 日

你在手机上问「明早去机场怎么走？」上车后继续问「刚才那条路线，避开收费路段还来得及吗？」会话已经有偏好、约束和一批工具定义。新的路况和收费信息需要重新查询。模型收到的许多前置内容仍可与上一请求共享。

**核心结论。** 缓存复用的是模型输入的稳定前缀。能否复用要看实际发出的请求，也要由提供方报告命中。Codex 在请求层设置缓存路由提示，并在特定 Code Mode 路径稳定工具前缀。DeepSeek Harness 从已录入会话的内容构造请求，用跨步和跨轮测试校验只追加的路径，还提供由真实 API 返回缓存 token 的验证。两套机制都适合把动态路况留在请求尾部，按有效期重新查。

默认分支 HEAD：[Codex main `3450932d3b438ef23ca8e499598d288d3035da21`](https://github.com/openai/codex/commit/3450932d3b438ef23ca8e499598d288d3035da21) · [DeepSeek Harness master `5cbf6b8d614020bb10f4c1343b0f26c61a40767f`](https://github.com/deepseek-ai/deepseek-harness/commit/5cbf6b8d614020bb10f4c1343b0f26c61a40767f)。本课沿着第 21 期的模型路由继续，聚焦同一路由内怎样维持与验证可复用的输入。

## Codex｜请求有缓存路由提示，工具目录更新也可以维持固定前缀

1. `prompt_cache_key` 接受 SessionDerived、Custom 和 Omit 三种策略。`build_responses_request_base` 把 key 送进请求，还支持可选的 `prompt_cache_options.ttl`。测试在多个轮次检查这些 key 策略。请求带 key 只能证明客户端把提示交给提供方。[client.rs L839–857](https://github.com/openai/codex/blob/3450932d3b438ef23ca8e499598d288d3035da21/codex-rs/core/src/client.rs#L839-L857) · [请求字段 L1501–1522](https://github.com/openai/codex/blob/3450932d3b438ef23ca8e499598d288d3035da21/codex-rs/core/src/client.rs#L1501-L1522) · [策略测试 L41–79](https://github.com/openai/codex/blob/3450932d3b438ef23ca8e499598d288d3035da21/codex-rs/core/tests/suite/prompt_cache_key.rs#L41-L79)
2. 对 Responses Lite，构造器把急切暴露的工具打包为 `AdditionalTools`，并按序列化后的工具内容生成 ID。基础指令也加到历史前。工具列表、排列和基础指令是可核对的前缀组成。使用其他 Responses 路径时，工具走不同的请求表示。[前缀构造 L1385–1425](https://github.com/openai/codex/blob/3450932d3b438ef23ca8e499598d288d3035da21/codex-rs/core/src/client.rs#L1385-L1425)
3. 一个回归让 MCP 目录从未就绪变为可用、换工具，再移除。它断言四轮八次请求的 `AdditionalTools` 相等，同时 Code Mode 执行仍看到实时工具集合。证据限于测试的 Strict Code Mode Only、Responses Lite 和 mock 路径，表明前缀保持稳定。真实提供方命中需另测。[前缀与实时工具断言 L129–166](https://github.com/openai/codex/blob/3450932d3b438ef23ca8e499598d288d3035da21/codex-rs/core/tests/suite/scenarios_strict_3p_cache.rs#L129-L166)

## DeepSeek Harness｜会话表面驱动请求，用实际用量验收命中

1. `buildRequest` 保留规范化的请求头。首次请求、恢复、头部配置变化或新请求序列会写日志。它从会话表面推导消息，冻结消息和数组，再把配置、消息和工具发给后续运行时。表面内容代次发生变化时可开始新序列。[agent.ts L646–721](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent-loop/src/agent.ts#L646-L721)
2. `expectPrefixExtension` 检查后一请求的起始消息和前一请求逐值相等，且工具列表相等。测试分别覆盖同一轮多次工具调用和下一轮追问。对于声明 `systemPromptUpdate='in-history'` 的路径，晚到的系统指导追加在旧历史后，测试确认旧的前缀仍保留。结论以该 adapter 能力为边界。[轮内与跨轮测试 L73–133](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent-loop/tests/request-reconstruction.spec.ts#L73-L133) · [系统提示追加 L605–638](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent-loop/tests/request-reconstruction.spec.ts#L605-L638)
3. 另有需要 `DEEPSEEK_API_KEY` 的真实 API 测试，指定 `deepseek-official/deepseek-v4-flash`。它先调用工具再追问，检查后续每个 `assistant/message` 的 `usage.cacheReadTokens` 大于零，也核对最终文字确实包含工具值。这里引用的是测试设计和断言，本次未本地运行测试。[真实 API 测试 L82–113](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent-loop/tests/request-cache.e2e.ts#L82-L113)

## 架构取舍

| 同一路线的新一问 | Codex 所查路径 | DeepSeek 所查路径 |
| --- | --- | --- |
| 怎样维持可复用输入 | 请求 key 可独立配置，特定模式固定急切工具前缀 | 从会话表面重构冻结请求，普通续问只追加 |
| 动态工具发生变化 | Code Mode 执行时读当前工具，回归检查前缀相等 | 请求头记录工具配置变化，部分更新可用历史增量表达 |
| 怎样确认真实命中 | 请求字段和前缀回归提供结构证据 | 指定模型的真实 API 用例额外要求缓存读取 token |

**产品推断。** 同一个会话 ID 不足以证明两条请求共享前缀。手动重排提示、替换历史、切换模型或工具定义变化都有可能缩短可复用区间。命中情况与业务数据的新鲜度独立计量。如果收费信息缓存到期，仍要重新查询。

## PRD｜复用输入前缀，路况按有效期重新查询

- 触发：手机发起路线问答，座舱用同一授权作用域、同一模型路由接续时，保持稳定的规则、工具定义与已有消息顺序。新问题、新增偏好和工具结果进入尾部。
- 状态和反馈：收到「避开收费路段」后显示「正在重新核对路线」。路况或收费结果超出产品设定的有效期立即查询。只有收到当前查询的路线、收费状态和预计到达时间，才播报结论。
- 失效边界：模型、授权或前缀版本变化时记录原因，开始新的可比请求序列。撤回授权后必须移除已失去读取权限的上下文并重新组装请求。
- 主验收：模拟两端接续，在同一模型顺序发送基线和追加请求。夹具断言稳定前缀保持不变。再让旧路况过期，即使提供方返回缓存命中，也必须观察到一次新查询，最终播报引用新结果。另测撤回偏好权限后新请求里不出现旧私有片段。
- 指标：结构回归要求稳定夹具前缀一致率 100%；选同模型同账号的可比线上追问，统计缓存读 token / 输入 token、TTFT P95、每次输入成本；建议先用未优化组对照，验收暖请求的前两个成本和时延指标改善，同时过期路况误报和越权片段复用均为 0。

## 最近 24 小时默认分支更新

北京时间 **2026-12-15 09:43:24 至 2026-12-16 09:43:24**。按默认分支可达提交时间核对，Codex `main` 70 个提交，以下精选 4 项。DeepSeek Harness `master` 无新提交。

- **支持返回任务 ID 的 MCP 调用**。协商支持后，已受理的调用释放并发槽，后续轮询、按需补输入、在调用期限内重试短暂轮询错误。测试覆盖并发、取消和请求输入。影响长工具调用体验，独立于提示缓存。 [b2dc201](https://github.com/openai/codex/commit/b2dc2010bb93944f34e71fba130861423eb08ebd)
- **隔离超大或格式错误的 MCP 响应**。升级 rmcp 到 3.14.0，解码错误避免在错误链带出服务端值，超大响应独立报告。回归覆盖畸形资源列表、旧 stdio 限制和后续请求可用性。影响工具接入可靠性。 [2c983c8](https://github.com/openai/codex/commit/2c983c83b041cd96db62764512ff8c7609c6685d)
- **codex update 可同步更新托管后台服务**。在 CLI 更新后尝试更新符合条件且开启自动更新的稳定版服务，尊重版本固定和托管策略。服务更新失败有独立提示。属于部署更新，独立于模型缓存。 [d6c8ee3](https://github.com/openai/codex/commit/d6c8ee3f938340be14f55e7025cee82903cdce74)
- **本地 exec 和 review 新增 verbosity 参数**。支持的模型可由本地运行指定 low、medium、high。云端和远程拒绝该参数，无提示的 fork 也拒绝。测试覆盖 resume 的出站字段和 fork 的报错。改变请求设置，所查差异未验证提示缓存命中。 [3450932](https://github.com/openai/codex/commit/3450932d3b438ef23ca8e499598d288d3035da21)

以上为源码合入。窗口内另有 Codex [v0.178.0 稳定版](https://github.com/openai/codex/releases/tag/rust-v0.178.0)与 [v0.179.0-alpha.4 预发布](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.4)。DeepSeek 最近的 [v0.3.0-rc.2 候选版](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.2)早于窗口。精选提交与安装包的包含关系未逐项核验。
