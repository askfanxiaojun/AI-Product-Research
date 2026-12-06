# 每日 Agent 源码课 · 第 12 期｜“今天走高速”会变成以后每次都走高速吗？

2026-12-06 · 短期上下文和长期记忆 · 阅读约 8–10 分钟

手机出行助手已经记下用户的默认偏好“尽量避开收费路段”。周六赶机场，用户说“今天赶时间，这次走高速”。到车上继续这一趟时，高速例外应该生效。周一新建一趟出行时，默认仍应避开收费路段。直到用户明确说“以后默认走高速”，长期偏好才需要更新。

**先区分事实的作用域，再决定读写哪一层。** 当前任务的状态可以跨设备同步，也可以落盘，但仍只对这趟出行有效。长期记忆的特征是脱离原会话后还能重新取回。源码里，Codex 可从既有 rollout 提炼本地记忆并注入新线程，DeepSeek Harness 的官方长期记忆示例则把存取交给外部 MCP 服务。两种路径都需要产品自己确定“一次性例外能不能晋升为默认偏好”。

## 把连续体验拆成三层

| 层 | 在这个场景存什么 | 什么情况下读取 |
|---|---|---|
| 当前模型上下文 | 当前线程或 Session 的消息、工具结果和注入片段 | 每次组装模型请求 |
| 当前业务任务状态 | “这次走高速”、出行任务 ID、已确认路线版本 | 同一趟行程换端、恢复、重新规划 |
| 长期偏好 | “默认避开收费路段”、用户确认、版本和范围 | 新建符合范围的行程时 |

第二层是产品建议。框架内的持久会话日志可以证明用户说过原话，但产品仍需记录那条信息对哪段业务生效。一个事件写入磁盘，与它可作为跨会话默认值，是两个独立判断。

## Codex｜从旧 rollout 提取，进入新线程时从独立目录读取

