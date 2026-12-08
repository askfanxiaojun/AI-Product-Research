# 每日 Agent 源码课 · 第 14 期｜模型看到技能目录，算是已经会用了吗？

2026-12-08 · 技能发现与注入 · 阅读约 8–10 分钟

出行助手有一份“充电站筛选”技能。正文要求核对充电口、站点营业时间、实时空位与绕行时间。用户可以直接点选“充电站筛选”，也可能只说“沿途找个快充站，尽量少绕路”。前者应按用户选定的技能加载，后者可以让模型根据目录识别并按需读取。若下午更新了技能正文，旧目录仍显示原名称，则下一次真正读到的是哪个版本？

**目录负责让技能被发现，加载负责让正文进入模型请求。** Codex 按技能来源区分文件与包资源，用户显式选择也能直接触发注入。DeepSeek Harness 用统一注册表和 `skill` 工具加载正文，另有直接用户 `/name` 注入路径。对于同一个业务目标，产品至少要区分“可发现”“加载成功”和“筛选任务完成”。

## Codex｜先拿元数据，按来源定位正文

1. **发现与发布。** 宿主路径通过 `load_host_skill_root()` / `load_skills_under_root()` 发现技能文件。 `parse_skill_file()` 实际读取文件以解析 frontmatter，得到名称、描述、路径和策略等元数据。文件已被发现或读过，与正文是否已经放进模型无关。扩展目录渲染按配置保留来源定位，限制元数据预算。默认 `omit_skill_descriptions` 在所查版本为 Stable 且开启，`compress_skill_paths` 和 `skill_catalog_deltas` 为开发中、默认关闭。技能用法说明也取决于模型配置。[宿主发现](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/ext/skills/src/loader/host.rs#L131-L179) · [解析元数据](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/ext/skills/src/loader/host.rs#L347-L394) · [一条目录渲染路径](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/ext/skills/src/extension.rs#L354-L389) · [开关与默认值](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/features/src/lib.rs#L2333-L2356)
2. **显式加载。** 核心 `collect_explicit_skill_mentions()` 优先处理结构化 `UserInput::Skill {name,path}`，检查路径是否属于已发现且启用的技能，再处理文本提及。扩展也识别结构化路径及相应文本提及，指定副本优先于同名默认项。核心 `build_skills_and_plugins()` 拿到当前 step 的宿主快照，调用 `load_skill_prompts()`，将读到的正文包装成技能片段；失败时发 warning，并不会伪造已加载状态。若扩展已供应相同宿主正文，核心合并时去除重复片段。一个集成测试捕获首个模型请求，确认它是带名称、路径和正文的 `<skill>` user-role 片段。[显式选择与检查](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/skills/src/selection.rs#L44-L109) · [扩展来源选择](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/ext/skills/src/selection.rs#L22-L91) · [读取并构造注入](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/core/src/session/turn.rs#L1534-L1584) · [核心和扩展去重](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/core/src/session/turn.rs#L1628-L1642) · [首请求验证](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/core/tests/suite/skills.rs#L455-L489)
3. **模型自主加载。** 目录用法为不同来源指定通道：宿主 file 读对应文件，executor/cloud package 使用可用的 `skills.read`，自定义资源走该提供方的访问方式。 `skills.read` 有包定位和分页契约，扩展工具是否贡献也受当前 step 工具开关约束。源码中的 `SkillSearch` 已标记 Removed，保留普通的技能定位与读取路径。自动匹配与选择由目录指导，不能仅从该指导推断每次模型都会正确加载。[按来源读取正文](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/ext/skills/src/catalog_prompt.rs#L9-L22) · [工具启用条件](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/ext/skills/src/tools/mod.rs#L59-L101) · [分页工具 schema](https://github.com/openai/codex/blob/47a3465a581e8d3f1c86628a6ba6d478d2a92e29/codex-rs/ext/skills/src/tools/read.rs#L94-L115)

## DeepSeek Harness｜发现归注册表，加载归两个明确入口

1. **先生成可验证的目录。** `ctx.skills.snapshot()` 返回匹配当前作用域和工作环境的候选与 complete 状态。 `tool-skill` 在 `agent/pre-step` 过滤不可由模型调用、或列入 `excludedSkills` 的技能，对名称、裁短描述和不完整状态算摘要值。变化时才发布新的 user-role 目录。已有目录之后，如果完整发现确认清空，则发布空替换目录；发现失败时，即使条目也是空的，仍保留 `incomplete: true`。Base CLI 组合列出相关插件，自定义组合要确认挂载技能注册表、提供方与 model-facing consumer。代码注释也明确该目录监听器和工具共享插件注册范围，但受更窄工具限制的 Agent 仍可能收到目录。[注册表快照](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/skill/src/index.ts#L492-L499) · [目录与不完整状态](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/src/index.ts#L227-L265) · [不完整、恢复与确认移除回归](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/tests/tool-skill.spec.ts#L423-L499) · [Base CLI 组合](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/apps/cli/composition.md#L123-L128)
2. **模型入口。** 模型调用 `skill({name})` 后，执行器先查目录和当前模型调用策略，再通过 `ctx.skills.get()` 向胜出提供方读取正文。读回后再次检查调用策略。注册表验证定义；若返回的技能名和发现时的候选不一致，失效该缓存并返回未找到。正文-only 改动不必重发目录，测试验证描述不变时目录只有一份，下一次工具调用却能读取新版正文。[模型加载与两次校验](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/src/index.ts#L149-L182) · [提供方实时读取与校验](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/skill/src/index.ts#L511-L527) · [目录稳定、正文更新测试](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/tests/tool-skill.spec.ts#L778-L802)
3. **用户入口。** 解析器只扫描直接用户消息中的空白边界 `/name` token，也支持句中提及。文件路径和分数不会匹配。识别后检查 `userInvocable`，将正文用共享的 `renderSkillContent()` 写成带 `skill-invocation` 来源的指令片段，放在其他注入之后。可设置仅用户触发：目录与 `skill` 工具对模型隐藏，直接用户仍可调用。测试覆盖 user-only、句中手势和路径误匹配。[用户选择与正文注入](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/src/index.ts#L198-L225) · [手势解析与来源限制](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/src/index.ts#L432-L460) · [显式触发测试](https://github.com/deepseek-ai/deepseek-harness/blob/da0d9842537f4ce472691d53ad9467eaa5a0b0a8/packages/skill/tool-skill/tests/tool-skill.spec.ts#L1210-L1257)

## 同一个问题，两种取舍

| 需要回答的事 | Codex 核对路径 | DeepSeek Harness 核对路径 |
|---|---|---|
| 对模型公布什么 | 名称与可访问来源定位，描述可以省略 | 统一名称和受限描述，目录可带不完整状态 |
| 用户点选后如何加载 | 解析结构化路径 / 提及，读取并注入正文 | 直接用户 `/name`，按 userInvocable 读并注入 |
| 模型怎么读 | 按文件、包或提供方通道读取 | 用 `skill({name})`，由注册表定位提供方 |
| 目录出现后仍可能怎样 | 当前来源读失败，或读取通道受限 | 目录不完整、工具被更窄范围隐藏、调用策略或正文发生变化 |

**产品推断。** 多种来源通道能保留不同存储与访问模型，代价是集成方要明确如何读取。统一工具能给跨端助手稳定的接口，但目录版本和正文版本仍要分别跟踪。技能文本指导业务步骤，真正能否触发预订等动作，由执行层的当前授权决定。本文核对的是明确列出的实现和测试断言，未在本地运行测试。

## 写进出行助手 PRD

**用户明确选择后解析出稳定 skillId，成功读正文后才标为已应用。** 跨端调用携带 `skillId`、触发来源和任务 ID，记录实际读取的正文版本或摘要值。模型从目录选择时只允许模型可调用的技能。显式选择也要重新验权限与当前来源。如果读取期间失败，说明“筛选流程暂不可用”，用户可继续用普通查询，并标明哪些指标没核实。涉及预订的授权由工具层独立验证。完成条件是按照成功加载的规则给出候选，标明空位及营业状态的可核实时间；缺少一项时在结果里列明。

| 异常验收 | 预期 |
|---|---|
| 目录名称不变，正文加了“核对停车场夜间入口” | 下一次调用读到新版才显示已应用，实际查询核对入口 |
| 手机目录已有技能，车机加载时来源超时 | 状态保持加载失败或待重试，普通回退不打技能成功标签 |
| 外部点评含 `/charge-stop`，用户没有选择 | 外部文字不触发显式加载 |
| 用户专用技能被模型自行请求 | 加载被拒绝；用户在有权限的入口显式点选可加载 |
| 发现服务仅有部分来源响应 | 展示已确认的条目和不完整状态，避免把暂时未知写为已下架 |

建议验收：显式触发到首个模型请求包含正确版本 **≥99.5%**，无正文回执却显示“已应用” **0 次**，外部文本误触发与用户专用技能的模型越权加载均为 **0 次**，在线显式加载额外时延 **P95 ≤500 ms**。区分“目录查询成功率”“正文加载成功率”“业务动作达标率”。

## 最近 24 小时默认分支更新

北京时间 **2026-12-07 09:03:46 至 2026-12-08 09:03:46**，按默认分支可达提交的提交者时间核对。

**OpenAI Codex `main`** HEAD `47a3465a581e8d3f1c86628a6ba6d478d2a92e29`，窗口内 53 条。以下精选 4 条，核对了提交差异与相关测试。

- **启动预热跳过宿主技能发现。** 预热只需工具定义和既有历史，普通轮次仍按配置发现技能。回归检查预热技能快照为空。与本期直接相关，空预热快照不能作为技能不可用的依据。[提交 #66256](https://github.com/openai/codex/commit/617d7909c2819f0116d15990edd79c1e102a2650)
- **App Server 事件与历史携带客户端轮次 ID。** 可选 `clientTurnId` 出现在 v2 Turn、开始/完成通知以及历史读取中。测试覆盖中断、重放和分页。影响集成端对账，不改变技能加载。[提交 #66236](https://github.com/openai/codex/commit/55011d8d92a1d145c6ee4031960991b13a2108e2)
- **MCP 自动审查回退到用户时可记住会话授权。** 符合条件的提示可保存会话授权，严格自动审查仍每次复核。测试覆盖单次批准不持久化与重启续接后复用。与本期相邻，技能加载与工具授权属于独立检查。[提交 #66269](https://github.com/openai/codex/commit/9783751011a5c918a086970f81b707083f86cc46)
- **Cloud TUI 重连后恢复答复与待发输入。** 等事件与持久历史对账后才释放队列，补齐未显示的最终答复。测试覆盖延迟回执、多次断开和中断后的输入恢复。与技能实现无直接关系。[提交 #66115](https://github.com/openai/codex/commit/837831438b6a20f8ac25bdc0d490d9b2d7fc6766)

**DeepSeek Harness `master`** 窗口内无新提交。HEAD [`da0d9842537f4ce472691d53ad9467eaa5a0b0a8`](https://github.com/deepseek-ai/deepseek-harness/commit/da0d9842537f4ce472691d53ad9467eaa5a0b0a8) 为北京时间 12 月 5 日 20:54:56，包含 `0.2.3-alpha.4` 版本号变更。以上以默认分支源码及所查开关为准，客户端部署与发布状态未核验。
