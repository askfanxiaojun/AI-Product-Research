# 每日 Agent 源码课 30｜续跑时，工具到底在哪个环境执行？

2026-12-24（北京时间）

手机助手接到任务：“把家庭共享盘里的周末行程更新成周六上午出发。”上车后，座舱恢复任务，缓存里也有一份同名行程。与此同时，家庭共享盘的挂载位置可能变了。系统必须认得业务目标，还要确定本次调用允许使用哪份资源。否则，工具写入成功、用户看到完成，真正的共享行程却没变。

**结论**：Codex 用发起工具调用的 step 解析模型看到的环境名称，再检查对应执行器能否使用。DeepSeek Harness 用持久会话跟随已保存环境，轮开始时读取目录名单，每一步重新检查该名单中的目录。二者都在运行时维护环境绑定，但前者选择执行器，后者维护本机目录范围。跨端产品应保存逻辑目标身份，在执行时验证实际资源，并以目标端回执判断完成。

## 核对快照

- [OpenAI Codex main HEAD](https://github.com/openai/codex/commit/968b7400427309832ef8574308d3b51673a34d49)
- [DeepSeek Harness master HEAD](https://github.com/deepseek-ai/deepseek-harness/commit/e018ed8b99eca2bef24dcd5299146e4e9ab002c4)
- [前期归档](https://github.com/askfanxiaojun/AI-Product-Research/tree/main/agent-harness-notes)。本期关注执行位置及绑定失效，与工具授权撤回、会话恢复入口和会话分支分别讨论。测试为静态阅读。

## Codex｜按发起调用的 step 解析执行器

1. `ApplyPatchHandler::environments_for_input` 从补丁获取环境参数，通过 `StepContext::resolve_env` 和该 step 的 `environment_names` 查找。显式名称必须命中这步选中的环境，随后检查执行就绪。无名称时仅单环境可自动选中，多环境返回 `TargetRequired`，提示模型补充环境 ID。 [补丁入口](https://github.com/openai/codex/blob/968b7400427309832ef8574308d3b51673a34d49/codex-rs/core/src/tools/handlers/apply_patch.rs#L358-L379) · [StepContext](https://github.com/openai/codex/blob/968b7400427309832ef8574308d3b51673a34d49/codex-rs/core/src/session/step_context.rs#L101-L109) · [环境解析](https://github.com/openai/codex/blob/968b7400427309832ef8574308d3b51673a34d49/codex-rs/core/src/environment_selection/state/snapshot.rs#L202-L231)
2. 已解析结果成为单一执行器，handler 使用该执行器准备及运行补丁。模型可见名只用于选择，执行和授权仍用注册 ID。回归测试构造名称碰撞，验证工具及 hook 重写都在发起 step 的名称空间内解析。 [执行路径](https://github.com/openai/codex/blob/968b7400427309832ef8574308d3b51673a34d49/codex-rs/core/src/tools/handlers/apply_patch.rs#L322-L353) · [碰撞测试](https://github.com/openai/codex/blob/968b7400427309832ef8574308d3b51673a34d49/codex-rs/core/src/tools/handlers/apply_patch_tests.rs#L61-L125)
3. 恢复时，`for_session` 复用或恢复会话映射。已有短 ID 的会话继续使用短 ID；新根会话默认用注册 ID。`ModelIds::validate` 将历史 checkpoint 中的配对与会话映射核对。缺失或冲突会导致恢复失败，避免把旧简称重新分配给另一个环境。映射保留与当步是否仍选中环境分开。 [会话映射](https://github.com/openai/codex/blob/968b7400427309832ef8574308d3b51673a34d49/codex-rs/core/src/session/model_id_mapping.rs#L14-L43) · [检查点校验](https://github.com/openai/codex/blob/968b7400427309832ef8574308d3b51673a34d49/codex-rs/core/src/context/world_state/model_ids.rs#L22-L54)

## DeepSeek Harness｜会话跟随已保存环境，按轮读取目录

1. 挂载 `session-environment` 的组合中，`followedAtTurnStart` 优先读会话投影中的既有环境 ID。首次解析时通常采用所属工作区的默认环境并追加 `environment/change`。子会话另有从活跃创建者继承的路径。会话原先创建时的 `cwd` 仍来自会话头。 [会话绑定](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/session/session-environment/src/index.ts#L153-L175)
2. `agent/pre-step` 在第一步刷新保存环境的附加目录名单，后续步骤复用名单并重新检查路径。不可检查的目录视为缺失，可用目录有变化时更新会话级沙箱可写根登记，并在请求上下文中呈现目录。登记仍受沙箱策略约束。已有名单中的目录消失时，下一步撤下；配置变动带来的新目录要到下一轮才纳入。 [登记](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/session/session-environment/src/index.ts#L108-L123) · [轮次与步骤刷新](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/session/session-environment/src/index.ts#L178-L245) · [目录消失测试](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/session/session-environment/tests/plugin.spec.ts#L127-L145) · [轮中配置变更测试](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/session/session-environment/tests/plugin.spec.ts#L198-L218)
3. 环境注册表不再存该 ID，或宿主未挂载工作区注册表时，这条链不会增授附加目录。所查环境资源是宿主本机目录。这里核对了 workspace registry、session-environment 和沙箱可写根接口，不能据此推断存在跨设备执行器迁移。 [环境资源定义](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/docs/subsystems/workspace.zh.md#L21-L27) · [缺失环境与注册表测试](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/session/session-environment/tests/plugin.spec.ts#L220-L247)

一个保存的绑定解决“认得哪个环境”；执行前的检查解决“此刻能否在那儿做事”。Codex 的 step 映射能防止同名执行器被误选，代价是恢复时必须保留且验证名称空间。DeepSeek 固定本轮目录名单、逐步验证物理目录，既让配置变动有清楚的生效边界，又允许目录在同一轮内因消失而退出。二者均未在这里实现示例里的家庭共享盘跨端业务绑定。

## PRD｜共享行程不可用时，保留编辑，等待原目标

- 创建任务时将家庭共享盘和行程对象解析为服务端资源 ID，记录绑定版本和编辑草稿。设备只是入口。允许先读本地缓存做预览，写入前核对目标资源 ID、版本、可写状态，并把同一操作 ID 传给目标端。
- 车辆接续时，目标在则显示“正在更新共享行程”；目标不在则显示“共享盘暂不可写，已保留修改”，可返回手机处理；只有收到目标回执并按同一对象读回新版本后才显示“共享行程已更新”。回执丢失时先按操作 ID查询，再用同一 ID 重试。
- 验收：手机与车端存在同名资源，断开共享盘继续任务。缓存不发生写入，任务停在待恢复，恢复原资源后只写一次。如果用户把目标改为另一个共享盘，旧任务提示目标已变，待确认后才重绑。并发重试和执行中发生挂载切换时也须核验相同的对象身份与版本。
- 建议指标：跨端及断线回放 1 万例，错目标写入、重复写入、完成误报均为 0。联网续接后目标状态反馈 P95 ≤ 1 秒，目标写入成功到两端可见 P95 ≤ 2 秒。以上为产品验收目标。

## 最近 24 小时默认分支更新

北京时间 2026-12-23 09:14:01 至 2026-12-24 09:14:01。按默认分支可达提交的提交者时间统计，含合并及其子提交。以下为差异和相关测试的精选。

### Codex main · 39 条，精选 4 条

- 12-24 04:45，补丁、hook 与子代理按发起 step 解析环境名称，避免同名冲突导致误选执行器。回归测试覆盖补丁与 hook。直接影响本课。 [#70394](https://github.com/openai/codex/commit/ae869789b465aa894bfcfde1cf6b5e9c9e69b30e)
- 12-24 05:26，恢复与 fork 保留历史短环境 ID，映射缺失或冲突时拒绝恢复；测试覆盖分支保留、环境移除后重渲染及异常映射。直接影响本课。 [#70403](https://github.com/openai/codex/commit/9404aa2d9d0c371614ce18c9cf140ceb4c387918)
- 12-23 16:15，TypeScript SDK 增加实验性宿主函数工具，可为当轮提供 Node.js 回调。测试覆盖直接调用、Code Mode、取消和恢复后只取当前回调。关系到 SDK 集成，未改本课的环境映射。 [#70272](https://github.com/openai/codex/commit/52baeae2e1fde193e0f879f33ba5c5e39d385686)
- 12-24 08:35，Cloud TUI 语音启动关闭客户端管理的 handoff，由 Core 经通话侧信道发送进度及最终答案；启动测试验证参数。本课的执行器绑定未受影响。 [#70431](https://github.com/openai/codex/commit/968b7400427309832ef8574308d3b51673a34d49)

窗口内发布 [rust-v0.180.0](https://github.com/openai/codex/releases/tag/rust-v0.180.0) 稳定版与 [rust-v0.181.0-alpha.9](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.9) 等预发布。上面列的是源码合入记录，SDK 函数工具仍标为实验性。

### DeepSeek Harness master · 152 条，精选 4 项

- 12-23 16:12、16:25，工作区保存独立环境，支持多个本地目录及客户端编辑，跟随会话按轮应用。测试覆盖轮间刷新和目录不可用。直接影响本课。 [Host #9956](https://github.com/deepseek-ai/deepseek-harness/commit/92131807500db9141a836f7a9e68d98aa4995884) · [Client #10002](https://github.com/deepseek-ai/deepseek-harness/commit/2da18f0a9a47c834c9a63a256278b7a0fcfcc944)
- 12-23 14:54，空闲会话有待处理消息时，可以从主输入区继续队列。新增 `agent.wake` 与 `session/resumeQueue`，Web 端有端到端用例。影响何时继续执行，与环境绑定是不同路径。 [#10937](https://github.com/deepseek-ai/deepseek-harness/commit/76033b13236453d5f3d7d0f358e6effff68e2a33)
- 12-23 20:17，辅助模型可设共享默认值，也能在插件页按任务覆盖；E2E 覆盖标题与审查设置互不影响。改变模型偏好配置，未改工具环境选择。 [#10834](https://github.com/deepseek-ai/deepseek-harness/commit/174f2b7498df6dead7769f269a49c6bf6e1ea733)
- 12-23 20:54，模型请求按剩余上下文估算输出上限。因调低的上限截断时，压缩回归覆盖一次恢复，以及第二次截断的处理。影响长对话生成可靠性，与本课无直接关系。 [#10508](https://github.com/deepseek-ai/deepseek-harness/commit/a7d7b38af84fc0de30b4726271adbb3a4e687dd9)

窗口内发布 [dsh-v0.3.0-rc.5](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.3.0-rc.5) 和 [dsh-v0.4.0-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-alpha.1)，均为预发布。后者发布说明明确列出多目录和辅助模型配置。
