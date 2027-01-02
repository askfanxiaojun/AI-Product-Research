# 每日 Agent 源码课 39｜从手机接到座舱，“明天”按哪个时区？

2027-01-02（北京时间）

用户准备去洛杉矶机场接机。北京时间 1 月 2 日 00:30，洛杉矶仍是 1 月 1 日 08:30。用户在手机上说“明天下午提醒我接机”，再在按洛杉矶时间显示的座舱续补“改成三点”。当两个端上报了不同的时区，助手需要知道：现在几点，原来那句“明天”的参照地又是哪一个？

**结论**：采样时刻、显示时区和解释用户相对日期的时区是三个字段。Codex 的所查路径提供运行环境日期及可选的时钟提醒。DeepSeek Harness 的时间插件还检测同一轮的浏览器时区是否混合，并在歧义时指导模型澄清。两边都给模型参考，业务提醒仍要用明确的绝对时刻提交。

[Codex main HEAD](https://github.com/openai/codex/commit/cfbdbdcc4a6308425c91e70d30fca332f1bdd530) · [DeepSeek Harness master HEAD](https://github.com/deepseek-ai/deepseek-harness/commit/361c7c02f1cdfd9afb63042cbbdf7f909d127754)。基于上述快照静态核对实现和测试。本期关注相对时间的解释范围。

## Codex｜环境日期与步骤时钟提醒

1. 会话组装 world state，只有内联环境上下文且时间选项开启时，才调用 `read_clock_for_context` 生成日期。`utc_environment_date` 启用时按 UTC 切日，否则通过 `chrono::Local` 格式化。环境快照中的 timezone 取 turn context 的字段并受时间显示配置控制。在所查链路中，日期格式化与该字符串是不同输入。[日期形成](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/session/world_state.rs#L471-L509) · [时区字段](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/context/world_state/environment.rs#L148-L159)
2. `maybe_record_current_time_reminder` 在相应轮内步骤运行，调用时钟服务获取当前时间，根据窗口、配置间隔以及可选的用户输入或工具输出边界判定是否记录。提醒会写进会话上下文。时钟读取失败根据 `NonfatalClockReadErrors` 开关分支处理，可报致命错误，或记录一次不可用提示后继续。[步骤入口](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/session/turn.rs#L797-L816) · [间隔与窗口](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/session/time_reminder.rs#L77-L109) · [失败处理](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/session/time_reminder.rs#L327-L383) · [记录提醒](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/src/session/time_reminder.rs#L449-L480)
3. `current_time_reminder` 与 `utc_environment_date` 在此快照均处于开发中且默认关闭。测试覆盖受时间选项影响的环境日期。此处核对了 Core 的环境上下文、时钟提醒和相应测试，未由这些路径确认有与另一侧相同的浏览器混合时区判定。[开关](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/features/src/lib.rs#L2941-L2961) · [环境时间测试](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/core/tests/suite/current_time_reminder.rs#L212-L286)

## DeepSeek Harness｜用 Host 读数，按当轮浏览器时区解释

1. `time-context` opt-in 插件在 `agent/pre-step` 对接纳的步骤按刷新间隔采样 `Date.now()`，默认 10 分钟，0 表示每个符合条件的步骤注入。它把读数、轮次、步骤及时区提示放进可持久化的系统提醒上下文。[配置](https://github.com/deepseek-ai/deepseek-harness/blob/361c7c02f1cdfd9afb63042cbbdf7f909d127754/packages/context/time-context/src/index.ts#L49-L61) · [采样和注入](https://github.com/deepseek-ai/deepseek-harness/blob/361c7c02f1cdfd9afb63042cbbdf7f909d127754/packages/context/time-context/src/index.ts#L183-L225)
2. `deriveBrowserTimeZoneContext` 合并当前候选消息和本轮已进入的消息中的时区。只收人类用户来源的字段，要求规范 IANA 时区或 UTC。若唯一，按该时区格式化，并提示按它解释无明确时区的时间。若混合或缺失，使用配置或进程的展示时区，同时提示澄清。回退展示值不会自动成为业务解释值。[来源和校验](https://github.com/deepseek-ai/deepseek-harness/blob/361c7c02f1cdfd9afb63042cbbdf7f909d127754/packages/context/time-context/src/request-zone.ts#L19-L46) · [归并及提示](https://github.com/deepseek-ai/deepseek-harness/blob/361c7c02f1cdfd9afb63042cbbdf7f909d127754/packages/context/time-context/src/request-zone.ts#L60-L90) · [选择显示时区](https://github.com/deepseek-ai/deepseek-harness/blob/361c7c02f1cdfd9afb63042cbbdf7f909d127754/packages/context/time-context/src/index.ts#L191-L221)
3. 测试覆盖一个浏览器时区、混合时区时回退、时钟回拨与跨步骤读数。功能依赖实际挂载的插件和具体注入节流。它的提示属于模型上下文，具体提醒服务的跨端执行与确认需要另行设计。[混合时区与回拨测试](https://github.com/deepseek-ai/deepseek-harness/blob/361c7c02f1cdfd9afb63042cbbdf7f909d127754/packages/context/time-context/tests/time-context.spec.ts#L287-L348)

Codex 可以用环境切日和时间提醒提供运行时日期基准，节流减少重复上下文。DeepSeek 可保留来源归属与冲突信息，代价是接入端要传规范时区并明确冲突后的交互。两套机制都区分时钟读数与会话内容。跨端产品还需要保存“这句相对时间按哪个时区解析了”。

## PRD｜将“明天”解析成有时区的提醒草稿

触发：用户说“明天下午提醒我接机”时，记录输入时刻、来源设备时区和用户明确指定的时区。已确认的接机事项明确采用目的地当地时间时沿用该绑定。出现跨日歧义且未绑定时，只问一次“按北京时间 1 月 3 日，还是洛杉矶时间 1 月 2 日？”，并保留其余信息。解析后的草稿显示地点时区、当地日期及时间。确认后提交绝对时间与时区，座舱接续只改用户明确要求的字段。只有提醒服务确认并能读回同一时间，才反馈“提醒已设好”。

验收：固定时钟为北京时间 1 月 2 日 00:30，手机和座舱分别上报上海、洛杉矶，故意先后换端。已确认洛杉矶日期的草稿不得自动改日。未确认且歧义时只问一次。再模拟时钟获取失败，系统保留草稿，未取得有效时间之前不能报设置成功。指标：跨时区、午夜、夏令时与断线重放测试中确认后误改日期和虚报完成均为 0；明确时区输入中正确映射到绝对时刻 ≥ 99.9%。

## 最近 24 小时默认分支更新

北京时间 2027-01-01 09:23:21 至 2027-01-02 09:23:21。按默认分支提交者时间核对。

**Codex main：无新提交。** 最新公开预发布为北京时间 2026-12-29 01:39:14 的 [rust-v0.181.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34)，早于窗口。

**DeepSeek Harness master：8 条，精选 3 项**

- Cordis Fiber 同步依赖追踪与 setInject，补在启动前和原地更新时核对 staged bindings，测试覆盖启动前依赖撤回和动态更新。改善宿主插件装载可靠性，与时区规则无直接关系。[#11642](https://github.com/deepseek-ai/deepseek-harness/commit/b0af707544198ee7bad16453f6399c3ecc46aa38)
- 固定工具轮、技能行与分页历史的 Web 快照时钟，避免断言随运行日期漂移。只影响测试夹具，与本课同属时间边界，产品时钟规则未改。[固定时钟提交](https://github.com/deepseek-ai/deepseek-harness/commit/546fab7ccad01db248155d7006ab7c94e0922046)
- 更新 Cordis、Loader、IM 适配器等 vendored 包的版本，准备 0.4.1-alpha.2。源码 diff 为包版本变更，与本课无直接关系。[#11653](https://github.com/deepseek-ai/deepseek-harness/commit/361c7c02f1cdfd9afb63042cbbdf7f909d127754)

另于北京时间 1 月 1 日 17:59:37 发布 [dsh-v0.4.1-alpha.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.2) 预发布。发布说明列出会话删除、侧栏 UTF-8 文件编辑等功能，发布范围和窗口内默认分支提交范围分别核对。
