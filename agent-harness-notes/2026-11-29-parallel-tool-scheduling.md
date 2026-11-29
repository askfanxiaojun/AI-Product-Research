# 第 05 期｜工具并行了，为什么有些结果还是要等？

2026-11-29 · 阅读约 8 分钟

用户说「比较开车和坐高铁，帮我选一条能在下午三点前到的路线」。查道路耗时、查高铁班次可以同时进行。查某一班车到站后的接驳时间，必须先拿到车站和到站时间。如果用户随后要求把选定路线保存到行程，保存动作还得等方案确定。

**先用数据依赖决定谁能先跑，再用并发上限和互斥约束控制怎么跑。执行顺序、结果写入顺序和界面展示顺序可以不同。** 一个运行时可以并发查车次和道路，仍按固定顺序保存结果。界面则可以先展示已完成的部分，等能核实三点前到达后再给推荐。

## 先分清三个问题

依赖关心的是**参数来自哪里**，例如接驳查询需要到达站。互斥关心的是**两个操作能不能同时运行**，例如两次修改同一行程。并发上限关心的是**同时运行多少个**，例如同一供应商接口只给有限的并发配额。一个互斥锁能够挡住同时运行，却不负责把上游结果填进下游参数。批内并行语义也无法替代供应商速率和业务状态的约束。

## Codex：模型可以发出多项调用，执行器按工具能力决定共享或独占

