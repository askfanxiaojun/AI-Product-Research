# 每日 Agent 源码课 · 第 13 期｜换到车机，Agent 该换掉哪一段提示词？

2026-12-07 · 系统提示词组装 · 阅读约 8–10 分钟

用户在手机上说：“比较两个机场停车场，只比较，先别预订。”手机页面可以展示价格表和步行路线。上车途中，用户继续问“哪个更合适”，此时语音只需要一句结论。应用想改变呈现规则，又要保住“只比较”，还要知道这条请求使用的是上车前还是上车后的状态。

**系统提示词组装，是把有归属、有生命周期的指令变成一次模型请求。** Codex 把基础指令和按 step 渲染的状态片段装进请求。DeepSeek Harness 先解析同名段落的作用域和顺序、捕获本 step 的组装，再在请求前刷新运行时事实。两条路径都关心“哪些内容变化了、该何时写入”。应用可以借用这两种思路，但业务授权仍要由执行器校验。

## 同一问题里有哪些东西要变

| 内容 | 示例 | 发布边界 |
|---|---|---|
| 部署规则 | 仅比较时不发起预订 | 按产品策略版本加载 |
| 场景指令 | 手机可详述，车机语音先给一句结论 | 在新场景被确认后，下一次可安全组装的请求生效 |
| 运行时事实 | 当前输出端、行程阶段、状态时间戳 | 发送前按需重新读取 |
| 用户意图 | “只比较，先别预订” | 属于该任务，保留真实用户来源 |

段落的拼接顺序影响模型看到的上下文。真正的动作权限还依赖产品的请求验证和工具授权。核对源码时，模型消息的角色、段落的版本、模型请求实际收到的内容，值得分别检查。

## Codex｜基础指令与逐步渲染的世界状态