1. **当前上下文。** 普通采样路径从当前线程的历史快照调用 `for_prompt()` 后构建模型请求。这条链取的是当前线程历史。长期记忆由另一个扩展入口提供。[模型历史入口 · session/turn.rs 2200–2229](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/core/src/session/turn.rs#L2200-L2229)
2. **长期写入。** 对符合条件的根线程，`start_memories_startup_task()` 按版本启动异步流水线，跳过临时与非根 Agent 会话，并检查 SQLite 记忆状态存储可用性、配额等条件。Phase 1 对符合条件的旧 rollout 做抽取，保存摘要和原始记忆字段。Phase 2 获取全局工作、同步输入，必要时启动专门的整合 Agent，产物位于对应版本的本地目录。显式 ad hoc 保存还有独立的笔记工具，回归测试检查工具确实把内容写入笔记文件。写笔记成功只证明文件存在，当前摘要是否已更新、下一线程是否实际采用，需要另行验证。[后台写流程 · start.rs 20–99](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/memories/write/src/start.rs#L20-L99) · [抽取与保存](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/memories/write/src/phase1.rs#L195-L251) · [整合任务](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/memories/write/src/phase2.rs#L82-L179) · [显式笔记写入测试](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/ext/memories/src/tests.rs#L210-L255)
3. **跨线程读取。** `contribute_thread_context()` 检查 `MemoryTool` 与 `use_memories`。它通过 `build_memory_tool_developer_instructions()` 读取对应版本目录的 `memory_summary.md`，空或读失败时不注入，读到后按预算截断并渲染为 developer-policy 片段。专用检索还需开启 `dedicated_tools`。测试为 v1、v2 各写不同标记，检查 App Server API 与模型请求只读到选中版本，关闭使用记忆后请求没有该内容。源码中 `features.memories` 为 Stable、默认关闭。写入新线程是否参加生成和读取记忆也有各自配置。这里验证的是本地配置目录与 Codex 线程之间的复用。[读取开关与上下文注入 · extension.rs 46–104](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/ext/memories/src/extension.rs#L46-L104) · [版本目录和摘要渲染](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/ext/memories/src/prompts.rs#L31-L64) · [专用工具配置](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/ext/memories/src/extension.rs#L138-L159) · [默认开关](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/features/src/lib.rs#L1623-L1628) · [写入与使用配置](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/config/src/types.rs#L342-L356) · [实际模型请求的读入测试](https://github.com/openai/codex/blob/ae5fc446f809fca463a3dad1eb4981f42117474f/codex-rs/app-server/tests/suite/v2/memory_read.rs#L112-L140)

## DeepSeek Harness｜当前请求取自 Session，长期记忆通过外部工具显式取回

1. **当前上下文。** Agent Loop 调用 `session.deriveMessages()`，用当前 Session 的派生消息组装模型请求。原会话可以持久化、恢复或被独立检索。仓库还有实验性的 `session_search`、`session_event_search`，它们面向旧会话及事件检索。检索到旧对话不等同于把原话晋升为长期偏好。[当前请求 · agent.ts 707–725](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/core/agent-loop/src/agent.ts#L707-L725) · [旧会话检索注册](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/experimental/tool-session-query/src/index.ts#L57-L87)
2. **长期读写接入。** 官方给出默认不加载的记忆 MCP overlay。以 Reference Memory 为例，它把外部 `mcp-server-memory` 可执行文件配置为 stdio，存储路径通过 `MEMORY_FILE_PATH` 指定。DSH 的 `syncTools()` 调用 `listTools()`、注册命名工具；模型调用时经 `client.callTool()` 转给外部服务，执行器校验结果，将返回值交回工具运行时。真正如何存储、如何合并冲突、查询范围多大，由服务承担。DSH 仓库核验的是配置与桥接实现。[参考配置](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/apps/cli/config/examples/mcp-memory/mcp-reference-memory.cordis.yml#L1-L13) · [发现与转发 · tools.ts 193–240](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/tools.ts#L193-L240) · [工具注册](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/tools.ts#L256-L288) · [结果校验](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/src/tools.ts#L477-L512)
3. **如何验证跨会话。** 官方指南让会话 A 确认写工具成功，会话 B 在同一 Host 和存储作用域中新建，随后确认模型主动调用查询工具，并让回答使用查询结果。桥接单元测试验证参数与结构化结果能往返。指南步骤是操作方式，单测验证的是桥接契约，本文未运行外部记忆服务。已查范围包括记忆示例、MCP 桥、Agent Loop 和会话查询，未找到与 Codex 两阶段流水线同型的原生自动抽取实现。[接入与职责](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/user/guide/mcp-memory.md#L5-L11) · [新会话验证方法](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/docs/user/guide/mcp-memory.md#L74-L82) · [桥接单测](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/mcp/mcp-client/tests/tool-definition.spec.ts#L15-L47)

## 同一个出行请求，两种架构取舍

| 问题 | Codex 核对路径 | DeepSeek Harness 核对路径 |
|---|---|---|
| 继续当前对话 | 当前线程历史投影进请求 | 从当前 Session 派生消息 |
| 新会话从哪拿记忆 | 版本化本地记忆目录的摘要，可选专用检索 | 模型调用插件供应商的记忆读取工具 |
| 执行开销与可观测性 | 摘要先进入上下文，需记录来源与生成时间 | 需要一次工具访问，便于记录具体查了什么 |
| 关键边界 | 后台整理有时序与资格条件，目录范围和版本影响命中 | 配置、连接、权限与外部存储作用域影响命中 |

**产品推断。** 预置摘要有利于低延迟和无须显式唤起的个性化，外部检索适合更细粒度的授权、实时纠错和命中审计。两个仓库的实现都不能直接证明账号级跨设备同步。跨设备生效需要产品定义共享作用域、确认规则以及修改和撤回后怎么传播。

## 写进出行助手 PRD 的一个决策

**短期覆盖绑定 task，长期默认绑定用户与明确的应用范围。** “这次走高速”更新当前 taskID 的覆盖项，跨端恢复使用同一任务版本，并反馈「仅本次改走高速」。用户说“以后默认走高速”时，更新独立偏好记录，包含值、范围、来源、版本和更新时间。只有服务端确认持久写入才回复「已更新默认路线偏好」。下次新任务按“本次明确指令 → 当前任务有效覆盖 → 已确认长期偏好”读取。纯推断可以作为待确认候选。若偏好读取超时，允许按本次明确指令继续，同时保留“默认偏好未能确认”的状态。

| 验收 | 预期 |
|---|---|
| 手机说“这次走高速”，车机接同一行程，再新建一趟 | 同一趟走高速，新任务仍用原默认。长期记录无写入 |
| 用户明确改默认，服务端落盘失败 | 当前指令仍可执行，UI 不说已保存，下次保留旧默认 |
| 偏好在手机被删除，座舱仍缓存老值 | 重连按版本与删除标记失效，缓存不能把旧偏好重新写回 |
| 外部检索不可用，同一行程状态可读 | 按任务版本继续。新行程不凭猜测声称读到了长期偏好 |

建议验收值：同任务跨端覆盖一致率 **≥99.5%**，明确确认的长期偏好在新会话的正确使用率 **≥99%**，一次性例外误写默认与删除后错误召回在回归中均为 **0**。在线双端偏好更新到可读取 **P95 ≤2 秒**，单独统计旧版本读取和存储不可用。

## 最近 24 小时默认分支更新

北京时间 **2026-12-05 09:41:34 至 2026-12-06 09:41:34**。以默认分支 HEAD 和提交时间核对，以下为精选。

**OpenAI Codex `main`** HEAD `ae5fc446f809fca463a3dad1eb4981f42117474f`，窗口内 23 条。

- **需提问时按需加载 `request_user_input`。** 可经 Code Mode 或原生搜索发现时延后暴露，保留旧调用名兼容。抽取记忆时兼容新旧问答调用，测试覆盖发现、问答往返和保留答案。直接相关，会影响哪些用户确认仍可被记忆流水线读到。[提交 #65952](https://github.com/openai/codex/commit/ae5fc446f809fca463a3dad1eb4981f42117474f)
- **环境详情按需读取。** 可开启 `defer_environment_context`，提示词先给环境 ID，详情改经工具按需读取。开关默认关。测试覆盖 Code Mode 与远端就绪。与本期相邻，减少短期提示负载。[提交 #65950](https://github.com/openai/codex/commit/645597510c0bb1b8190dcc04c8b1913ee3a3544d)
- **批准的子 Agent 并发上限可保存为默认值。** 新增只在用户配置可用时出现的保存选项。写入失败仍保留本会话的变更，并反馈失败。回归覆盖 CLI 覆盖优先级与写失败。与本期相邻，是设置作用域，而非对话记忆。[提交 #65907](https://github.com/openai/codex/commit/71017f8ce3f93f16c04a72a6bfdb7dcccb43825a)

**DeepSeek Harness `master`** HEAD `da0d9842537f4ce472691d53ad9467eaa5a0b0a8`，已核对以下 3 项。

- **导入旧对话时使用常规会话生命周期。** 每条导入对话使用短生命周期 Agent，经挂载的后端保存、发布，标题缓存由创建通知更新，日志带种子结束边界。测试覆盖工厂失败后继续导入，并检查标题与持久化。与本期相邻，影响旧会话作为可检索资料的可靠性。[提交 #9899](https://github.com/deepseek-ai/deepseek-harness/commit/c9d3878f63e3a375c09c4f423820e1d5ebb0ed6f)
- **已附着的子 Agent 会话可以读取和提交消息反馈。** 服务按 wire ID 查 live Session，绕开只适用于普通 Agent 的查找路径。测试覆盖正常反馈和停止后子 Agent 的边界。与长期记忆无直接关系。[反馈修复](https://github.com/deepseek-ai/deepseek-harness/commit/c5c376ee036dc2b10a25bf29213a3124466d0823)
- **合入 `0.2.3-alpha.4` 版本号。** HEAD 合并了包版本更新。这证明源码树的版本号变化，未核验具体 npm、桌面制品是否已向用户发布。[提交 #9900](https://github.com/deepseek-ai/deepseek-harness/commit/da0d9842537f4ce472691d53ad9467eaa5a0b0a8)

主课和动态均基于上述默认分支源码。测试结论来自仓库断言与提交差异，未在本地执行。
