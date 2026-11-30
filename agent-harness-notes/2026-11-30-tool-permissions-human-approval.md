# 第 06 期｜用户点了“允许”，Agent 到底获准做什么？

2026-11-30 · 阅读约 8 分钟

出行助手准备把集合地点发给同行人。用户看到的是「发给小林，内容只有集合地点和时间」。如果确认之后，计划改成发送给整个群，并补上实时位置，执行层应重新判断是否可以发送。收件人、内容和敏感字段决定了这次同意的范围。

**一次确认对应一项具体动作。** 产品需要定义动作是谁发起的、会影响谁、使用哪份参数、允许复用多久，以及状态变更后要不要再确认。审批通过后，工具执行仍要校验当前权限和动作是否有效。用户最后看到的「已发送」以业务回执为准。

## Codex：先计算审批要求，再让匹配的审核方式处理

工具编排器根据工具、审批策略与文件系统约束计算 `ExecApprovalRequirement`。禁止的动作直接拒绝，需要审批的动作先构造 `ApprovalAction`，把调用 ID、工具名和审批理由等作为上下文交给会话审批，再选执行环境的沙箱并发起尝试。审批策略决定是否需要询问、谁能回答。沙箱负责限制执行时能触达的资源，两项约束分别生效。[编排入口](https://github.com/openai/codex/blob/ab95e048b26593ebcb497e748d6b799961cb39a1/codex-rs/core/src/tools/orchestrator.rs#L153-L234)

`Session::request_approval_with_user_prompt()` 先检查审批要求，再处理 PermissionRequest hook。hook 拒绝能够阻止动作。普通请求在符合配置的情况下可由 hook 放行，也可由 Guardian 或用户审查。对明确要求真人的检查点，hook 的 Allow 不能替代用户，路由会选择用户提示。如果严格自动审核或受管配置明确禁止使用用户审核，代码会拒绝这项要求人审的动作。返回批准后还会再核对要求，再检查该强制人审调用是否已取消。[策略与取消检查](https://github.com/openai/codex/blob/ab95e048b26593ebcb497e748d6b799961cb39a1/codex-rs/core/src/tools/approvals.rs#L527-L548) · [hook 与审批分流](https://github.com/openai/codex/blob/ab95e048b26593ebcb497e748d6b799961cb39a1/codex-rs/core/src/tools/approvals.rs#L565-L641) · [人审路由](https://github.com/openai/codex/blob/ab95e048b26593ebcb497e748d6b799961cb39a1/codex-rs/core/src/tools/approvals.rs#L689-L706)

在所查的普通命令路径，`with_cached_approval()` 只有相关键全部已有会话级批准时才复用。普通命令的键还与目标环境的策略指纹组合。强制人工检查点走另一分支，直接询问，并限制答复为同意、拒绝或取消。App Server 文档把这类客户端接入标为实验能力，需要初始化声明相应能力。没有可处理的客户端时，服务端拒绝命令。这段讨论聚焦命令路径，MCP 工具与网络审批有各自的规则。[命令询问与复用分支](https://github.com/openai/codex/blob/ab95e048b26593ebcb497e748d6b799961cb39a1/codex-rs/core/src/tools/approvals.rs#L805-L870) · [缓存逻辑](https://github.com/openai/codex/blob/ab95e048b26593ebcb497e748d6b799961cb39a1/codex-rs/core/src/tools/sandboxing.rs#L74-L125) · [App Server 接入条件](https://github.com/openai/codex/blob/ab95e048b26593ebcb497e748d6b799961cb39a1/codex-rs/app-server/README.md#L1-L20)

## DeepSeek Harness：预执行决定是否询问，批准一次后仍有最终否决

共享执行管线的 `ToolsPipeline.prepare()` 会先运行 `tools/pre-execute`。策略返回 `ask` 时，`serviceAsk()` 调用部署中的 ApprovalService，传入 Agent、工具名、调用 ID、理由和取消信号。该接口把 `allowed-once` 映射为允许当前调用继续。用户拒绝、取消、缺少审批服务或可用通道，会得到各自的失败状态。没有 Agent 可路由的请求也会被拒绝。在产品集成时，需从业务调用及其关联记录生成确认卡片，工具名称和一段理由不足以说明用户将授权哪些数据和对象。[审批调用与结果映射](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/tools/src/pipeline.ts#L511-L562)

在准备派发前，即使审批已经给出允许，管线仍运行全局及当前 Agent 继承的 guards。它们能进一步拒绝，管线也会在派发前再次看原始取消信号。回归测试人为让用户取消先到，让 `allowed-once` 后到，验证工具体执行次数仍为零。这一行为基于共享管线所查审批接口，另外的应用级授权或其他工具路径需按实际部署核对。[预执行与守卫](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/tools/src/pipeline.ts#L261-L303) · [守卫作用域](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/tools/src/index.ts#L529-L551) · [迟到批准测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/tools/tests/tools.spec.ts#L943-L976)

| 问题 | Codex 所查路径 | DeepSeek Harness 所查路径 |
|---|---|---|
| 什么时候向人确认？ | 编排器先计算审批要求。普通审批会按策略选审核方式，明确需要人的检查点走真人提示。 | 预执行策略返回 `ask` 时调用审批服务，通道缺失则拒绝。 |
| 同意能复用吗？ | 普通命令可用匹配审批键的会话级同意。强制人工检查点需要针对当次动作给出新答复。 | 该工具审批接口只接受 `allowed-once` 来继续当前调用。 |
| 同意后还检查什么？ | 检查审批要求及强制人审调用的取消信号，按工具配置选择实际执行沙箱。 | 检查最终 guards 与派发前取消。 |

两套机制共同说明，确认 UI 有三个独立的数据来源：**为什么要问、用户同意了什么、执行时是否仍满足约束**。高频且边界明确的动作可以考虑狭窄复用。跨人、跨端、影响范围变化明显的动作适合单次确认。源码中的会话授权键、工具调用 ID 和业务系统用来控制副作用的操作 ID 各有用途。

## 写进 PRD：行程分享确认绑定收件人和数据范围

当用户要求把行程发给他人时，先生成待发送草稿，明确渠道、收件人、集合地点和时间，以及是否包含额外位置数据。确认提交携带操作 ID，并绑定草稿版本、实际收件人、内容范围与过期时间。发送前校验版本、当前身份和渠道权限。如果内容在确认过程中改变，旧批准随旧草稿失效。用户取消则关闭待发送状态。批准后显示「正在发送」，收到可靠业务回执后才显示发送完成。

| 验收用例 | 预期结果 |
|---|---|
| 确认卡片上是单人，发送前被改成群组 | 停止发送，显示新的范围，重新请求确认。 |
| 用户在手机端取消，另一个设备随后提交旧的同意 | 调用保持取消，验证发送次数为零。 |
| 发送渠道权限在确认后被撤回 | 显示发送被阻止与实际原因，保留草稿。 |
| 无法展示确认卡片 | 任务停在草稿或明确的待确认状态。 |
| 点击确认两次，或发送回执延迟后重开会话 | 同一个操作 ID 最多对应一次有效发送，状态以服务端回执或可靠核对为准。 |

看**不必要确认率、确认耗时 P95、确认后发送成功率、旧确认拦截率**，同时统计实际发送对象和数据范围不匹配的次数。确认点击率不能单独说明交互质量，因为用户可能在不清楚动作范围的情况下点同意。

## 近 24 小时默认分支更新

北京时间 11 月 29 日 09:34 至 11 月 30 日 09:34。以下为默认分支提交精选，具体客户端版本需按分发渠道单独核对。

- **Codex #64653｜加强自动审核的网络批准回归测试。** 测试改用可观察的模拟目标，验证批准后请求到达、拒绝后没有第二次到达。与本期直接相关，重点是验证决策真的约束了外部执行。本次修改在测试层。[提交与测试](https://github.com/openai/codex/commit/ab95e048b26593ebcb497e748d6b799961cb39a1)
- **Codex #64629｜目录信任提示区分返回与退出。** 启动时按 Ctrl+C 会退出，Esc 返回 Agent Command Center。PTY 回归验证了退出及配置保持原样。与本期的关系是对话框里的返回与取消需要有明确语义，此处是启动信任提示。[提交与测试](https://github.com/openai/codex/commit/4999d8167b3c3c3204e3fd2c32779740952c5e9c)
- **Codex #64651｜会话存储支持只读元数据。** 本地存储可以读取所选记录的会话头，减少仅需元数据时解析大型历史的工作。测试覆盖缺失或陈旧的索引及损坏的历史尾部。它影响集成读取成本，与本期审批逻辑无直接关系。[提交与测试](https://github.com/openai/codex/commit/fd7f1f0346ece314bdb4ba6b3e416be42c9ad125)
- **DeepSeek Harness｜窗口内默认分支无新提交。** `master` 仍指向 11 月 28 日 19:40 合入的 `0.2.3-alpha.3` 版本变更。[当前提交](https://github.com/deepseek-ai/deepseek-harness/commit/841f76d3c51966375ebed9b25512ebce4ac02079)