`build_prompt()` 将 `parallel_tool_calls` 设为 true，表示允许模型发出并行工具调用。具体每项能否同时运行，`ToolCallRuntime` 仍通过 `ToolRouter::tool_supports_parallel()` 查询注册工具的声明。源码中工具就绪检查之后，可并行的调用取同一个 `RwLock` 的读锁，其他调用取写锁。多个读锁可以重叠，持有写锁时会排斥该执行上下文中共享同一把锁的调用。等待就绪和准入本身可取消。这个锁保护该运行时的执行区间，业务资源之间的冲突还要由集成层表达。[请求标志](https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/session/turn.rs#L2052-L2075) · [路由查询](https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/router.rs#L275-L279) · [准入及执行](https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/parallel.rs#L333-L396)

响应循环用 `FuturesOrdered` 保存已识别的工具 future，按顺序取出结果。工具在运行时标记结果就绪的代码独立于采样循环最后的收集。后面的调用可以先做完，历史写入仍可能等待排在前面的调用。源码中的路由测试还覆盖 MCP 工具是否可并行取决于 handler 数据，以及找不到执行器时是否保守处理。本文对照的是直接工具路径，其他执行入口的限制需单独核查。[队列类型](https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/session/turn.rs#L3233-L3246) · [加入队列](https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/session/turn.rs#L3548-L3562) · [收集结果](https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/session/turn.rs#L4002-L4014) · [路由测试](https://github.com/openai/codex/blob/065e18b04021008e2e7d504db8dc50275f589f73/codex-rs/core/src/tools/router_tests.rs#L383)

## DeepSeek Harness：有界滚动并发，独占调用把一批工具按顺序隔开

默认 `AgentLoop` 把一次模型答复里的工具调用及配置的 `maxParallelToolCalls` 交给当前工具注册根。在所查的共用 `executeToolBatch()` 中，工具可通过 `isConcurrencySafe(arguments)` 按本次参数声明是否适合并发。找不到明确的 true，或者分类抛错时，执行管线采用独占。默认并发上限为 10，可传入正整数覆盖。[循环交付](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/src/agent.ts#L560-L579) · [参数级分类](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/tools/src/pipeline.ts#L159-L179) · [批执行入口](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/tools/src/batch.ts#L23-L95)

`runGroup()` 用两个位置记录「下一个可启动项」和「下一个可提交结果项」。同时运行的调用只要有一个结束，就有机会补进新调用，不必等整组同时结束。补位前会重新分类后续调用，若遇到独占项，先让在跑的一组收尾，再单独执行该项，之后才继续。准备和结果提交按模型调用顺序推进，真正可以重叠的是派发后的工具执行。回归测试用人工控制的完成信号确认并发上限为 2 时，第一项完成便能启动第三项，同时测试了独占屏障和结果先后不一致。[有序提交与滚动补位](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/tools/src/batch.ts#L117-L234) · [独占与结果顺序测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/tests/tool-calls.spec.ts#L125-L168) · [乱序完成测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/tests/tool-calls.spec.ts#L241-L263) · [并发上限测试](https://github.com/deepseek-ai/deepseek-harness/blob/841f76d3c51966375ebed9b25512ebce4ac02079/packages/core/agent-loop/tests/tool-calls.spec.ts#L330-L360)

| 同一个问题 | Codex 所查直接工具路径 | DeepSeek Harness 所查批执行路径 |
|---|---|---|
| 同时执行的资格由谁决定？ | 路由查询已注册工具的并行支持，再取共享或独占锁。 | 通过工具声明按本次参数判断，未明确可并发则走独占。 |
| 快调用完成后怎么办？ | 工具结果可先就绪，有序 future 队列控制收集顺序。 | 滚动池可补位。结果先存在自己的位置，前序结果就绪后按序提交。 |
| 能把车站查询的结果自动传给接驳调用吗？ | 所查锁和收集队列没有表达这种参数依赖。 | 所查批调度器也只接收已给出参数的调用。模型下一步或业务编排要显式传递依赖数据。 |

工程上的取舍是，有序提交可以简化会话回放和后续上下文，但容易让快结果在界面上也显得慢。展示独立来源的阶段状态可以改善等待感，最终推荐仍要检查是否拿齐影响结论的数据。这里基于固定默认分支快照，DeepSeek Harness 的替代注册根有自己的执行路径，Codex 的模型与执行环境也会影响实际行为。

## 写进 PRD：并行查方案，按依赖发布推荐

当用户给出目的地和最晚到达时间，创建一个比较任务。并行查道路和车次，基于各方案确认的到达点与到达时间计算接驳，再判断能否满足截止时间。结果卡片按来源显示「查询中、已得到、暂不可用」，并标明数据时间。某方案的数据先齐时可以先显示该方案。只有两条路线都可核实才能说「已比较两种方式」。若一个来源未在本轮返回，可以说明「已核实开车方案，高铁接驳待确认」，用户仍可选择现有方案。保存行程是独立的后续动作，用用户选定的方案和写入回执确认完成。

| 验收用例 | 预期结果 |
|---|---|
| 道路服务耗时 4 秒，车次服务耗时 1 秒，两者无依赖 | 两者启动时间接近，车次状态可先更新。最终判断仍等各自所需的接驳数据。 |
| 车次返回多个到达站，接驳查询需要明确车站 | 每个接驳请求使用对应车次的车站和到站时间。缺少字段的方案明确标注未核实。 |
| 场景要求并发上限为 2，三条可并行查询先后排队 | 同时在运行的数量不超过 2。任意一条完成后允许补位。 |
| 旧计划的慢回包在用户修改截止时间后才回来 | 通过任务与计划版本标识，旧回包不能覆盖新计划。 |
| 用户在比较期间切换方案并要求保存 | 等待新方案证据；保存时绑定用户确认的方案版本，避免多写或写入旧方案。 |

指标拆开看：**首个可展示结果 P95、完整比较 P95、被前序阻塞的结果写入时长、对最终推荐有影响的数据缺失率**。对候选选择还可以计算在缺少关键来源时错误宣布「已经比较完成」的比例。只测接口吞吐，会漏掉整体任务和等待感之间的差异。

## 近 24 小时默认分支更新

北京时间 11 月 28 日 09:09 至 11 月 29 日 09:09。以下为提交精选，源码合入、带版本号的发布变更与分发渠道可用性分别核对。

- **DeepSeek Harness #9462｜默认分支合入 `0.2.3-alpha.3` 的版本变更。** 合并差异包含 CLI 等包的版本升级。这条合并确认的是源码版本号，当前核对未涉及 npm 实际可安装性。它也不能单独用于判定本期调度机制首次发布于哪个版本。[版本变更](https://github.com/deepseek-ai/deepseek-harness/commit/841f76d3c51966375ebed9b25512ebce4ac02079)
- **DeepSeek Harness #9459｜用统一的 Cordis 发布标签计算依赖版本基线。** 过去部分依赖按各自标签取基线，在多个预发布之间可能重复抬高补丁号。修复后从上一次 Cordis 厂商发布提交读取各包清单版本，测试检查生成的版本计划。这是发布工程变更，与运行时调度无直接关系。[实现与测试](https://github.com/deepseek-ai/deepseek-harness/commit/94d186500a1638d74e83bd07357e92c38621f7dd)
- **Codex #64416｜Windows 执行环境更准确地遵守声明的文件系统权限。** 在配置包含只读目录或工作目录无显式写权限时，沙箱的实际行为更贴合策略。回归覆盖受限制目录、只读工作目录和空工作区根列表。这影响命令能否执行，不改变本期所读并行规则。[提交与回归](https://github.com/openai/codex/commit/8cae463a69aced7705440acaaa9c9cba2d36e056)
- **Codex #64411｜窄终端也能看清任务分组。** Agent Command Center 按面板宽度缩短分组标题，空间允许时保留快捷键。快照覆盖自定义快捷键和 24、36、60 列。本次变更发生在任务展示层。[提交与快照](https://github.com/openai/codex/commit/717dbefdb93874a1f0b877b9f39ba25a29cf6148)
