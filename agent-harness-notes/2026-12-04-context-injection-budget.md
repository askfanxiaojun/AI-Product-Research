# 每日 Agent 源码课 · 第 10 期｜换到车机后，“按上次方案”该带多少上下文？

2026-12-04 · 上下文注入与预算 · 阅读约 8–10 分钟

用户在手机上比较了三套机场出行方案，临近上车才确定“走高速、从东入口进停车场、不要自动预订”。上车后他说：“按刚才的机场方案，告诉我该几点出发。”座舱要继承已确认条件，还要给新的路况查询和回答留出模型上下文。若把整段历史拼进去，旧选项和已确认方案会混在一起；若只截对话最后一句，则可能丢掉明确限制。

**先决定本轮使用哪些事实，再为它们分预算。** Codex 提供由宿主提交带键的附加上下文，按条裁剪并对有效渲染做增量更新。DeepSeek Harness 的会话引用插件读取一个明确引用的源会话，按进入当前 step 的模型路由决定预览大小。前者适合演示已结构化的交接状态，后者适合演示用户显式引用旧会话。机场场景是对机制的类比，源码核对范围分别是 App Server 客户端字段及会话引用插件。

## 三个容易混在一起的预算

| 预算 | 判断什么 | 典型误区 |
|---|---|---|
| 单条内容限制 | 一条附加上下文或一个来源预览最多放多少 | 以为三条各自合格，就能装进整次请求 |
| 本轮上下文预算 | 当前路由还容得下多少历史、注入、工具 schema 与输出余量 | 把模型标称窗口当成本轮可用空间 |
| 业务约束保真 | 哪些约束即使压到很小也必须保留 | 把“不自动预订”塞在长文本中段，交给通用裁剪 |

裁剪解决尺寸，可信度和新鲜度仍要由来源校验与业务逻辑负责。一次成功注入只说明内容进入模型请求。用户任务完成仍需要有效路况、出发时间及所采用约束。

## Codex｜由宿主提供当前上下文，条目变化才追加

