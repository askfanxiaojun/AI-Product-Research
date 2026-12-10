# 每日 Agent 源码课 · 第 16 期｜MCP 适配与重连

2026 年 12 月 10 日，北京时间

## 座舱听到「正在确认」，后台已经订上了吗？

你在手机上说「帮我订今晚七点、会场旁边的停车位」。停车服务收到了请求，回执却在网络切换时丢失。几秒后车机接手，发现停车工具已经重新可用。此时如果重发预约，可能会产生两笔订单。如果服务明确拒绝了**这一次请求的旧会话**，在新会话建立后补发一次，用户有机会无感继续。

**本期结论**：连接恢复、工具恢复、订单确认是三件事。两套框架都为明确的会话拒绝实现了有条件的一次补发。DeepSeek 在连接监督器里显式区分「请求本身被拒」与「仍在等待回执的在途请求」。Codex 在 RMCP 操作层按类型识别会话失效并恢复，同时把普通暂态重试限制到工具列举。能否安全重做业务写入，最终取决于服务端是否提供幂等或按请求号查单。

| 仓库 | 默认分支 | 核对时 HEAD |
| --- | --- | --- |
| OpenAI Codex | `main` | [`8d68176ff463daa88e826ade0dce486e3e60518b`](https://github.com/openai/codex/commit/8d68176ff463daa88e826ade0dce486e3e60518b) |
| DeepSeek Harness | `master` | [`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`](https://github.com/deepseek-ai/deepseek-harness/commit/da0d9842537f4ce472691d53ad9467eaa5a0b0a8) |

## 1. 适配器处理的是会话和工具契约

MCP 适配器一端跟外部服务握手、读 `tools/list`、发 `tools/call`，另一端给 Agent 提供可见的工具名、参数结构和执行入口。重连后得到的是另一个协议会话。旧请求的结果、旧会话里的临时状态、旁路已经发生的订单写入，各自有独立生命周期。以停车为例，工具能再次列出，只说明还能发新请求。预约完成需要停车服务确认订单号和状态。

## 2. Codex｜调用遇到类型化 404，重建会话后再跑一次

1. **目录适配。** `list_tools_for_client_uncached` 分页列举工具，普通服务由 `regular_mcp_tool_info_from_listed_tool` 转成 `ToolInfo`，将服务名作为可调用命名空间，清除不可信的连接器元数据。[codex-mcp/src/rmcp_client.rs 941–1008](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/codex-mcp/src/rmcp_client.rs#L941-L1008) · [1166–1186](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/codex-mcp/src/rmcp_client.rs#L1166-L1186)
2. **识别并重建。** `call_tool_with_admission` 构造 `tools/call`，从实际使用的会话获取能力，发送前仍经过本地准入。HTTP 适配器把带 session ID 的 POST 的 404 映射成 `SessionExpired404`。操作层匹配具体的传输错误类型后走 `reinitialize_after_session_expiry_inner`，用信号量串行化重建。若另一个调用已经换好会话，复用当前会话。重建从既有初始化配置创建传输并握手，安装新会话，再执行原操作一次。[rmcp-client/src/rmcp_client.rs 1243–1328](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/rmcp-client/src/rmcp_client.rs#L1243-L1328) · [http_client_adapter.rs 516–545](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/rmcp-client/src/http_client_adapter.rs#L516-L545) · [操作分支 2099–2174](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/rmcp-client/src/rmcp_client.rs#L2099-L2174) · [分类与重建 2276–2365](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/rmcp-client/src/rmcp_client.rs#L2276-L2365)
3. **适用范围。** `is_retryable_tools_list_error` 只给 `tools/list` 打开额外暂态重试。这里读取到的重建分支也未将重新列举并验证同名工具设为补发前置条件，应用层目录另有逻辑。集成测试中，模拟服务返回一次会话 404 后调用成功，连续两次 404 时该次调用失败，普通 500 直接返回错误。另有 401 不触发这条会话恢复路径的测试。这里引用的是默认分支上的测试断言，未本地执行。[暂态重试 2189–2274](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/rmcp-client/src/rmcp_client.rs#L2189-L2274) · [集成测试 257–329](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/rmcp-client/tests/streamable_http_recovery.rs#L257-L329) · [425–478](https://github.com/openai/codex/blob/8d68176ff463daa88e826ade0dce486e3e60518b/codex-rs/rmcp-client/tests/streamable_http_recovery.rs#L425-L478)

## 3. DeepSeek Harness｜先恢复连接和工具目录，再决定补发哪次请求

1. **目录适配。** `syncTools` 从当前客户端获取工具列表，构造带服务命名空间的定义并保存按原工具名索引的发送函数。只允许当前仍有效的连接代次发布目录。新连接完成工具同步后才上报 `connected`，所以连接成功与工具可用在这条路径上有明确的先后关系。[tools.ts 193–221](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/tools.ts#L193-L221) · [256–295](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/tools.ts#L256-L295) · [connection.ts 453–471](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/connection.ts#L453-L471)
2. **区分拒绝和未知。** 已连接且有 session ID 时，`sessionRejected` 识别 SDK 的 POST 拒绝类错误，接受 404，兼容正文匹配 `session` 或 `not initialized` 的 400。事件流 GET 被拒后用 ping 探测。会话被判失效后，旧连接在退避期间仍可交付已经接受的请求的结果。只有**请求自身**也被分类为会话拒绝才会收到 `McpSessionRefused`。到连接关闭时仍未收到结果的请求报告执行结果不确定。[diagnostic.ts 155–178](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/diagnostic.ts#L155-L178) · [connection.ts 62–66](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/connection.ts#L62-L66) · [306–330](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/connection.ts#L306-L330) · [393–416](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/connection.ts#L393-L416)
3. **有上限地恢复。** `scheduleReconnect` 默认从 500 ms 起指数退避，封顶 30 s，单次故障的尝试预算为 10。连接稳定达到 30 s 才重置默认预算，耗尽时撤下工具。关闭 `reconnect.enabled` 后需人工恢复。`sendAgain` 只等待下一次连接尝试的结果，且受调用取消与等待超时约束。替代连接须列出同名工具，才按原参数发送一次。若再次拒绝，该调用结束，后台连接仍可继续恢复。这里按名称匹配，应用对写操作的业务契约版本仍需单独核验。[connection.ts 39–57](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/connection.ts#L39-L57) · [250–289](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/connection.ts#L250-L289) · [306–329](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/connection.ts#L306-L329) · [tools.ts 264–270](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/tools.ts#L264-L270) · [314–333](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/tools.ts#L314-L333)

**从测试看这笔停车订单。** DeepSeek 模拟停车工具调用仍在等待回执，同时另一个 ping 收到会话拒绝。连接确实恢复，原工具调用次数仍为 1。另两条测试验证新目录缺少该工具时不补发，以及第二次拒绝后不第三次发送。已阅读测试断言，未本地执行。[reconnect.spec.ts 476–490](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/tests/reconnect.spec.ts#L476-L490) · [547–568](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/tests/reconnect.spec.ts#L547-L568)

## 4. 架构取舍与体验

| 同一个停车请求 | Codex 已核对路径 | DeepSeek Harness 已核对路径 |
| --- | --- | --- |
| 本次 POST 被拒，旧 session 已失效 | 操作层处理类型化 404，从新会话补发一次，重新按会话能力和本地准入构造调用 | 连接层退避重连并同步目录，请求收到专门的拒绝类型，新连接有同名工具才补发一次 |
| 服务收单，客户端没有回执 | 普通调用失败未进入上述 404 补发分支。已核对传输适配、操作与测试，无法确认覆盖所有“已写入且回包丢失”形态 | 测试明确覆盖另一个 ping 触发会话恢复时的在途调用；原调用保持一次发送 |
| 新连接少了预订工具 | 已核对的重建函数没有同名目录门槛，仍有本地准入和远端校验 | 已有测试，保留该次请求未执行的拒绝语义，不补发 |

**推断。** Codex 的局部恢复能减少上层耦合。DeepSeek 的连接状态和目录发布更适合直接驱动集成状态 UI，但为一次补发等待新目录也会增加延迟。两端都依赖服务正确表达会话是否拒绝了请求。若中间代理错误映射响应，或停车服务已产生业务副作用后返回会话拒绝，仅靠该传输判断无法保证业务只执行一次。

## 5. PRD｜手机发起、座舱继续看同一笔预约

**设计决策。** 对有副作用的工具，在首次发送前建立同一个跨端操作记录，保存 `operation_id`、服务支持的幂等键、参数摘要、服务与账号标识。客户端断线或交接只恢复这个操作记录。对于会自动补发的 MCP 适配器，开启写入工具的前提是其参数包含业务服务认可的稳定幂等键，服务能按该键创建一次并查询最终状态。无法满足此前提时，不为该接入开放自动预约。

- **触发与状态。** 首次提交后显示「正在预约」。收到明确拒绝且服务和操作仍匹配，状态进入「正在恢复连接」，允许携同一幂等键补发一次。请求超时、断流或无法判断远端是否接受时进入「正在确认预约结果」，恢复后先按操作标识查单。更换账号、预约时间或停车场视为新意图，不能承接旧请求的自动补发。
- **反馈与完成。** 两端共享服务端操作状态。查到确认态和订单号才播报「已订好」。若查询预算耗尽，显示「暂未确认预约结果，稍后可查看」，保留状态供后续核对。服务明确返回未创建或终态拒绝时才能标为失败。连接恢复事件只更新工具的可用状态。
- **验收主用例。** 停车服务持久化订单后丢弃回执，随后重启 MCP 会话。用户手机切到车机。断言车机先显示待确认，整个流程最多一笔订单，通过原操作标识查到已有订单后两端展示同一订单号。
- **边界用例。** 旧会话明确拒绝且新目录保留同一工具，断言两次传输携同一幂等键，订单只有一笔。新会话缺少工具或换了登录账号，断言零次跨账号或跨工具补发。第二次拒绝时断言无第三次发送。查单服务持续超时，断言无成功播报、无新订单请求。
- **建议验收指标。** 每个故障场景注入 1,000 次，重复订单率 0%，未知状态下误报成功率 0%，模拟有可查终态的订单在网络恢复后 P95 5 秒内两端收敛；网络不可用时，将「恢复后可查」指标与最长等待体验分别计量。以上是建议门槛。

## 最近 24 小时默认分支更新

北京时间 **2026-12-09 09:34:07 至 2026-12-10 09:34:07**。用默认分支提交时间核对窗口，Codex 另用窗口前提交到 HEAD 的比较交叉核对。[Codex 提交记录](https://github.com/openai/codex/commits/main/) · [窗口比较](https://github.com/openai/codex/compare/8ea4b9cb10a2303b883f585ef4c665cb96619695...8d68176ff463daa88e826ade0dce486e3e60518b) · [DeepSeek Harness 提交记录](https://github.com/deepseek-ai/deepseek-harness/commits/master/)

| 仓库 | 窗口结果 |
| --- | --- |
| Codex `main` | 83 个提交，以下精选 4 项 |
| DeepSeek Harness `master` | 无新提交。HEAD 为北京时间 12 月 5 日 20:54:56 的 alpha.4 版本提交 |

1. **切换模型时按当前模型发现 Search MCP。** Search 的 schema 与调用设置可能因模型而异。受信任的托管 Apps 在启用 Search MCP 时按模型列举并缓存；切换发现限时 2 秒，失败时本步沿用原定义，下步可再试。回归覆盖失败回退、分页、缓存复用和切回。影响本期的工具目录适配，不改写会话拒绝补发规则。[8d68176](https://github.com/openai/codex/commit/8d68176ff463daa88e826ade0dce486e3e60518b)
2. **Apps 执行期间可以采纳目录更新。** 旧实现在调用全过程持目录读锁，外层调用等待嵌套调用时可能互相卡住。现在完成目录快照校验后释放锁，新调用可采纳最新目录，过期准备被执行前拒绝。测试覆盖嵌套调用与取消解除刷新等待。影响目录与调用的并发交接，属于 Apps 路径。[049a8e9](https://github.com/openai/codex/commit/049a8e9e37e3ccc3bb3f5f0e86a52ccb9614b00b)
3. **Search MCP 不适配时用原生搜索。** 线程启动、冷恢复、分支时按实际配置选择。在自定义提供方、需要原生位置或上下文大小等条件下改走原生搜索。测试覆盖线程配置、提供方与启动/恢复/分支。影响工具路由，独立于传输重连。[61a862e](https://github.com/openai/codex/commit/61a862e6b87b200f7719750c487f7739bcbc8768)
4. **交互启动处理配置服务器拒绝旧 OAuth 授权。** 保存过的 refresh token 被拒时可重新提示登录，新凭据先加载托管策略再替换旧授权。测试覆盖静默刷新、拒绝、暂态错误和保存失败后的恢复。这是配置服务的登录恢复，与本期 MCP session 失效属不同路径。[248cd7d](https://github.com/openai/codex/commit/248cd7de267c4e14aef184a7e08f3739d6b6b6b9)

以上四项是默认分支源码合入。Search 路径还受配置与能力条件约束。窗口内 GitHub 发布页可另核对 Codex [rust-v0.175.0](https://github.com/openai/codex/releases/tag/rust-v0.175.0) 稳定版与 [rust-v0.177.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.177.0-alpha.3) 等预发布。这些发布记录无法单独证明上述四项已进入对应安装包。DeepSeek Harness 最近的 [dsh-v0.2.3-alpha.4](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.4) 发布在窗口之前。
