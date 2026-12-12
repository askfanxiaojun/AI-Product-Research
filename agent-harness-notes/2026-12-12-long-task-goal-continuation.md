# 每日 Agent 源码课 · 第 18 期｜长任务的任务状态与跨轮延续

北京时间 2026 年 12 月 12 日

## 一句话已经回完，明早的通勤简报还没做完

你在手机上说：「准备明早上车要听的通勤简报。先查日历和路线。停车入口查不到就告诉我缺哪一项，先别下单。」第一轮查到了出发时间和一段绕行路况，模型答「找到一条备选路线」。这句话有用，但简报还缺停车入口。上车时，应继续展示未完成的目标和已有证据。仅仅看到模型回复结束，不应播报「已准备好」。

**核心结论。** 长任务有三个独立判断：目标还在不在、系统此刻能否自动启动下一轮、产物是否满足完成条件。Codex 的 Goals 扩展用持久线程目标与 token 预算驱动空闲续跑。DeepSeek 把会话事件里的目标和进程内续跑许可拆开，再用轮数控制自动运行。二者都允许显式完成或阻塞目标，业务产物的验收仍由应用定义。

快照：[Codex main `90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b`](https://github.com/openai/codex/commit/90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b) · [DeepSeek Harness master `741a7ae1a55f760398cf93ae3fd9dbd97cb07e90`](https://github.com/deepseek-ai/deepseek-harness/commit/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90)。

## Codex｜持久目标通过空闲钩子续跑

1. **存目标。** 线程 Goals 由独立的状态存储承载。目标的状态随使用量更新，`account_thread_goal_usage` 在 SQL 中累加 token，适用的活跃目标达到配置预算后转 `budget_limited`。此处的停止条件约束继续执行，不能解读为供应商计费的精确硬上限。[goals.rs L501–575](https://github.com/openai/codex/blob/90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b/codex-rs/state/src/runtime/goals.rs#L501-L575)
2. **旧轮结束到新轮启动。** `on_turn_stop` 先处理反复失败或空响应，再结算使用量。在 `on_thread_idle`，扩展调用 `continue_if_idle`。后者持有目标状态许可，检查持久化的续跑延迟标记、活线程及 `Active` 状态，再调用 `start_goal_turn_if_idle`，并标记该轮触发来源为 `goal`。恢复线程时 `restore_after_resume` 会重新读活跃目标供运行时记账。恢复目标可见性以后，自动续跑仍取决于空闲准入及配置。[extension.rs L171–208](https://github.com/openai/codex/blob/90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b/codex-rs/ext/goal/src/extension.rs#L171-L208) · [L320–383](https://github.com/openai/codex/blob/90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b/codex-rs/ext/goal/src/extension.rs#L320-L383) · [runtime.rs L491–594](https://github.com/openai/codex/blob/90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b/codex-rs/ext/goal/src/runtime.rs#L491-L594)
3. **退出。** `handle_update` 允许模型侧工具提交完成、阻塞或按用户请求暂停。用户或系统控制恢复、预算受限等状态。测试显示目标到达预算状态后，当前轮仍可能继续累加到结算边界，因此产品 UI 要区分「预算达到」和「当前执行已经静止」。[tool.rs L285–329](https://github.com/openai/codex/blob/90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b/codex-rs/ext/goal/src/tool.rs#L285-L329) · [预算测试 L629–700](https://github.com/openai/codex/blob/90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b/codex-rs/ext/goal/tests/goal_extension_backend.rs#L629-L700)

**开关边界。** `goals` 在功能定义中为 Stable、默认 true。默认分支同时存在新的 TUI persistent mode 路径。符合条件的新 TUI 会话可能覆盖关闭 Goals 工具，恢复和 fork 保留原设置。本课对照的是 Goals 扩展，不能从输入 `/goal` 直接判断实际执行路径。[feature 定义 L2565–2576](https://github.com/openai/codex/blob/90404dfbbcb0f7e4f277a34cf47c63aa71b6f60b/codex-rs/features/src/lib.rs#L2565-L2576) · [新 TUI 会话路由](https://github.com/openai/codex/commit/eddf6d54f2ba8a7599ceab8b80fbfef077a5dcb6)

## DeepSeek Harness｜显式续跑许可与持久目标分离

1. **存目标与进度。** `foldGoal` 把 `goal/change` 和已录入会话的 goal 来源消息折叠为快照。只有同一目标 ID、当前 revision、恰好下一轮、且没有越过上限的消息才能增加 `roundsStarted`。持久投影里特意不保存运行时 activation。[fold.ts L315–350](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/goal/goal/src/fold.ts#L315-L350)
2. **准入下一轮。** 组合挂载 `dsh-goal`、`dsh-tool-goal` 与 `dsh-goal-round-driver` 时，driver 要求 Agent 空闲、目标 phase 为 active、activation 为 armed、队列没有竞争输入。它先等待需要的持久化检查点；挂载了 subagents 时还等待进行中的子树工作，然后预约至多一个带目标 ID、revision、轮号和消息 ID 的轮次。入模前 `validReservation` 再核验当前版本、许可与预约，失效的提交不耗轮次。[driver L100–219](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/goal/goal-round-driver/src/index.ts#L100-L219) · [准入核验 L371–409](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/goal/goal-round-driver/src/index.ts#L371-L409) · [插件组合 L28–57](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/goal/goal-round-driver/README.md#L28-L57)
3. **退出和恢复。** 达到轮数上限时记录 `round-limit` 并阻塞，默认轮数上限为 256，可配置。完成由 `update_goal` 的 `complete` 分支写入。会话恢复、fork 或为既有 Agent 挂载 driver 后，持久 active 目标不会自动获得 armed 权限。测试证明两轮预算恰好提交两轮，另一个测试证明在既有 Agent 上挂载 driver 时先发 0 次模型请求，显式 resume 才发起工作。[默认预算 L32–48](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/goal/goal/README.md#L32-L48) · [完成工具 L299–324](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/goal/tool-goal/src/index.ts#L299-L324) · [测试 L202–248](https://github.com/deepseek-ai/deepseek-harness/blob/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90/packages/goal/goal-round-driver/tests/goal-round-driver.spec.ts#L202-L248)

## 取舍

| 同一个通勤简报 | Codex Goals 扩展 | DeepSeek 本地 goal driver |
| --- | --- | --- |
| 第一轮说完，停车入口仍缺 | 目标仍 Active，空闲且通过准入时发下一轮 | 同时要求 active 和 armed，还要通过检查点及预约校验 |
| 到预算 | 达到 token 预算转 budget_limited；当前轮可继续结算 | 已准入轮数达上限，写 round-limit；排队或过期预约不计入 |
| 进程或会话恢复 | 从持久线程目标恢复运行时状态，后续空闲准入继续检查 | 从事件恢复目标与轮数，自动运行许可仍需显式恢复 |

**推断。** token 预算更接近资源消耗；轮数更容易向用户解释，也需要另外约束单轮耗时或成本。把恢复阅读和恢复执行分开，适合手机与座舱切换。两边证据均为所列源码和测试断言，未本地运行测试。

## PRD｜手机和座舱共享同一个任务，分开显示进度与续跑权限

触发：用户明确要求准备简报时创建 `goal_id` 与版本，保存执行策略、预算、已核验结果和缺项。第一轮只打开只读日历和路线能力。跨端打开任务时显示已有结果；是否继续由同一个执行服务按账号、版本和所有权决定，避免手机和车机分别提交续跑轮。默认恢复界面先展示结果，只有原授权仍有效且符合产品策略时才自动继续。

完成：已核验出发时间、路线和停车入口，加上至少一个能播报的简报产物，才显示「已准备好」。停车入口尚缺时展示可用路线；若用量或时间到上限，标为「有部分结果，停车入口待确认」，保存可读的原因和「继续核实」入口。

验收：模拟第一轮成功写入路况，随后进程退出。用户先在车机打开简报，再在手机点击继续。断言车机只展示已核验部分，不发出预订或播报成功；只有执行服务接受显式继续后，才开始一个新轮。并发双击时同一目标版本只允许一个续跑轮。若目标已经耗尽预算，应保留已有产物，待补充预算后继续。若第二轮仍缺入口，也不允许用自然语言「已经查好了」替代结构化证据。

建议指标：每个故障场景注入 1,000 次，误报完成率、同版本重复续跑率和越权写入次数均为 0；在网络和服务正常的在线环境中，显式继续到两个端的任务卡均显示运行中，P95 ≤ 2 秒。

## 最近 24 小时默认分支更新

北京时间 **2026-12-11 09:18:18 至 2026-12-12 09:18:18**。按默认分支提交时间查询，包含可达的合并及普通提交。Codex 64 个，DeepSeek Harness 52 个，以下逐仓精选。

- **Codex · 符合条件的新 TUI 会话改用 persistent mode**。目标 provider 的模型目录支持 persistent mode 且会话符合启动条件时，新会话覆盖关闭 Goals 工具。恢复和 fork 保留原设置，既有目标仍可查看。测试覆盖启动覆盖、替代 provider 和有效特性查询失败。直接影响本期机制在界面能否使用。 [eddf6d5](https://github.com/openai/codex/commit/eddf6d54f2ba8a7599ceab8b80fbfef077a5dcb6)
- **Codex · `/goal` 根据模型能力启用 persistent mode**。可用时 `/goal` 开启模式，必要时弹出模型选择器；`/goal <目标>` 可以按普通提示发送。不可用且 Goals 已开启时，仍可创建旧式目标。测试覆盖排队、粘贴和历史召回。直接影响用户入口。 [77d7d20](https://github.com/openai/codex/commit/77d7d2041b3a1b03131ae6e78a5096ff11dc1691)
- **Codex · 客户端恢复运行中线程时补发未结束条目**。`thread/resume` 后先补齐当前轮缺失的 item 开始通知，再发实时事件，包含累计文本或最近 20,000 字符命令输出。测试覆盖顺序、截断和 MCP 中途恢复。影响重连进度展示。 [1e1d715](https://github.com/openai/codex/commit/1e1d715641cf0f54eb2b7cc6402b5e4d6fc9027f)
- **DeepSeek · 从侧聊分出主会话时明确撤回侧聊指导**。历史中的侧聊只读提醒曾可能让模型误以为主会话仍是侧聊。分支后新增清楚的撤回说明，测试包含退出和重新进入侧聊。影响分支中的上下文解释，与目标续跑独立。 [7298f91](https://github.com/deepseek-ai/deepseek-harness/commit/7298f9107e821121b0fb409beac5f6aec3f1c946)
- **DeepSeek · Computer Use 新增窗口边框和虚拟指针**。桌面用户能更清楚地看到 Agent 正对哪个窗口操作。实现区分请求提交与原生校验后即将执行，测试覆盖准备事件顺序和插件卸载。属于桌面执行可见性，与目标调度独立。 [630c5a4](https://github.com/deepseek-ai/deepseek-harness/commit/630c5a48127302ceaa1b58fad7b3bbaf09cefbaa)
- **DeepSeek · 合入 0.3.0-alpha.1 发布准备**。默认分支的版本提交与 GitHub 预发布分开核对。版本合入本身不证明每项能力在所有安装环境启用。 [741a7ae](https://github.com/deepseek-ai/deepseek-harness/commit/741a7ae1a55f760398cf93ae3fd9dbd97cb07e90)

上面是源码合入。Codex 窗口内另有 [rust-v0.177.3 稳定版](https://github.com/openai/codex/releases/tag/rust-v0.177.3) 和 [rust-v0.178.0-alpha.3 预发布](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.3)；DeepSeek 发布了 [dsh-v0.3.0-alpha.1 预发布](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-alpha.1)。未逐项核验精选提交与安装包的包含关系。
