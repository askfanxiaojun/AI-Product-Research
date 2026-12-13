# 每日 Agent 源码课 · 第 19 期｜多端会话与可恢复交互

北京时间 2026 年 12 月 13 日

## 手机只看到半份路线，车机如何接着看？

你在手机上问「机场出发层现在拥堵吗？给我一个下客点和一条绕行路线。」助手正在查，手机已显示半段解释。你锁屏上车，车机打开同一会话时，服务端仍在生成。如果车机只订阅新消息，它可能从句子中间开始。如果它重新提交原问题，用户可能看到两次查询和两份答案。

**核心结论。** 跨端接入的关键是为新观察端建立一致起点，再衔接该起点之后的更新。Codex App Server 先返回线程恢复响应，再对当前轮补发缺失的未完成条目；DeepSeek Web 先交付历史窗口和可选的活跃 assistant 前缀，再从各自的边界消费增量。两边都能补当前进度，但保证范围不同。产品的「会话已接上」应独立于「路线已核实」。

默认分支和源码快照：[Codex main `dcfcefa444c1da386e6ee367998d8abe710750b3`](https://github.com/openai/codex/commit/dcfcefa444c1da386e6ee367998d8abe710750b3) · [DeepSeek Harness master `bb6cdc38265d7e445b9ae6e18ff025cc918a9b87`](https://github.com/deepseek-ai/deepseek-harness/commit/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87)。本课聚焦仍在运行的会话怎样被另一个客户端接上。第 7 期的实时与持久事件、第 9 期的进程崩溃恢复和第 18 期的长期目标续跑是邻接问题。

## Codex｜恢复响应加当前轮未完成条目

1. App Server 的 `handle_pending_thread_resume_request` 读取 `live_thread_projection` 和历史视图。恢复响应已含完整活动轮时，不另外取其未完成条目；视图缺少这些条目时，收集投影里的 `in_progress_items`。[thread_lifecycle.rs L1089–1141](https://github.com/openai/codex/blob/dcfcefa444c1da386e6ee367998d8abe710750b3/codex-rs/app-server/src/request_processors/thread_lifecycle.rs#L1089-L1141)
2. 对获得的条目集合，还会按首页已有条目 ID 排除重复、对适用的响应做脱敏，并把连接加入原线程。代码先送 `ThreadResumeResponse`，再对该连接送缺失的 `item/started`，随后另有待回复的 server request 回放路径。补发是显示当前状态，无需重新触发原调用。[快照去重与接入 L1253–1303](https://github.com/openai/codex/blob/dcfcefa444c1da386e6ee367998d8abe710750b3/codex-rs/app-server/src/request_processors/thread_lifecycle.rs#L1253-L1303) · [响应及回放 L1374–1420](https://github.com/openai/codex/blob/dcfcefa444c1da386e6ee367998d8abe710750b3/codex-rs/app-server/src/request_processors/thread_lifecycle.rs#L1374-L1420)
3. **边界。** 活跃投影只对当前轮做尽力补发，命令输出保留最近 20,000 字符。跨轮存活的命令可能晚到输出或完成通知，客户端不能要求每条完成都在这个连接上见过开始。测试确实断言未加载条目的恢复响应之后出现同一条 `msg-2` 及已生成的 `Still working`。[live_thread_projection.rs L1–21](https://github.com/openai/codex/blob/dcfcefa444c1da386e6ee367998d8abe710750b3/codex-rs/app-server-protocol/src/protocol/live_thread_projection.rs#L1-L21) · [测试 L6171–6197](https://github.com/openai/codex/blob/dcfcefa444c1da386e6ee367998d8abe710750b3/codex-rs/app-server/tests/suite/v2/thread_resume.rs#L6171-L6197)

## DeepSeek Harness｜快照与增量各有交接边界

1. `WebController.follow` 根据地址找 Session，用同一个队列接普通会话事件和可选的 assistant 流。先挂监听，再读观察快照。把历史窗口的 `cursor` 和 assistant 前缀对应的本地 `ordinal` 设为交接边界，先 yield 快照再消费队列。快照已覆盖的 assistant 帧由 ordinal 边界过滤。只有请求显式 `activate: true` 且满足代码里的 prepared、非子 Agent 等条件才另行触发 promotion。[controller.ts L26–77](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/api/session-controller/src/web/controller.ts#L26-L77) · [本地增量边界 L84–100](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/api/session-controller/src/history/assistant-stream.ts#L84-L100)
2. Host 的 `snapshot` 可给出进程内活跃 attempt 的 `attemptId`、`nextIndex` 和累计帧。客户端 `replace` 先装持久历史窗口，再还原未提交的前缀。已知 attempt 的索引跳号时，`acceptFrame` 返回 `rebaseline`，会话层安排重开 follow。普通日志的重叠序号会去掉，出现日志缺口可重新拉尾页。[Host 基线 L80–100](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/api/session-controller/src/assistant-stream.ts#L80-L100) · [客户端装载 L58–101](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/api/session-controller/src/client/sessions/assistant-stream.ts#L58-L101) · [索引校验 L129–186](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/api/session-controller/src/client/sessions/assistant-stream.ts#L129-L186) · [重建 L851–857](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/api/session-controller/src/client/sessions/session.ts#L851-L857)
3. **测试与边界。** 快照覆盖 seq 10–15，随后收到 15 和 16，最终 15、16 各保留一次；尾页停在 seq 5 却收到 seq 9 时，测试断言重新拉尾页。活跃 assistant 基线是进程内状态，并且 follow 请求需开启 `assistantStream`；证据覆盖 Web Host 与客户端路径，未据此推断所有端或冷启动都有同样的逐字恢复。[测试 L125–182](https://github.com/deepseek-ai/deepseek-harness/blob/bb6cdc38265d7e445b9ae6e18ff025cc918a9b87/packages/api/session-controller/tests/session.client.spec.ts#L125-L182)

已读源码与测试断言，未本地运行测试。两条链证明的是同一后端会话的接入语义，手机账号认证、座舱可信设备绑定以及业务操作权限仍由产品实现。

## 架构取舍

| 观察点 | Codex App Server | DeepSeek Web follow |
| --- | --- | --- |
| 新端如何建立起点 | 恢复响应提供线程与历史视图；再送缺失的当前轮条目 | 先接监听缓冲，再交付历史快照及可选 assistant 前缀 |
| 如何处理意外增量 | 客户端应允许未见开始的完成或输出，尤其对跨轮命令 | 持久 seq 缺口拉尾页；已知 attempt 索引错位重建基线 |
| 用户何时能继续读 | 当前轮累计内容尽力恢复，可能有截断 | Host 仍持有 attempt 且开启 assistantStream 时可接其前缀 |

**推断。** 条目补发适合已有 RPC 通知协议的客户端；基线加增量把交界处的去重和缺口处理做成明确契约。跨端界面可以把已提交路线与正在生成的草稿分开渲染。切换到座舱可以恢复阅读，继续导航则要依赖当前业务状态。

## PRD｜座舱先接续观察，用户动作单独提交

同账号可信座舱打开行程卡时，先用会话 ID 和当前用户授权接入同一执行实例。服务返回最近已提交内容、当前运行状态和可用的在途快照，并提供接续位置。客户端用稳定条目 ID 与版本合并，发现断档重新拉快照。观察接入请求不得隐式重发查路况指令；车机要发起导航时走独立的动作请求。

| 触发 | 状态与反馈 | 完成判定 |
| --- | --- | --- |
| 从手机切到座舱 | 显示已有路线信息，草稿标「正在更新」 | 基线装载并接上后续增量，观察接入完成 |
| 快照或增量断档 | 保留已核验信息，展示「正在同步」 | 新基线确认后继续，未核验文字不播报为结果 |
| 服务提交最终路线 | 播报经确认的下客点和绕行路线 | 同一版本最终结果有业务确认 |
| 用户选择「开始导航」 | 等待导航控制器确认 | 收到独立导航回执才显示已开始 |

**主验收。** 手机显示到一半，锁屏后车机接入。注入一条与快照重复的消息，再跳过一条后续增量。断言文本不重复、不缺首段；缺口修复期间显示旧的已核验结果；保持一次原始查询。再测 Host 失去暂态 assistant 基线时，座舱显示最后已提交的信息，不能把半截文本播报成最终路线。建议对每种故障注入 1,000 次，重复查询和未确认导航启动均为 0，最终路线文本重复或缺失率为 0%，正常网络下恢复首个可信状态 P95 ≤ 2 秒。

## 最近 24 小时默认分支更新

北京时间 **2026-12-12 09:51:10 至 2026-12-13 09:51:10**。按 GitHub 默认分支可达提交时间查询，含合并与普通提交。Codex 23 个，DeepSeek Harness 20 个。以下逐仓精选。

- **Codex · TUI 恢复线程时保留工作区根目录**。旧行为可能把局部启动参数当成完整根目录列表。现在恢复前校验 `--add-dir` 已在保存的本地工作区内，恢复后再核对。差异包含 workspace roots、terminal resume 与权限测试。直接影响接入后能在哪些目录继续。 [7903aa4](https://github.com/openai/codex/commit/7903aa4eee79f476b0f90cf94e6376af82de5313)
- **Codex · 切换到旧线程保留其已存权限**。选择器或 Agents Overview 恢复线程时清除启动权限覆盖；远程显式指定目录时，由服务器解析并比对。测试覆盖保存权限以及远程目录匹配和不匹配。直接影响恢复权限边界。 [dbe0b96](https://github.com/openai/codex/commit/dbe0b96e800fa175e71536054929dd2c3d28ff64)
- **Codex · exec resume / fork 保留管道输入**。两个入口过去可在显式 prompt 存在时漏掉 stdin。现在追加 `<stdin>`，集成测试还验证 `resume -` 仍将 stdin 当完整提示。影响恢复后的新交互，不改变历史和实时进度的拼接。 [48056df](https://github.com/openai/codex/commit/48056df0e4609ead93c7224c0a0d15f8aa107ecb)
- **DeepSeek · 移除实验性 rewind UI 插件**。这个不兼容变更移除了 `dsh-client-ui-rewind` 包和对应 Web 测试。用户影响限于启用了旧实验插件的接入。与本课的同会话 follow 恢复链独立。 [20239b9](https://github.com/deepseek-ai/deepseek-harness/commit/20239b93c4ed73183e7e99a2f1e1b41ac3359ac6)
- **DeepSeek · 会话面板恢复在侧栏打开子 Agent**。会话活动行新增动作插槽，恢复子 Agent 的侧栏入口。测试覆盖按会话目录定位和插件卸载时撤掉按钮。影响切换查看进度，未改变 follow 协议。 [0d2c7cb](https://github.com/deepseek-ai/deepseek-harness/commit/0d2c7cba36bc65db369c27a8dcd4ca02ddf3de0d)
- **DeepSeek · Windows 更新后释放 Computer Use helper**。由 Host 持有 Windows Job 句柄，最后一个持有者退出时清理共享 helper，解决旧安装目录被占用。差异包含生命周期测试和 Windows 手测记录。属于桌面更新可靠性。 [75dacaa](https://github.com/deepseek-ai/deepseek-harness/commit/75dacaaed4d1feb8d514718b48e44ff0e1c0039f)

以上为源码合入。窗口内还有 Codex [rust-v0.177.4](https://github.com/openai/codex/releases/tag/rust-v0.177.4)、[rust-v0.178.0-alpha.5](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5) 等发布，以及 DeepSeek [dsh-v0.3.0-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.1) 候选版。精选提交与安装包的包含关系未逐项核对。
