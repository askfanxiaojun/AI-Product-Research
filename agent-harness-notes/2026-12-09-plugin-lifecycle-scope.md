# 每日 Agent 源码课 · 第 15 期｜关掉插件后，哪个任务从什么时候开始不能用？

2026-12-09 · 插件生命周期与作用域 · 阅读约 8–10 分钟

出行助手用日程插件帮用户规划接站。个人行程仍在读取自己的日历。用户另开一条工作行程，说“这趟只用我发来的信息，把日程插件关掉”。稍后，用户又打开设置，决定停用整个工作配置里的日程集成。两次操作都叫“关闭”，但前者应只影响目标任务，后者要让整个配置停止使用插件。若车机只看到一个“关”的图标，就无法判断旧任务是否仍在运行。

**给插件三个独立的状态：已安装、目标作用域允许、运行时已经应用。** Codex 的线程路径体现“保留安装，只在指定线程的任务中排除”。DeepSeek Harness 的 Profile Manager 体现“先保存配置，再判断运行时已生效、需要重启或失败”。这两条链展示的是不同范围的关闭动作，正好对应同一个产品问题：控制谁能用，以及什么时候能承诺已停用。

## 两条源码链

### Codex｜线程选择随任务生效，安装变更触发运行时刷新

1. **保存范围。** App Server 的 `thread/settings/update` 或 `turn/start` 接收 `disabledPluginIds`。传新列表替换，省略或 null 沿用，空数组清除。文档说明 resume 保留选择，fork 从指定历史边界恢复选择。测试逐个核对替换、保留和清空后的通知。它适合表达“这条线程关掉插件”，无需删除插件包。 [配置与线程范围](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/app-server/README.md#L699-L729) · [设置语义回归](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/app-server/tests/suite/v2/thread_settings_update.rs#L175-L214)
2. **运行时范围。** 构造 TurnContext 时，`plugins_for_config()` 的结果经 `without_plugins()` 按线程设置标记禁用。任务准入后，`start_task()` 调用 `activate_plugin_selection()`。列表变化时更新活动选择、标记 MCP 运行时需要刷新，同时对比有效插件 hook 与当前运行时，不一致就刷新 hook。解析 step 所用 MCP binding 时会尝试消费刷新。由此可以分别观察“设置已写入”“该任务已采用”“该 step 的工具实际可用”。Apps 里独立或共享的连接器还有归属规则，不能用单一插件开关替代数据授权。 [按线程筛选加载结果](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/core/src/session/turn_context.rs#L1471-L1480) · [禁用保留已加载元数据](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/plugin/src/load_outcome.rs#L123-L139) · [任务启动入口](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/core/src/tasks/mod.rs#L316-L327) · [活动选择、刷新与 hook](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/core/src/session/plugin_selection.rs#L9-L32) · [step 刷新边界](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/core/src/session/mcp.rs#L495-L533)
3. **卸载是独立操作。** 所查的本地 `plugin_uninstall_response()` 先卸载，再尝试重载配置。成功时清插件与技能缓存、通知线程刷新 MCP、刷新 hook；配置重载失败时只清缓存，仍可返回卸载成功。另一个有效插件变化回调会异步发 `SkillsChanged` 并安排刷新。请求成功、目录变化和运行时收敛各自有时点。此处验证的是 App Server 对插件贡献的管理路径，未将其外推为任意进程内插件的通用热卸载承诺。 [本地卸载与回退](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/app-server/src/request_processors/plugins.rs#L2129-L2160) · [缓存与运行时更新](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/app-server/src/request_processors/plugins.rs#L540-L551) · [异步变更通知](https://github.com/openai/codex/blob/d482f280f0745401787cd694aebd154403e5f3a2/codex-rs/app-server/src/effective_plugin_change.rs#L27-L59)

### DeepSeek Harness｜保存 Profile，再核对运行时是否应用

1. **管理入口。** `setPluginEnabled()` 先按 entry ID 找配置行，检查只读限制，再调用 `writePluginEnabled()` 保存并 reload。启停 bundle 则用 `setBundleEnabled()` 改 profile 的组合层选择，保留已安装依赖。 `change()` 从磁盘前后差异得到 `changed`，分别给出 `application`。没有 HMR 时会校验配置能组合，但结果为 `restart-required/no-hmr`，运行中的插件可继续存在。HMR 开启时，如果最终生效行的启用状态与用户操作不同，还可报告 `overridden`。 [保存与应用入口](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/boot/plugin-manager/src/index.ts#L1000-L1029) · [reload 与结果判定](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/boot/plugin-manager/src/index.ts#L1425-L1477)
2. **热更新和资源拥有者。** HMR 的 `reconcileProfile()` 比较磁盘与运行中的模块，安排停止或替换，再调用 `recomposeProfile()`。在重新发布包解析映射的路径，`recompose()` 先移除已不在配置 generation 中的行，等待相应 fiber 及 Loader 收尾，再发布新映射。应用后还会等待 Loader 并检查新出现的激活失败。插件通过作用域 effect 注册的贡献拥有撤销函数，卸载时撤销。可直接核对的工具作用域例子是 `registered()`：从当前层、祖先与全局选择实际定义，继承来的定义受作用域限制。 [热重载边界](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/boot/hmr/src/index.ts#L937-L983) · [先停止再发布](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/boot/app-boot/src/index.ts#L361-L399) · [应用和激活诊断](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/boot/app-boot/src/index.ts#L407-L427) · [副作用注册与撤销](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/scope/src/store.ts#L219-L265) · [按作用域解析工具](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/tools/src/index.ts#L339-L360)
3. **用两个测试区分状态。** 启用 HMR 的禁用 bundle 用例断言日志顺序是先停止插件再发布，兄弟插件实例保持原样。无 HMR 的同操作用例断言：`changed: true`，`application: restart-required`，旧 fiber 仍为 ACTIVE，旧的包查找仍可用。覆盖的是这条 Profile 管理链。不同插件的外部请求是否可取消，取决于插件和下游服务如何响应，测试没有统一的远端撤回保证。 [插件收尾与需重启的对照回归](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/boot/plugin-manager/tests/package-reload.spec.ts#L233-L261)

## 同一个开关，三个作用范围

| 用户动作 | 对应状态 | 完成凭证 |
|---|---|---|
| 这趟行程禁用日程插件 | 目标任务或线程的有效能力集合变化 | 新任务/步骤实际选用的配置与可调用能力 |
| 工作配置停用日程集成 | 配置已保存，运行时正在收敛或待重启 | 卸载或替换回执、目标配置的能力探测 |
| 撤销日程账户访问 | 凭证和执行授权变化 | 授权服务回执，后续调用拒绝旧授权 |

第一行借鉴 Codex 的线程选择，第二行借鉴 DeepSeek Harness 的 Profile 应用状态。第三行是独立的产品决策。挂载、可见性和授权在模型提示里可以同时表示，执行端还应按目标作用域和当前策略执行检查。所有测试结论来自仓库断言，未在本地执行。

## 可直接写进 PRD

**显式记录停用范围和生效边界。** “仅这趟关闭”写当前任务策略，刷新模型可见技能和工具，不影响另一条个人任务。“工作配置停用”先保存目标版本，管理页显示“已保存，正在停用”或“已保存，重启后生效”。若属于访问撤权，服务端接受后立即阻止新的敏感调用，旧插件有 fiber 尚未清理也适用。对已经发往服务商的请求单独标记处理中，按能力取消，收到迟到回包时按撤权规则抑制返回。界面“已停用”条件为目标作用域的下一次能力解析已移除插件，且运行时已应用或权限入口已按明确的撤权语义关闭。界面同时保留操作状态供换端对账。

| 异常验收 | 预期 |
|---|---|
| 工作行程关闭插件，个人行程同时正在运行 | 工作行程的下一次能力解析不提供日程插件；个人行程保持其独立设置 |
| 设置已保存，当前端无热重载 | 显示待重启；不把旧运行时报告为已停止 |
| 旧请求在停用后返回 | 撤权模式下拦截迟到数据；记录真实调用终态，不向用户误报撤销已传输请求 |
| 新插件装载失败，另一个插件仍健康 | 报告激活失败；兄弟插件仍可用；不把保存成功渲染成应用成功 |

建议验收：作用域串用 **0 次**，待重启误报已停用 **0 次**，接受撤权后新的敏感调用放行 **0 次**；在线无运行中阻塞的配置更新到有效能力收敛 **P95 ≤2 秒**，单列需要重启和超时样本。

## 最近 24 小时默认分支更新

北京时间 **2026-12-08 09:19:54 至 2026-12-09 09:19:54**，按默认分支可达提交的提交者时间核对。

**OpenAI Codex `main`** HEAD `d482f280f0745401787cd694aebd154403e5f3a2`，窗口内 84 条。以下精选 4 条，核对了提交差异与相关测试。

- **插件加载移除八路并发上限。** 改用有序 futures，让独立加载可以并行推进，仍按配置名称顺序消费结果，保留重复 MCP 服务优先级与 hook 告警顺序。测试将十个插件卡在同一发现点，再验证顺序。直接相关，影响插件何时就绪。 [提交 #66483](https://github.com/openai/codex/commit/b2a81ed1f1e1c8e2f59643704ef9564184848946)
- **仅由插件配置的 App 继承停用默认值。** 以前省略 `enabled` 可能在反序列化时意外启用。回归覆盖继承停用、插件明确启用及已有顶层配置。直接相关，影响有效能力计算。 [提交 #66485](https://github.com/openai/codex/commit/6f5a69928844c06c5b5d48c710336edbd9ac12c9)
- **审批审查默认交给用户。** 显式配置或托管要求仍可选择自动审查。测试覆盖 App Server 默认值、覆盖值和 TUI 新建线程。与本期相邻，改变插件工具的审批体验，不改变插件安装。 [提交 #66480](https://github.com/openai/codex/commit/6fff05195964c78c7a0b7c59110885962f9d2332)
- **Search MCP 无法接管时保留原生实际搜索路由。** 仅在 Apps 已启用且托管配置允许时抑制原生搜索，原生路径可继续按条件回退。测试覆盖 API key、托管 standalone 和运行时选择。与本期相邻，集成可用状态决定工具路由。 [提交 #66498](https://github.com/openai/codex/commit/464d46e426edf060471365545dbac9a711e87c50)

**DeepSeek Harness `master`** 窗口内无新提交。HEAD [`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`](https://github.com/deepseek-ai/deepseek-harness/commit/da0d9842537f4ce472691d53ad9467eaa5a0b0a8) 提交于北京时间 12 月 5 日 20:54:56，包含 `0.2.3-alpha.4` 版本号变更。上述结论以合入源码与所查配置为准，客户端发布和部署状态未核验。
