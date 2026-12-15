# 每日 Agent 源码课 · 第 21 期｜模型路由与生效边界

北京时间 2026 年 12 月 15 日

## 手机查路线，座舱接到一张停车指示牌

你在手机问「去会场怎么走？」助手已用默认模型给出路线。上车后你打开同一会话，拍了一张停车指示牌问「从哪个口进？」应用准备选可读图的模型。此时，如果上一条文本请求还在生成，界面什么时候能说切换已生效？这次选的视觉模型会影响其他会话吗？

**核心结论。** 分开记录默认模型、下一次请求的选择和实际出站模型。两端都能为当前执行解析模型及能力，源码公开了选择边界。Codex 的线程/轮次入口传入设置覆盖，core 用实际 step 的模型元数据请求。DeepSeek 把 pending 和 lastUsed 分开投影，在 step 准备时固定路由。所读路径支持明确选择和按能力构造请求；图片抵达后自动挑视觉模型是本课的 PRD 建议。

快照：[Codex main `fe8f9448813cdac15889a14285ddbdc0871bb65f`](https://github.com/openai/codex/commit/fe8f9448813cdac15889a14285ddbdc0871bb65f) · [DeepSeek Harness master `5cbf6b8d614020bb10f4c1343b0f26c61a40767f`](https://github.com/deepseek-ai/deepseek-harness/commit/5cbf6b8d614020bb10f4c1343b0f26c61a40767f)。与前几期不同，本期追的是模型身份怎样从选择传到真正的模型调用。

## Codex｜目录解析默认，轮次覆盖传到采样

1. **默认解析。** ModelsManager trait 的 `get_default_model` 基础实现保留显式 model；省略时，从可用目录取标记默认的模型，再退到首条。静态目录实现另有调用方传入的 `allow_provider_model_fallback` 分支，可在请求项无匹配时选默认。这段是解析策略，不能据此断言任一真实请求失败会自动换模型。[manager.rs L315–341](https://github.com/openai/codex/blob/fe8f9448813cdac15889a14285ddbdc0871bb65f/codex-rs/models-manager/src/manager.rs#L315-L341) · [静态路径 L1218–1252](https://github.com/openai/codex/blob/fe8f9448813cdac15889a14285ddbdc0871bb65f/codex-rs/models-manager/src/manager.rs#L1218-L1252) · [目录默认 L1283–1300](https://github.com/openai/codex/blob/fe8f9448813cdac15889a14285ddbdc0871bb65f/codex-rs/models-manager/src/manager.rs#L1283-L1300)
2. **真正发出请求。** App Server 的 `turn/start` 构造 `ThreadSettingsBuildParams`，把 `model`、`effort` 等送入线程提交。core 采样调 `open_model_response` 时使用 `step_context.settings.model_info`；准备历史输入也读取同一个模型元数据中的模态。集成测试覆盖首轮显式换模型，断言 HTTP body 的 model 就是目标 slug，同时模型切换提示使用目标模型说明。[turn_processor.rs L791–833](https://github.com/openai/codex/blob/fe8f9448813cdac15889a14285ddbdc0871bb65f/codex-rs/app-server/src/request_processors/turn_processor.rs#L791-L833) · [历史模态 L2308–2326](https://github.com/openai/codex/blob/fe8f9448813cdac15889a14285ddbdc0871bb65f/codex-rs/core/src/session/turn.rs#L2308-L2326) · [采样 L3430–3443](https://github.com/openai/codex/blob/fe8f9448813cdac15889a14285ddbdc0871bb65f/codex-rs/core/src/session/turn.rs#L3430-L3443) · [测试 L187–223](https://github.com/openai/codex/blob/fe8f9448813cdac15889a14285ddbdc0871bb65f/codex-rs/core/tests/suite/model_switching.rs#L187-L223)
3. **会话选择与默认设置。** 所读 Cloud TUI 路径验证目录内模型与推理档位后，为线程暂存选择；只有范围为 `CloudDefault` 且允许用户配置时才尝试保存默认值。产品可以将「本次会话选择」和「设为默认」作为不同用户动作。[model_defaults.rs L192–228](https://github.com/openai/codex/blob/fe8f9448813cdac15889a14285ddbdc0871bb65f/codex-rs/tui/src/app/model_defaults.rs#L192-L228)

## DeepSeek Harness｜会话把「将要用」和「已用于请求」分别保存

1. **会话默认与选定值。** `agentOptions()` 用实时 getter 接部署默认值，会话已有请求或选择后，`AgentModel.current()` 优先返回持久 pending，其次 lastUsed，最后才回落到 options。会话控制器的 `selectModel` 验证目录与调用配置后写入选择事件，同时异步尝试保存默认值。响应只确认会话选择，后台默认保存失败会单独记日志。保存依赖插件部署与配置编辑器。[agent.ts L470–478](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/api/session-controller/src/agent.ts#L470-L478) · [会话选择 L160–190](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/api/session-controller/src/commands.ts#L160-L190) · [默认保存 L64–94](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent-default-model/src/index.ts#L64-L94)
2. **在 step 开始时固定路由。** `preStep` 获取 provider/model 并用同一选择组装系统提示。随后 `agent/request` 钩子若试图改变 provider、model 或 reasoning effort，运行时拒绝，因为这个 step 的内容已经按原选择准备。准备调用之后，初始、恢复或配置变化会写 `request/header`。最后 `adapterStream` 按 provider 取适配器，使用模型元数据执行模态投影；声明不支持图片的路由将图片投影成文本形式。[step L286–311](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent-loop/src/agent.ts#L286-L311) · [固定请求 L610–672](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent-loop/src/agent.ts#L610-L672) · [适配器 L1063–1106](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/llm/llm/src/index.ts#L1063-L1106)
3. **何时算生效。** `modelSelectionProjectionDefinition` 收到 `model/selection` 先置 pending。请求头只有和该选择匹配时才清掉 pending，并更新 lastUsed。测试分别用旧 provider、旧模型和不同推理档位的请求头验证 pending 保留，再从日志恢复并用匹配头结清。请求头是运行时已为这次请求记账的证据。面向用户宣告「已经读图」还需要提供方响应与可核对的结果。[投影 L69–121](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent/src/model-selection.ts#L69-L121) · [测试 L100–125](https://github.com/deepseek-ai/deepseek-harness/blob/5cbf6b8d614020bb10f4c1343b0f26c61a40767f/packages/core/agent/tests/model-selection.spec.ts#L100-L125)

以上读的是当前默认分支源码与测试断言，未执行测试。Codex 的证据是 App Server/Core 和所列 Cloud TUI 路径；DeepSeek 的证据是会话控制器与本地 Agent/LLM 组合。不同入口、登录方式或 provider 目录会改变可用模型及默认策略。

## 架构取舍

| 问题 | Codex 已核对路径 | DeepSeek 已核对路径 |
| --- | --- | --- |
| 用户没选模型 | 通过模型目录和解析策略取默认 | 未记录选择或请求时，读取部署默认 |
| 用户切换后何时可核验 | 核对 step 的模型元数据及出站请求的 model 字段 | pending 表示下一次选择，匹配请求头更新 lastUsed |
| 会不会同时设为默认 | 所查 Cloud TUI 依显式 scope 决定 | 所查 selectModel 自动尝试后台另存默认，存在独立失败结果 |

**推断。** 产品端应让「正在生成」「下一次用什么」「未来新会话默认什么」各有来源。会话选择成功后仍可能没有出站请求；出站模型具备图片能力也不等于成功识别了标牌。

## PRD｜停车指示牌这一问临时使用可读图路由

- 触发：上传指示牌并发问时，路由层以图片能力、数据出站授权、部署可用性作为硬约束，从合格模型里选路由。旧请求已发出时让它继续按旧路由结算，界面显示「下一问将使用图片识别」。
- 状态：分别记录 `default_route`、`pending_route`、`dispatched_route` 与 `result_status`；请求携带模型选择版本和照片关联 ID。只有服务观察到匹配请求已在正确路由出站，才展示「正在识别图片」。这次临时升级不改新会话默认。
- 完成：收到有效回执且结果给出可引用的标牌文字、入口与置信情况，才向用户建议哪个口进。若候选模型不具备图片能力，明确提示「这张照片还没识别，可再拍一张或读出标牌文字」。文本投影可以继续文字辅助，不计入图片识别成功。
- 主用例：旧文本请求 A 在途，车机新增带图问题 B，再注入晚到的 A 请求记录。断言不会把 B 标为已经用新模型执行，只有匹配 B 的出站请求才确认切换；实际 B 使用已授权图片路由，其他会话默认保持原值。另测目录刷新后视觉模型不可用，提示失败并维持明确的能力边界。
- 建议指标：每种故障注入 1,000 次，错路由率、临时选择误写默认率、未读取图片却宣称识别率均为 0%；在目录就绪且有合格车型部署的条件下，路由决策与准入 P95 ≤ 200 ms，生成时延独立计量。

## 最近 24 小时默认分支更新

北京时间 **2026-12-14 09:20:02 至 2026-12-15 09:20:02**。按默认分支可达提交时间查询，含合并和普通提交，Codex 71 个，DeepSeek Harness 58 个。以下逐仓精选。

- **Codex · 环境上下文可按模型延迟注入**。启用目录字段的模型可按需查询环境细节，默认模型内联工作目录和 shell；旧功能标志已不生效。换模型再切回的回归检查上下文与工具可见性。直接影响本课的模型能力切换。 [9e17728](https://github.com/openai/codex/commit/9e1772849600ff96bd8677533f52d234f02f02e0)
- **Codex · 技能工具暴露策略可按模型配置**。延迟暴露与短说明独立。模型需要支持工具搜索或使用 Code Mode 才走延迟，否则直接暴露。测试覆盖目录布局和可调用性。影响换模型后实际可见的工具。 [e9beb27](https://github.com/openai/codex/commit/e9beb27cb011c8ec0496266b30e61a2a915317d5)
- **DeepSeek · pi-ai 适配器与 OAR 更新至 1.10.0**。依赖目录变更涉及部分模型 ID、容量和推理控制。新增测试验证 Qwen Token Plan 可禁用 thinking 或传预算。属于适配器目录更新，接入端需核对提供方可用性。 [3ccebaa](https://github.com/deepseek-ai/deepseek-harness/commit/3ccebaa518f7404fcf5c6ad80921b4445387e961)
- **DeepSeek · 添加 DeepSeek 模型时默认勾选图片**。避免新增模型因省略输入模态而默认纯文本。编辑器默认保存文本和图片，取消图片时清理关联的图片限制。测试核对默认勾选及取消后恢复。直接影响图片输入路由。 [38eaa72](https://github.com/deepseek-ai/deepseek-harness/commit/38eaa723db1ddea4515453ca83a74257a0cf121a)

以上为源码合入，开关和目录条件见各项。窗口内另有 Codex [v0.179.0-alpha.2](https://github.com/openai/codex/releases/tag/rust-v0.179.0-alpha.2) 等预发布及 DeepSeek [v0.3.0-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.2) 候选版。精选源码与安装包的包含关系未逐项核验。
