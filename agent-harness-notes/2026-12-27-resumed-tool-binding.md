# 每日 Agent 源码课 33｜会话恢复后，工具怎样重新可用？

2026-12-27（北京时间）

用户手机上打开了一个周末行程草稿，稍后在座舱说“接着把草稿里的停车点查一下”。会话和上次结果都恢复了，但这次负责处理查询的应用连接已经换了。系统应在发送提示前确定工具是否接得上，否则用户会看到任务已开始，等到模型尝试查询才发现执行入口缺失。

**结论**：恢复历史、恢复工具定义、恢复工具执行入口是三个动作。Codex 的 TypeScript SDK 在恢复线程时为当前连接申领动态工具，按返回的可用注册结果决定是否发提示。DeepSeek Harness 的 Web Host 按保存的 preset ID 重新组装 Agent，工具来自当前宿主挂载和作用域。这两条路径分别回答“当前连接能接这个回调吗”和“当前 Host 给这个 Agent 装了什么能力”。

源码快照：[Codex main](https://github.com/openai/codex/commit/fbf7d781f43bb9753df3ea7713efb1c5b10f6741) · [DeepSeek Harness master](https://github.com/deepseek-ai/deepseek-harness/commit/a27af8b2726eccfcbdbffc1c79b5100248bb81bc)。核对的是恢复后的执行绑定，区别于工具首次发现、授权审批和旧会话读回。测试为静态阅读。

## Codex｜连接申领，发提示前校验

1. `resumeThreadParams` 把本轮动态工具名放进 `thread/resume.dynamicToolRegistrations`。`checkResolvedTools` 在 SDK 手上已有定义时校验已知目录。工具实现仍随当轮应用回调传入。[注册请求](https://github.com/openai/codex/blob/fbf7d781f43bb9753df3ea7713efb1c5b10f6741/sdk/typescript/src/appServer.ts#L407-L423)
2. `sendTurn` 检查返回的注册结果。工具名、无命名空间以及在本线程可用必须同时满足；有明确结果但缺少注册时拒绝发提示。复用连接缺注册时，先在同一个 App Server 连接重新注册，避免丢掉其中仍运行的命令和工具状态。重注册回包还必须确认同一线程并携带注册数组。[发送前校验与复用连接](https://github.com/openai/codex/blob/fbf7d781f43bb9753df3ea7713efb1c5b10f6741/sdk/typescript/src/appServer.ts#L649-L700) · [处理恢复回包](https://github.com/openai/codex/blob/fbf7d781f43bb9753df3ea7713efb1c5b10f6741/sdk/typescript/src/appServer.ts#L764-L777)
3. 测试覆盖缺注册、同名异命名空间、不可用时不发提示，也覆盖取消后没有收到注册回复时放弃 writer。旧服务端省略注册数组时保留兼容，这一路径的显式确认能力有版本边界。[拒发提示测试](https://github.com/openai/codex/blob/fbf7d781f43bb9753df3ea7713efb1c5b10f6741/sdk/typescript/tests/appServer.test.ts#L2199-L2230) · [取消测试](https://github.com/openai/codex/blob/fbf7d781f43bb9753df3ea7713efb1c5b10f6741/sdk/typescript/tests/appServer.test.ts#L2280-L2310)

## DeepSeek Harness｜恢复保存的 preset，由 Host 挂载工具

1. Web Host 的 `resumeObserved` 从会话投影取当前保存的 preset ID，交给 `composeAgent`，并将 setup 回调带入 `ctx.agents.resume`。有 preset 服务时，setup 安装模型选择并挂载 preset；无该服务时走只安装模型选择的分支。[组装](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/api/session-controller/src/agent.ts#L258-L275) · [恢复](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/api/session-controller/src/agent.ts#L300-L319) · [读取投影](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/api/session-controller/src/agent.ts#L485-L494)
2. `AgentPresetRegistry.mount` 绑定同一 ID 的当前可用修订。已命名但找不到的 preset 返回 `agent-preset/not-found`，失败的修订在挂载阶段返回 `agent-preset/invalid`。以 native 工具根为例，`apply` 安装实时注册表，可对 `get` 和 `getAll` 同时按工具名过滤。因此恢复 preset 只确认组装；能否执行某个工具还取决于该 Host 的实际注册与作用域。[解析](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/preset/agent-preset-registry/src/index.ts#L248-L255) · [修订校验](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/preset/agent-preset-registry/src/index.ts#L276-L289) · [挂载](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/preset/agent-preset-registry/src/index.ts#L320-L334) · [工具根](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/core/tool-registry-native/src/index.ts#L25-L43)
3. 同时查阅了 SDK server 的恢复入口，它也在 setup 读取并挂载已存 preset。所核对的 Web Host、SDK server 和 native registry 路径，证据支持宿主组装；未在这些路径核对到等价的逐连接逐工具注册回执。[SDK 恢复](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/sdk/server/src/server.ts#L749-L764)

Codex 的注册回执能在这轮尚未启动时发现回调不可用，代价是恢复或重注册的往返。DeepSeek 的 preset 恢复集中管理宿主能力，便于会话保留配置身份；同一 ID 可关联更新后的修订，所以产品还得定义何时验证任务依赖的关键工具。工具可用与停车查询成功也分别需要证据。

## PRD｜恢复历史后，对必要工具做当次能力检查

用户从座舱点“继续查停车点”时，先展示已恢复的草稿，并按当前账号、会话、执行端和工具契约检查只读停车查询能力。通过后才投递执行，并显示“正在查停车点”。旧连接断开且新端尚未接管时显示“已恢复行程草稿，停车查询暂不可用”。只有查询返回并把有效结果写回原任务后才显示“停车点已查到”。

验收：手机进程退出，车端已读到历史，但停车工具未注册、同名工具契约不兼容，或接管回包延迟。此前不得发送依赖工具的执行请求。旧端迟到回复不能覆盖新端状态；必要能力恢复后，同一续跑 ID 只启动一次。建议目标：联网恢复时，从历史可见到能力就绪或阻塞提示 P95 ≤ 1.5 秒；1 万次断连、拒绝、乱序回放中，无可用处理方却启动、误接旧端、重复续跑和完成误报均为 0。

## 最近 24 小时默认分支更新

北京时间 2026-12-26 09:46:13 至 2026-12-27 09:46:13，按默认分支可达提交的提交者时间核对，含合并与子提交。

**Codex main，23 条，精选 4 条**

- TypeScript SDK 恢复线程时重新注册动态工具，显式没有可用注册时拒发提示。测试覆盖缺注册、同名异命名空间和取消。直接影响本课。[#71013](https://github.com/openai/codex/commit/fbf7d781f43bb9753df3ea7713efb1c5b10f6741)
- TypeScript SDK 跨轮保留 App Server 工具状态。Code Mode、MCP 等进程内能力可继续使用；旧 cell 请求仅在同一服务且两轮都启用工具时才可交给当轮回调。直接影响本课。[#70987](https://github.com/openai/codex/commit/6fbe3c6bbe3a83d69f65a4f026701c356d375f2b)
- TypeScript SDK 保留机器可读轮失败类型，调用方可以辨别鉴权与额度失败，测试覆盖重试和最终错误归因。影响客户端反馈，注册逻辑独立。[#71012](https://github.com/openai/codex/commit/e31ce599c23412ceedb33021bb6ec82a068f074e)
- Python SDK 迟订阅时可从完成摘要补回漏掉的非空最终答案，测试覆盖同步和异步及中断。本课讨论工具绑定，该改动影响结果读取。[#71000](https://github.com/openai/codex/commit/42a3343b359ec440e9d1bbb1e907d208ace331c0)

窗口内另发布 [alpha.23](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23) 和 [alpha.24](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.24)，均为预发布。上列 SDK 行为按默认分支源码判断，旧 App Server 有兼容分支。

**DeepSeek Harness master，47 条，精选 3 条**

- 工作区文件操作以显式 hostId 匹配执行主机。长会话里本地与远程预览、搜索、下载可隔离，E2E 还覆盖拒绝访客。与本课同样强调执行端归属，作用于工作区文件路径。[#10893](https://github.com/deepseek-ai/deepseek-harness/commit/9b5c1a353d525648e71baea4492c813a1b51f9f6)
- 长对话 Web 界面缩小输入、焦点和侧栏触发的样式重算范围。焦点样式、滚动条等有测试。与本课无直接关系。[#11249](https://github.com/deepseek-ai/deepseek-harness/commit/aea4633933c8dbe57e6f1dec92d368e28f117ce4)
- 压缩摘要请求仅在与近期请求同路由时沿用 reasoningEffort，包含摘要测试。影响摘要请求配置，与工具恢复无直接关系。[#11223](https://github.com/deepseek-ai/deepseek-harness/commit/55a4385e0d159e16a8f49ad71c7b946029ebe1cc)

窗口内 Releases 发布 [alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-alpha.2)、[alpha.3](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-alpha.3) 和 [0.4.0-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-rc.1)，均为预发布。RC 为系列汇总，发布说明与窗口内单项合入分开核对。
