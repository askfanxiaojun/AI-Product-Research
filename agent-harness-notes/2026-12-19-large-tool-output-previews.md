# 每日 Agent 源码课 · 第 25 期｜大工具结果的预览与按需读取

北京时间 2026 年 12 月 19 日

手机助手把会场的停车手册转到车机。你问「我开了装车顶箱的车，地下停车场哪个入口能进？」工具查到一份很长的文本，限高例外写在中间。车机如果只看开头和结尾，很容易给出一条看似完整的建议。

**核心结论。** 大结果进入模型前需要明确展示边界。Codex 的 MCP 路径按预算构造模型可见输出，并保留原始结果供部分其他调用路径使用。DeepSeek 的 spill 策略在启用且存储成功时，把完整文本保存到会话外的存储，模型收到带定位信息的预览。用户问题的完成需要找到这条限高例外，工具结束或预览返回只是中间状态。

默认分支 HEAD：[Codex main `6c669883341a8f8e8cfd9a5c35c134708d660a82`](https://github.com/openai/codex/commit/6c669883341a8f8e8cfd9a5c35c134708d660a82) · [DeepSeek Harness master `9e7a0955611d0ce6ad198b8b750cbb90ee1d120b`](https://github.com/deepseek-ai/deepseek-harness/commit/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b)。本课专注于一次工具结果的原件与预览，第 4 期讨论工具结果和失败语义，第 10 期讨论整体上下文预算。

## Codex｜按调用快照生成模型可见结果

1. MCP handler 在执行使用的同一份配置快照中选结果预算，优先取 prepared call 的 `output_token_limit`，其次取模型截断策略。执行后结果进入 `McpToolOutput`，附带所选策略。[handlers/mcp.rs L346–405](https://github.com/openai/codex/blob/6c669883341a8f8e8cfd9a5c35c134708d660a82/codex-rs/core/src/tools/handlers/mcp.rs#L346-L405)
2. `McpToolOutput::response_payload` 在模型返回路径应用带序列化余量的 `truncate_function_output_payload`，而 `code_mode_result` 从原始结果构造程序值。在历史记录层，`record_item_with_metadata` 也对适用的 tool output 处理预算，可用元数据覆盖回退上限。本课证据覆盖这些模型输出和 Code Mode 路径，未确认通用的可重新读取全文的定位符契约。[tools/context.rs L206–306](https://github.com/openai/codex/blob/6c669883341a8f8e8cfd9a5c35c134708d660a82/codex-rs/core/src/tools/context.rs#L206-L306) · [history.rs L897–921](https://github.com/openai/codex/blob/6c669883341a8f8e8cfd9a5c35c134708d660a82/codex-rs/core/src/context_manager/history.rs#L897-L921)
3. 集成测试把较大的 MCP 回显送入模型，检查后续请求可见截断标记；另测可容纳的结果仍完整。不能把有截断标记的内容当手册全文。[truncation.rs L825–859](https://github.com/openai/codex/blob/6c669883341a8f8e8cfd9a5c35c134708d660a82/codex-rs/core/tests/suite/truncation.rs#L825-L859)

## DeepSeek Harness｜先保存完整文本，再给模型带定位符的预览

1. 挂载 spill-policy 并配置 `maxInlineTokens` 后，`tools/post-execute` 对适用结果调用 `bound`。它估算内容 token，超额时按会话 ID、工具名和调用 ID 保存本次完整文本。预留通知空间后保留首尾，补上省略提示和定位符。已接管输出 value 的结果、`read` 和部分嵌套结果按各自分支处理。完整保存的是文本，混合结果中的图片另有保留规则。[开关 L35–55](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/spill/spill-policy/src/index.ts#L35-L55) · [保存与预览 L92–151](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/spill/spill-policy/src/index.ts#L92-L151)
2. 本地后端通过 `saveTextFile` 写入独立的会话目录，使用独占文件创建。测试验证完整文本进入存储、模型收到预算内的预览与位置。存储失败、没有 backend 或无会话归属时保留原结果，所以该策略本身不提供硬性上限。[本地存储 L108–131](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/spill/spill-local/src/store.ts#L108-L131) · [预览测试 L177–211](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/spill/spill-policy/tests/spill-policy.spec.ts#L177-L211) · [回退测试 L532–560](https://github.com/deepseek-ai/deepseek-harness/blob/9e7a0955611d0ce6ad198b8b750cbb90ee1d120b/packages/spill/spill-policy/tests/spill-policy.spec.ts#L532-L560)

## 对照

| 问题 | Codex 所查 MCP 路径 | DeepSeek 所查 spill 路径 |
| --- | --- | --- |
| 模型收到什么 | 按工具或模型预算裁剪后的返回 | 保存成功后收到首尾预览、遗漏提示与定位符 |
| 关键行在中间怎么办 | 设计者需提供可搜索或分页的业务工具。所查路径的原始 Code Mode 值有自己的访问方式 | 依照 locator 定向读取，受后端、权限和原件有效期约束 |
| 异常怎么处置 | 用测试观察实际供模型读取的结果边界 | 存储失败时回退原内容，需要上游另有安全预算 |

**推断。** 预览和原件引用可以减少首轮上下文压力，也会增加一次按需读取。最值得保留的是来源和可检索性。若原件失效或不可读，助手应反映证据缺口。源码与测试断言已核对，本次未运行测试。

## PRD｜限高结论必须能回到原文

- 触发：停车工具返回超过内联预算的手册时，保存同一权限作用域的原件引用、版本和有效期，并返回短预览。前端显示「正在核对入口限高」。模型只在预览找不到目标时调用定向文本查询。
- 状态与完成：定向查询命中对应入口、限高值和相关例外，且有来源页码或段落 ID，才标为「已核实」。存储失败或引用失效时允许重新查询一次，仍缺证据则显示「这份资料暂时无法确认限高」。车机可以展示服务方咨询入口。
- 主验收：把唯一决定性限高例外放入首尾预览之间。断言预览返回后任务仍待核实，定向读取得到正确条款，结论带来源。再注入引用失效、端间账号切换和存储失败，检查零次越权读取、零次无证据完成。将模型输入边界作为独立的验收点。
- 建议指标：预览缺关键行的夹具中，二次定位召回率至少 95%，无证据完成与跨账号读取均为 0。相对全文注入基线，P95 内联 token 下降至少 50%，并记录额外读取耗时和总交付耗时。

## 最近 24 小时默认分支更新

北京时间 **2026-12-18 09:48:14 至 2026-12-19 09:48:14**。按 GitHub 默认分支可达提交时间核对，Codex main 56 个，DeepSeek Harness master 无新提交。以下精选 4 项。

- **工具调用参数预算改为单次扫描**。按每次替换实际节省的序列化字节扣减超额预算，达到预算即停。测试检查跨输出剩余超额传递且末尾参数保持完整。关乎调用参数元数据，与本课的结果正文预算是不同对象。 [6c66988](https://github.com/openai/codex/commit/6c669883341a8f8e8cfd9a5c35c134708d660a82)
- **Code Mode 的历史和笔记工具暴露结构化返回类型**。给九个工具生成输出 schema，例如结果列表和可选分页游标，集成测试核对返回签名。改善读回历史的定位能力，有助于找具体结果，但没有新增通用溢出存储。 [68d847b](https://github.com/openai/codex/commit/68d847b07bcc38a7ca8cbf623f74bb0abefcf962)
- **TUI 折叠问题仍可看预览**。在输入框上方显示进度、Markdown 摘要和答案选项，编辑器暂不可用时保留答题快捷键语义。测试覆盖排队消息与未提交草稿保护。影响用户等待输入的体验。 [2e1a2a4](https://github.com/openai/codex/commit/2e1a2a4a4f481758a18e10de06948913cf57e134)
- **已注册远程执行器支持按需同步插件**。在认证、托管配置和插件开关满足条件时声明 plugin/reconcile，账号切换需重新注册。测试覆盖能力门槛、账号切换和 token 轮换。属于部署集成。 [84bae7c](https://github.com/openai/codex/commit/84bae7cbca6df70cd5cb284f8933e7485c72a4b3)

以上为源码合入。窗口内 Codex 发布了 [v0.180.0-alpha.8](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.8) 等预发布。最近可见的 [Codex v0.179.0 稳定版](https://github.com/openai/codex/releases/tag/rust-v0.179.0) 与 [DeepSeek v0.3.0-rc.4 候选版](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.4) 均在窗口之前。精选提交与安装包包含关系未逐项核验。
