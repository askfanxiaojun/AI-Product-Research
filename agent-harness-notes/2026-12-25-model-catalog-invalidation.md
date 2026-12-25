# 每日 Agent 源码课 31｜模型列表变了，已打开的选择器怎么知道？

2026-12-25（北京时间）

用户正在手机助手里规划周末行程。上车后打开同一任务，想把模型调到高推理档。车端刚载入第一页选项，服务端随后确认当前模型只支持较低推理档。手机还在用旧目录，车端另有一个较慢的请求在途。产品要回答两件事：何时更新选项，哪个响应有权覆盖屏幕上的状态。

**结论**：Codex 在 App Server 比较默认提供方的完整可呈现列表，有实质变化才发失效通知。DeepSeek Harness 的模型选择客户端在收到模型、设置、凭据等 Host 事件后重拉，并用代次阻止旧响应回写。目录更新、已保存选择和新提交得到确认是不同状态。

源码快照：[Codex main](https://github.com/openai/codex/commit/e5704dc1557174665ce8721e68004e06707ae34c) · [DeepSeek Harness master](https://github.com/deepseek-ai/deepseek-harness/commit/e018ed8b99eca2bef24dcd5299146e4e9ab002c4)。对照范围为选择器目录一致性，前期模型路由一课关注请求由谁执行。本期静态核查源码与测试。

## Codex｜用完整列表的变化通知客户端

1. `CatalogRequestProcessor::model_list` 生成完整支持列表，再切出调用方要的分页。先回响应，随后在默认目录路径挂 watcher，基准使用完整列表，覆盖隐藏项。显式查非默认提供方走独立临时目录，不启动本条 watch。[提供方分支](https://github.com/openai/codex/blob/e5704dc1557174665ce8721e68004e06707ae34c/codex-rs/app-server/src/request_processors/catalog_processor.rs#L228-L255) · [分页与订阅](https://github.com/openai/codex/blob/e5704dc1557174665ce8721e68004e06707ae34c/codex-rs/app-server/src/request_processors/catalog_processor.rs#L291-L310)
2. `ModelListWatch::start` 在等待新事件前先比一次，补上首次响应和订阅之间的竞态。`notify_if_changed` 从内存构建 picker 列表，比较提供方与有序模型列表，变化时广播 `model/list/changed` 和 `modelProvider`。已初始化且未屏蔽通知的同一 App Server 客户端可用同样过滤条件从第一页重拉。只换 ETag 而选项相同时不会广播。[watcher 与差异比较](https://github.com/openai/codex/blob/e5704dc1557174665ce8721e68004e06707ae34c/codex-rs/app-server/src/model_catalog.rs#L239-L337) · [协议说明](https://github.com/openai/codex/blob/e5704dc1557174665ce8721e68004e06707ae34c/codex-rs/app-server/README.md#L315-L325)
3. 测试覆盖推理档受限、共享缓存的新速度档、网关回退到内置模型，以及选项未变时静默。这里证实通知与重拉协议。所核对范围未覆盖每一种客户端是否订阅并防止旧响应覆盖。[集成测试](https://github.com/openai/codex/blob/e5704dc1557174665ce8721e68004e06707ae34c/codex-rs/app-server/tests/suite/v2/model_list.rs#L523-L573)

## DeepSeek Harness｜用 Host 事件刷新，用客户端代次否决旧响应

1. 挂载相应 Web 客户端插件时，`ModelDirectoryResolver` 创建共享目录，监听 `llm/models-updated`、适配器变动、设置、凭据及辅助模型变化，触发刷新。连接重置还会清理 Host 特定数据并重置会话投影。[事件接线](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/client/ui-model-selection/src/client/service.ts#L30-L55)
2. `ModelCatalogDirectory.load` 在同一代共享在途 RPC。`refresh` 先递增代次，再调用 `models.catalog()`。只有当前代的成功或失败可发布到共享 store。普通刷新保留前值，失败可显示错误；切换连接的重置清空目录和已记住的推理档信息，避免上一 Host 数据在新连接加载期间留在屏幕。[共享请求与代次检查](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/client/ui-model-selection/src/client/catalog.ts#L46-L89) · [刷新及重置](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/client/ui-model-selection/src/client/catalog.ts#L92-L127)
3. 会话级 `ModelDirectory` 用目录核对已保存选择是否仍可路由；其状态可以保留选择同时表达当前不可用。测试验证旧代成功和旧代失败都不能发布，以及普通刷新失败保留旧值、Host 重置失败清空旧值。证据覆盖这个 Web 客户端组合。[选择和可用性](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/client/ui-model-selection/src/client/directory.ts#L164-L201) · [竞态与失败测试](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/client/ui-model-selection/tests/catalog.client.spec.ts#L52-L136)

两条链可以组合。服务端只在实际可见数据变化时通知，可以降低无效刷新；客户端在本地隔离请求代次，可以避免重拉本身引入乱序。对用户来说，“上次选了什么”“现在可以选什么”“刚点的新选项是否已保存”都应有独立状态。以上代码没有建立手机与座舱的业务账号同步语义。

## PRD｜支持跨端推理档刷新

后端在能力变化后对同一租户和提供方发失效通知。手机、座舱同一视图按 `租户 + 提供方 + 筛选条件` 分域，每次重拉生成本地代次。从第一页替换列表，只让最新代更新该视图。旧选择可显示为“上次选用 · 当前不可用”，并给出可选档位。普通网络错误显示“未能核实可选档位”，换账号或 Host 立即清除上一作用域视图。提交由服务端再次核验当前能力；只在服务端接受并读回选择后显示“已切换”。

验收：旧请求 A 被延迟，新请求 B 已移除高档，随后 A 成功或超时。两端均维持 B 的状态，旧高档不复活，旧请求的错误也不覆盖成功状态。用户恰好在 A 与 B 之间点高档时，服务端拒绝已失效选择，界面刷新并说明原因。换账号期间上一账号目录不可见。建议指标：联网时收到失效到双端可选列表一致 P95 ≤ 2 秒；同一视图 1 万次乱序和切换回放，旧响应覆盖、旧账号目录串入、虚报切换成功均为 0。

## 默认分支过去 24 小时

北京时间 2026-12-24 09:16:08 至 2026-12-25 09:16:08，按默认分支提交者时间核对。

**Codex main，21 条，精选 4 项**

- 默认模型目录新增变更通知；经理层区分选择器目录变化和提供方目录更新，并防止并发旧缓存覆盖网关拒绝。测试覆盖推理档变化、缓存与拒绝的竞态。本课直接相关。[#70618](https://github.com/openai/codex/commit/44a0abce8a464da69b3e470f2301dc825b499aee) · [#70606](https://github.com/openai/codex/commit/69820490a3b0ad6165d553142a0f6ffd8e2488b1)
- 可识别的超大 MCP stdio 响应只让对应调用报错，共用连接可继续。测试覆盖超大响应后再次调用及无法明确识别的情况。工具可能已完成动作。与本课无直接关系。[#70628](https://github.com/openai/codex/commit/e5704dc1557174665ce8721e68004e06707ae34c)
- 非精选插件的后台缓存变化会触发刷新回调；与手动刷新相撞时避免重复刷运行时。测试覆盖两个顺序以及 `skills/changed`。同为缓存变更通知，影响插件能力，模型目录路径独立。[#70614](https://github.com/openai/codex/commit/c17c32572fa4ae10d8c53b929a061c57f410fc97)
- 并发写记忆笔记时，若另一个请求刚创建目录，确认是有效目录后继续。测试核对并发创建下两份笔记都在。与本课无直接关系。[#70544](https://github.com/openai/codex/commit/3371fa034645554f78773e670a57ed40fe4eb90c)

以上为默认分支源码合入。窗口内发布 [rust-v0.181.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.20) 等预发布，核对时最新稳定版为 [rust-v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0)。本课的通知按 App Server 当前连接的通知过滤配置生效。

**DeepSeek Harness master，窗口内无新提交。** Releases 前四条均早于该窗口，最近一条为 12 月 23 日 21:50 发布的 [dsh-v0.4.0-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-alpha.1)。本文基于默认分支快照。