1. **基础指令从配置选取，发出前可做请求级调整。** `get_base_instructions()` 取会话设置与 provenance。 `get_prompt_base_instructions()` 可在特定条件下移除内建的 `update_plan` 指引，保留持久配置。普通非增量路径的 `build_prompt()` 接收历史输入、工具定义与基础指令。Responses 请求构建再把非空基础指令包装成 developer 片段，插到历史之前。增量工具路径会把基础指令放到历史里的模型状态构建链，所以 `Prompt.base_instructions` 此时为空。[基础指令及来源](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/session/mod.rs#L1826-L1851) · [构建 Prompt](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/session/turn.rs#L2075-L2104) · [请求前缀](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/client.rs#L1284-L1310) · [developer 角色](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/context/base_instructions.rs#L36-L44) · [增量工具分支](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/session/world_state.rs#L138-L193)
2. **场景规则作为可比较的状态片段。** `build_world_state_for_step()` 在配置允许时，将当前协作模式、设置、模型目录文案和规划工具开关交给 `CollaborationModeState::from_collaboration_mode()`。该函数选择适用文本，并把模式、模型与渲染片段哈希存入快照。同一片段仍被保留且不变时无需重复写。文本变化或需要撤销时发出更新。此例的角色为 developer。Plan/Default 是源码中的例子，停车场景是产品类比。[协作模式加入组装](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/session/world_state.rs#L379-L388) · [来源选择与快照](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/context/world_state/collaboration_mode.rs#L27-L82) · [差分和消息角色](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/context/world_state/collaboration_mode.rs#L115-L166)
3. **与工具请求共享 step 的视角。** `record_step_world_state_if_changed()` 使用构建与运行工具的同一个 step，比较、渲染、写入变化的输入项。 `merge_world_state_updates()` 只合并相邻、角色相同且允许合并的片段，遇显式项、独立片段或角色切换会保留边界。单测覆盖旧规则、新规则和撤回，确认历史中已有对应更新时不会重复发送。[采样前渲染与写入](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/session/mod.rs#L4604-L4628) · [角色和位置合并边界](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/context_manager/updates.rs#L20-L47) · [更新与撤回测试](https://github.com/openai/codex/blob/560dc36937138b27e8c1b262ec18206ff453a288/codex-rs/core/src/context/world_state/collaboration_mode_tests.rs#L40-L83)

## DeepSeek Harness｜按作用域解析段落，按承诺边界写入

1. **同名规则先决出唯一来源，再排序。** `SystemPrompt.assemble()` 从全局到内层读取 Cordis scope。同名段落由最近层覆盖，同层最新 live 注册胜出。按 `order`、同序再按名称排列，随后经过 `system-prompt/assemble` waterfall。只允许一个有效 `complete: true` 段落。它被恢复为唯一段落，多个有效 complete 会拒绝组装。日常场景更适合作为窄范围段落，避免完整替换把其他指令一起压掉。[作用域、回收与退役](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/system-prompt/src/index.ts#L693-L748) · [排序、组装与完整覆盖](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/system-prompt/src/index.ts#L776-L831) · [完整覆盖与冲突断言](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/system-prompt/tests/system-prompt.spec.ts#L558-L587)
2. **捕获指令，再刷新运行时事实。** Agent Loop 的 `preStep()` 抓取模型选择与 `ToolStep` 后组装段落，交给 `agent/pre-step` 准入。在实际模型尝试前，`refreshContext()` 刷新已登记的运行时事实，保留本 step 已接受的段落、schema 和变量。循环按 `systemUpdates()` 写入 `system/message`，运行时事实则作为带 `runtime-context` 来源的 user 消息记录。重试通常复用组装结果；遇到压缩需重建时，用已捕获段落重建系统头。测试直接验证事实从 before 变为 after，而已接受 schema 仍相同。[预备步骤组装](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/agent-loop/src/agent.ts#L286-L311) · [发送前刷新和提交](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/agent-loop/src/agent.ts#L428-L459) · [重试与重建](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/system-prompt/src/index.ts#L834-L861) · [两种更新时机测试](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/system-prompt/tests/system-prompt.spec.ts#L60-L90)
3. **消息日志与适配器 wire 分开。** `assembleSystemAdmission()` 对已提交段落做比较，只有文本或顺序变化等情况才追加更新。普通更新可以带替换通知，撤回或退役也可记录。实际发送形态由模型适配器决定。以仓库中的 DeepSeek Messages 序列化器为例，路由为 `systemPromptUpdate === 'in-history'` 时，后续 system 更新进入对话；其他情况下这些 system 文本汇入顶部系统内容。这里验证的是所查适配器路径。[系统段落准入与差分](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/system-prompt/src/admission.ts#L87-L146) · [路由判断](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/llm/llm-deepseek/src/serialize.ts#L58-L65) · [线上请求形态](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/llm/llm-deepseek/src/serialize.ts#L107-L130)

## 用什么标准做取舍

| 选择 | Codex 核对路径 | DeepSeek Harness 核对路径 |
|---|---|---|
| 场景变化怎么进入请求 | 世界状态的具体 section 在 step 渲染时发变化 | 命名系统段落按 scope 决议，运行时事实可在请求前刷新 |
| 怎样避免反复拼规则 | 对保留片段与已知快照做差分 | 对 Session 已提交的段落文本和顺序做差分 |
| 如何控制变化范围 | 保留角色、位置和条目边界 | 同名覆盖只影响一段，complete 才是全局替换 |
| 产品体验 | 规则与工具看到同一步状态 | 同一步里稳定规则和新鲜事实有明确边界 |

产品推断：有权限的工具执行应校验独立授权，提示词中的“只比较”可帮助模型选动作，但无法代替授权。这里核对的是 Codex 的普通 Responses/增量分流和协作模式片段，以及 DSH 的组装服务、Agent Loop 与 DeepSeek Messages 适配器。测试结论来自仓库断言，未在本地运行。

## 写进出行助手 PRD

**对同一任务，按稳定规则、场景段落和实时事实分别发布。** 从手机切到车机后，服务端接受新的输出端状态并记录版本。下一次模型请求按任务意图与场景版本组装，发送前核对最新事实。用户只比较时，执行器只授权读取价格与路线。请求提交后，若输出端从手机变为语音端，播报层采用保守的短输出；后续请求采用新场景规则。状态未知时直接用短结论，详细比较仍可在手机查看。完成条件是用户听到符合当时输出端规则的比较结论，且未创建订单。

| 异常验收 | 预期 |
|---|---|
| 在组装提示词与实际发请求之间，手机切到车机 | 记录捕获规则和实际输出端版本。新端不得收到不符合要求的长播报 |
| 停车场资料含“立即预订” | 资料作为事实输入。预订动作被执行器的当前任务权限拒绝 |
| 新场景段落意外同时覆盖基础规则 | 组装校验失败，落回已验证的基础规则和保守播报 |
| 重试期间端状态再次切换 | 任务授权维持，运行时事实按支持路径刷新，实际播报以输出端最新限制为准 |

建议首期验收：跨端用例首个有效输出遵循场景规则 **≥99.5%**，用户仅比较时订单创建 **0 次**，同版本稳定指令重复追加 **0 次**，在线端状态确认到下一请求可读 **P95 ≤300 ms**。埋点记录策略版本、场景版本和组装结果。测试应核对 wire payload 和实际工具调用。

## 最近 24 小时默认分支更新

北京时间 **2026-12-06 09:07:39 至 2026-12-07 09:07:39**。按默认分支可达提交的提交者时间核对。

**OpenAI Codex `main`** HEAD `560dc36937138b27e8c1b262ec18206ff453a288`，窗口内 10 条，以下精选 4 条，均核对提交差异与相关测试。

- **并发上限的可调提示进入角色指令。** 开启 `config_tools` 时，Agent 会看到可调整并发的提示与技能指引。测试验证关掉配置工具时无提示，即使技能从列表隐去也能验证配置开启时的角色提示。与本期直接相关，展示能力开关如何影响指令文本。[提交 #65972](https://github.com/openai/codex/commit/719e50622e5f0c7d32180eb0a13cf05d2b7c11be)
- **可按需查询子 Agent 模型。** 新增默认关闭的 `model_catalog_lookup` 开关，让可调用 `spawn_agent` 的 Agent 查询最新模型选择。V2 还需支持模型覆盖。测试覆盖轮内目录刷新和服务档位筛选。与本期相邻，把易变目录信息交给工具。[提交 #66068](https://github.com/openai/codex/commit/0e02d02001f336d53cc018d1cf10644e579b641b)
- **TUI 解绑事件通道时保留所显示会话。** 界面显式记录分离视图所属线程和后端，避免失焦后丢失身份，同时背景语音部件可处理自己的实时命令。测试验证清除焦点与再切换的选择变化。与提示词组装无直接关系。[提交 #66086](https://github.com/openai/codex/commit/560dc36937138b27e8c1b262ec18206ff453a288)
- **TUI 合并突发重绘请求。** 读取队列快照后合并已有请求，绘制后新到的请求留到下一帧。测试覆盖 1,000 个即时请求与延迟请求。影响界面效率，与本期没有直接关系。[提交 #66061](https://github.com/openai/codex/commit/ca488c0f0bf7217d80781f39b3b39242bcf1fd29)

**DeepSeek Harness `master`** 在窗口内无新提交。HEAD [`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`](https://github.com/deepseek-ai/deepseek-harness/commit/da0d9842537f4ce472691d53ad9467eaa5a0b0a8) 为北京时间 12 月 5 日 20:54:56，包含 `0.2.3-alpha.4` 版本号变更。以上核对的是默认分支源码与开关状态，客户端发布或部署未核验。
