# 每日 Agent 源码课 · 第 24 期｜工具授权撤回与在途调用

北京时间 2026 年 12 月 18 日

你让手机助手接入第三方停车服务，查询并预约晚上的车位。提交后迟迟没有回执。你在座舱说「断开这个停车账号」。如果浏览器里早先打开的授权页面恰好在这时回调，旧授权会不会写回来？如果停车服务已经收单，界面怎样告诉用户？

**核心结论。** 本地禁止继续发调用、清理已有连接、第三方确认旧操作结果有各自的完成条件。Codex 企业 MCP OAuth 用跨进程世代校验阻止旧授权再次生效。DeepSeek MCP Manager 先退出旧运行实例并清理在途工作，再删本地凭据。两条路径都提供了对授权竞态的证据，已经到达第三方的业务操作仍需独立核对。

默认分支 HEAD：[Codex main `c72b8f3a03377103d2143371210698e0c143f29e`](https://github.com/openai/codex/commit/c72b8f3a03377103d2143371210698e0c143f29e) · [DeepSeek Harness master `9e7a0955611d0ce6ad198b8b750cbb90ee1d120b`](https://github.com/deepseek-ai/deepseek-harness/commit/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b)。本期聚焦断开已建立的连接与授权回调竞争，接续第 6 期授权和第 16 期重连。

## Codex｜先使旧登录失效，再删凭据

`EnterpriseOAuthCredentialGuard::acquire_for_logout` 在启用相应凭据存储时按凭据名和 issuer 获取排它锁，协调范围为同一 CODEX_HOME。 `delete_tokens` 先持久化替换登录尝试的世代标记，再删除本地 grant。即使当前没有 grant 可删，旧登录尝试仍会失效。 `acquire_current_ema_credentials` 则在凭据锁内校验固定的凭据世代，失配要求重新连接。旧浏览器回调和旧凭据缓存是两个独立检查点。[登录与删除 L47–138](https://github.com/openai/codex/blob/c72b8f3a03377103d2143371210698e0c143f29e/codex-rs/rmcp-client/src/enterprise_oauth_login.rs#L47-L138) · [凭据校验 L145–174](https://github.com/openai/codex/blob/c72b8f3a03377103d2143371210698e0c143f29e/codex-rs/rmcp-client/src/oauth/ema_identity.rs#L145-L174)

跨进程测试覆盖了注销进程退出后，已暂存的旧授权仍不能提交。随后新授权可用，迟到的旧浏览器回调无法覆盖新凭据。测试也验证另一个进程删除或替换凭据后，缓存快照的下一次 lease 校验失败。这些证据适用于企业 OAuth/EMA 路径，未覆盖任意 MCP bearer token、已经发出的 HTTP 请求或服务商远端撤销。[测试 L192–272](https://github.com/openai/codex/blob/c72b8f3a03377103d2143371210698e0c143f29e/codex-rs/rmcp-client/src/enterprise_oauth_logout_tests.rs#L192-L272)

## DeepSeek Harness｜先停止接受旧配置的工作，再等待清理

`McpManager.signOut` 查找已配置 OAuth 的连接与独占凭据 key。它先标记记录退休，撤下旧状态监听、停止授权尝试和探测，再串行执行清理。 `closeRecord` 等待连接、授权和探测收尾，连接世代关闭会触发取消并等其已拥有的任务。只有清理通过并且配置仍指向同一记录时才删除本地凭据，随后重新挂载同一个服务器配置。配置在等待期间变更会拒绝删除，防止误删另一条连接现在使用的凭据。清理失败保留 grant 并发布失败状态。[signOut L315–376](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/mcp/mcp-manager/src/index.ts#L315-L376) · [清理 L501–519](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/mcp/mcp-manager/src/index.ts#L501-L519) · [连接关闭 L91–117](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/mcp/mcp-client/src/generation.ts#L91-L117)

测试让在途调用卡在 token 刷新、浏览器重授权卡在提交，然后执行 signOut。它检查调用返回错误，实例进入 waiting-authorization，存储 grant 和工具都已撤下。另有测试验证变更配置或重命名后保留凭据。账号面板将缺少 grant 显示为已断开，可再次连接。这是托管 MCP OAuth 连接的本地链路，未核实对应服务商的撤销端点。[并发测试 L278–307](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/mcp/mcp-manager/tests/oauth.spec.ts#L278-L307) · [配置测试 L193–239](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/mcp/mcp-manager/tests/oauth.spec.ts#L193-L239) · [状态映射 L176–199](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/mcp/mcp-account/src/account.ts#L176-L199)

## 架构与体验

| 在途竞态 | Codex 企业 OAuth | DeepSeek 托管 MCP OAuth |
| --- | --- | --- |
| 旧授权回调迟到 | 持久世代更换，旧提交失效 | 退休授权实例，等其收尾后删凭据 |
| 旧调用的证据 | 已缓存快照下一次凭据校验失败 | 测试覆盖在刷新中断开，调用返回错误 |
| 跨端边界 | 所查进程协调限于同一 CODEX_HOME | 所查清理限于拥有该连接的 Host |

**产品推断。** 两种机制可以组合。账号服务记录授权版本，所有设备的工具执行在出站前检查版本。连接所有者负责取消并回报清理结果。已经交给第三方的写操作保留原幂等标识，按原单号查询确认。源码及测试断言已经核对，本次未执行测试。

## PRD｜断开停车账号和核实已提交预约各有结果

1. 用户断开时，账号服务比对当前授权 ID，提交新授权版本。手机与座舱展示「正在断开」，后续使用旧版本的调用在发出前拒绝，迟到的旧浏览器回调也拒绝提交。
2. 等连接所有者报告清理完成、确认本地凭据移除，再显示「已断开」。清理超时显示「新请求已停止，正在清理连接」。若产品还能核实第三方授权撤销，另记第三方回执。
3. 若预约可能已发出，单独显示「预约结果待确认」。在连接权限允许的范围内用原操作号查询，或提供服务商订单入口。确认成功、失败或取消时分别给出对应结果。
4. 主验收固定故障顺序：服务已落单、工具回执丢失、用户断开、旧授权回调到达。断言断开后旧授权新增出站请求为零，旧回调没有写回，已落单记录仍可按原单号核对，补发下单为零。再注入清理超时和断开时切换账号，检查状态反馈与凭据归属。
5. 建议门槛：每个故障点注入 1,000 次，旧授权复活、跨账号误删、重复预约和错误取消播报均为 0 次。在线条件下从收到断开请求到网关拒绝旧授权的 P95 ≤ 1 秒，连接清理耗时单独测量。

## 最近 24 小时默认分支更新

北京时间 **2026-12-17 09:03:08 至 2026-12-18 09:03:08**。按可达提交的提交时间查询，Codex main 76 个，DeepSeek Harness master 34 个，含普通与合并提交，以下逐仓精选。

- **Codex · MCP 长调用显示实时进度**。任务轮询产生工作中或等待输入提示，按原调用更新并去重。回归覆盖匹配当前条目和中断清理。影响用户观察在途调用。 [fb14bc4](https://github.com/openai/codex/commit/fb14bc4c0c2b1efced20db43222b42a312b6ad16)
- **Codex · 云读取和首次 Attach 有限重试**。区分畸形 gRPC 状态与正常 UNKNOWN。原期限内对合格请求重试一次，连接已交付后的故障需要重连并重载历史。回归覆盖线程创建和激活不被重复。属于恢复语义。 [c72b8f3](https://github.com/openai/codex/commit/c72b8f3a03377103d2143371210698e0c143f29e)
- **DeepSeek · 支持从 Antigravity 导入 MCP 配置**。导入所选服务器和命令。测试核对导入不带原条目的请求头、登录配置或环境变量。直接关联连接配置和授权的边界。 [8cc6004](https://github.com/deepseek-ai/deepseek-harness/commit/8cc60049e7ebf869d5ff8c4ff8a825303b1ba64f)
- **DeepSeek · 工作树期间限制切换执行主机**。由工作目录服务统一记录主机切换，与目录移动排序。只在当前位于该会话工作树时拒绝，测试覆盖取消和拒绝均不写变更。属于执行环境授权范围。 [4e1705e](https://github.com/deepseek-ai/deepseek-harness/commit/4e1705ed10eeca2a6280958d514bab2017131415)

窗口内另有 Codex [v0.179.0 稳定版](https://github.com/openai/codex/releases/tag/rust-v0.179.0)和 [v0.180.0-alpha.3 预发布](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.3)，以及 DeepSeek [v0.3.0-rc.4 候选版](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4)。上表对应源码合入，功能取决于部署条件，精选提交与安装包关系未逐项核验。