1. **入口与触发。** App Server v2 的 `turn/start.additionalContext` 是以来源 ID 为键的实验字段。省略或传 null 保留现有集合，传 map 在输入送达时替换，包括用空 map 清除活动集合。协议明确已记入对话的内容依旧可能保留在历史里。请求处理器先校验条目，核心送达时用 `record_delivered_additional_context()` 构造 section，再交给 `record_input_world_state()` 更新会话与模型侧记录。[实验字段和替换语义](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/app-server-protocol/src/protocol/v2/turn.rs#L227-L233) · [准入校验](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/app-server/src/request_processors/turn_processor.rs#L676-L685) · [送达时构造 section](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/core/src/session/turn.rs#L1297-L1311) · [写入上下文和活跃快照](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/core/src/session/world_state.rs#L53-L82)
2. **预算与表达。** `AdditionalContextState::new()` 对每条 value 传入 10,000 的估算 token 参数。截断工具用近似的 bytes/token 转换，超长时保留头尾并加中间省略标记，封装也会增加开销。`Application` 以 developer 消息表达；`Untrusted` 在 `UntrustedAsToolOutput` 开启时是无关联调用 ID 的独立工具输出，关闭时是带外部来源标签的 user 消息。该开关在本 SHA 为 Stable、默认开启，入口字段仍标记实验。开发者角色应由宿主信任边界决定。[逐条裁剪与包装](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/core/src/context/world_state/additional_context.rs#L29-L82) · [按近似字节规划](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/utils/string/src/truncate.rs#L26-L42) · [开关状态](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/features/src/lib.rs#L1409-L1414)
3. **重复与总量。** `render_diff()` 比较同一来源键渲染后的哈希，相同则沿用原 ID，变更才发新条目。测试直接检查模型输入中的条目数量与超长文本头尾。源码另有对全量活跃上下文和自动压缩计量范围的判断，逐条 10,000 这个值本身没有表达多源总量。这里没有核对 Codex 是否有与另一端一样的会话提及交互。[来源键与渲染哈希](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/core/src/context/world_state/additional_context.rs#L132-L170) · [请求级去重测试](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/core/tests/suite/additional_context.rs#L643-L684) · [请求级裁剪测试](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/core/tests/suite/additional_context.rs#L945-L980) · [全量与自动压缩计量](https://github.com/openai/codex/blob/8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac/codex-rs/core/src/session/context_window.rs#L56-L89)

## DeepSeek Harness｜显式引用，按本步模型给每份预览分配空间

1. **入口与触发。** 启用 `SessionReferenceResolver` 后，`agent/pre-step` 的监听器在准入成功时处理直接用户消息里的规范会话引用。它用该 step 已选的 provider/model，按引用读取会话当前表层，然后把捕获的数据作为来源明确的额外 user-role 消息放在原消息之后。预览包含 `capturedThroughSeq`，并提示其内容是非可信背景。请求构建用 `session.deriveMessages()`，后续看到的是目标会话保存的快照。[pre-step 探测与紧邻插入](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/index.ts#L149-L193) · [捕获与来源标记](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/index.ts#L334-L393) · [引用信任提示](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/spill.ts#L6-L10) · [派生请求](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/agent.ts#L707-L724)
2. **预算公式。** `referenceBudget()` 有显式 `maxReferenceBytes` 时直接用该值；否则每个来源的上限为 `max(65,536, floor(contextWindow × 4 × referenceContextFraction))` 字节，默认比例 0.2，缺容量、LLM 服务或适配器时回落到 64 KiB。四字节一 token 用来估算容量，实际检查针对安全序列化后的每个 JSON 对象的 UTF-8 字节。上限独立应用于每个来源，一条消息最多三份，包装与省略说明在预览预算之外。测试用 200,001 token 窗口得到 160,000 字节，用 8,000 token 窗口仍得到 65,536 字节。小模型尤其需要外层总量保护。[默认参考比例](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/index.ts#L56-L65) · [数量、容量与配置](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/config.ts#L6-L22) · [预算计算与失败](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/index.ts#L396-L422) · [不同路由下的预算断言](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/tests/session-reference.spec.ts#L525-L559)
3. **保留顺序与遗漏。** `retainReferencedSession()` 投影直接用户文本、助手文本和检查点，排除工具结果、推理和其他注入上下文。超过预算时先删旧的非检查点消息，保留最新消息与检查点的席位；仍超限时压短最长保留文本。UI 或模型可以从同一上下文的省略说明得知预览有缺口。配置了 spill 存储时可附完整捕获投影的定位信息，缺存储或保存失败会如实标明。360 字节的中文测试仍能看到检查点、最新文本前缀和省略提示。[投影、精确字节检查与保留顺序](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/projection.ts#L39-L145) · [省略事实和捕获版本](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/index.ts#L364-L387) · [可选溢写](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/src/spill.ts#L23-L49) · [中文裁剪断言](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/context/session-reference/tests/session-reference.spec.ts#L1174-L1205)

## 同一个出行交接，适合交给谁处理

| 问题 | Codex 附加上下文 | DeepSeek Harness 会话引用 |
|---|---|---|
| 内容从哪里来 | 宿主先准备并提交带键的片段 | 用户明确引用，插件从当前表层捕获 |
| 怎么控制每份大小 | 按 value 近似 token 上限，裁掉中段 | 按路由分配精确 UTF-8 预览字节，先删旧消息再压文本 |
| 源发生变化怎么办 | 送达新 map 后，以渲染差异更新活动集合 | 已捕获快照保留捕获位置，之后的源更新需要重新取证 |
| 最容易漏什么 | 逐项合格后仍可能超整体预算；清空活动集合后历史仍在 | 源会话长、多个引用累加、小模型 64 KiB 下限时可能没有足够总余量 |

**产品推断。** 已确认的出行条件适合用短结构传递，长会话适合保留为可追溯证据。两种源码中的局部预算都不能推出整次请求一定能放下。所查测试均来自源码断言，未本地执行。

## 可进入 PRD 的一条规则

**跨端交接时，为“已确认约束”单独留预算。** 触发条件是用户在新端继续同一任务，且服务端匹配到对应任务和可读来源。优先装入当前用户指令、确认过的地点与限制、来源版本和更新时间。先按本轮实际路由预留工具 schema、输出及后续工具回填余量，再用剩余预算加入长引用。旧方案、失败搜索与解释过程可按优先级丢弃。关键字段缺失、版本冲突或来源失效时，状态进入待确认，明确指出缺哪一个字段。完成时应呈现按确认条件重新查询得到的出发时间，并标注使用的实时数据时间。

| 异常验收 | 预期 |
|---|---|
| 三条长引用加上工具 schema，同时换成小窗口模型 | 先保留“东入口、不自动预订”等确认项，再裁长证据。无法容纳最小必需集时走待确认 |
| 旧会话写西入口，最新已确认状态为东入口 | 使用东入口。历史仍可追溯，旧入口不得进入最终导航请求 |
| 来源已撤权或同步版本未知 | 不引用旧文本。提示无法确认入口或请用户重新选择 |
| 引用被截断但关键字段齐全 | 继续查询路况，不阻塞出发建议。记录裁剪量与实际发送的来源版本 |

建议首期验收：双端测试集关键约束保留率 **≥99%**，超窗拒绝率 **<0.1%**，已撤权引用进入模型请求次数 **0**，在线状态下交接上下文准备额外时延 **P95 ≤400 ms**。按模型路由分别看分布，避免大窗口掩盖小窗口的问题。

## 最近 24 小时默认分支更新

北京时间 **2026-12-03 09:50:12 至 2026-12-04 09:50:12**，按默认分支可达提交的提交者时间核对。

**OpenAI Codex `main`** HEAD `8e5955ebab2f6a9d8a7d531cd2791d478d44b5ac`，窗口内 74 条。以下精选 4 条，核对了差异和相关测试。

- **后台压缩遵守会话的自动压缩设置。** 之前关闭自动压缩后仍可能发出后台压缩请求。现在启动、领取结果和等待阶段都检查策略，回归验证禁用线程只发普通请求。与上下文压力有关，作用点是压缩调度。[提交 #65473](https://github.com/openai/codex/commit/1b8b5560bc2892be957af68878033219b46c9b7a)
- **插件变化后技能列表及时更新。** 插件技能目录在文件监听范围外。有效插件变更现在主动发 `skills/changed`，并阻止 TUI 的迟到启动响应覆盖最新列表。回归覆盖两处行为。和本期预算无直接关系，改善可用技能发现。[提交 #65599](https://github.com/openai/codex/commit/5364d3a80e08998a55f1d7929c4d8c1568475430)
- **`codex exec --cloud` 支持非交互运行。** CLI 可启动或继续 Cloud 线程、输出文本或 JSON，并从历史补回未流出的答复。相关测试验证登录优先级、失败保留上次消息文件和未知终态处理。与本期注入路径无直接关系，扩展脚本集成。[提交 #65586](https://github.com/openai/codex/commit/0fce23f169002c1a4c81b8b5ee21aba831f8e523)
- **`codex exec --json` 保留 Agent 消息阶段。** 完成的消息项会携带模型报告的 `phase`，让集成端区分进度解释、部分回答和最终回答。测试覆盖三种值及字段缺省。与本期无直接关系，作用在输出事件语义。[提交 #65606](https://github.com/openai/codex/commit/02703997cb6a9af85fcb8728a731da3bfcc8a054)

**DeepSeek Harness `master`** 在窗口内无新提交。HEAD [`841f76d3c51966375ebed9b25512ebce4ac02079`](https://github.com/deepseek-ai/deepseek-harness/commit/841f76d3c51966375ebed9b25512ebce4ac02079)，北京时间 11 月 28 日 19:40:37，包含 `0.2.3-alpha.3` 版本号变更。以上均是默认分支源码状态，客户端发布及部署未核验。
