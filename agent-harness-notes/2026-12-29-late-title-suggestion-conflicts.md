# 每日 Agent 源码课 35｜AI 标题晚到了，谁有权改名字？

2026-12-29（北京时间）

助手为一段机场接机计划生成会话标题。用户在手机打开重命名，把光标移到旧标题中间，准备把“T1”改为“T2”。这时 AI 建议才回来。稍后用户保存并在座舱打开同一会话，又有一条更慢的自动生成结果返回。两个时点都要保护用户的操作。

**结论**：标题建议的回包和提交标题需要分别校验。Codex TUI 在编辑器内检查请求身份、文字编辑状态和光标位置。DeepSeek Harness 在会话服务内按工作修订判断异步结果是否仍有效，并用手动标题来源阻止后续自动覆盖。

[Codex main HEAD](https://github.com/openai/codex/commit/cfbdbdcc4a6308425c91e70d30fca332f1bdd530) · [DeepSeek Harness master HEAD](https://github.com/deepseek-ai/deepseek-harness/commit/a27af8b2726eccfcbdbffc1c79b5100248bb81bc)。源码和测试为静态核查。本期聚焦异步生成标题与人工操作冲突。

## Codex｜异步建议只预填编辑框

1. `show_rename_prompt` 用当前线程名打开编辑器；有线程 ID 时创建建议请求 UUID，发出 `SuggestThreadName`。回包先校验线程 ID，再交给当前编辑器。用户提交有效名称才发设置线程名的动作。[打开、回包、提交](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/tui/src/chatwidget/interaction.rs#L709-L763)
2. `CustomPromptView::apply_text_suggestion` 只处理未完成的视图中匹配 UUID 的待处理建议。只在用户未改过文字、光标在末尾且回包含建议时替换预填文本。仅移动光标到中间也足以保护插入点，随后回到末尾且未编辑仍可应用建议。[应用条件](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/tui/src/bottom_pane/custom_prompt_view.rs#L266-L290) · [编辑与光标测试](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/tui/src/bottom_pane/custom_prompt_view_tests.rs#L309-L389) · [重命名回归](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/tui/src/chatwidget/tests/slash_commands.rs#L1753-L1842)
3. 检查范围为 TUI 的 `/rename` 异步预填链，含命令入口已有的重命名许可检查。这段路径能证实草稿不会被不合时宜的建议覆盖，跨客户端已保存标题的自动覆盖策略需另外核对。

## DeepSeek Harness｜手动提交后，自动写入失效

1. `SessionTitleService.rename` 验证会话仍为当前 live 对象，规范化名称并拒绝空标题。随后 `supersede` 中止在途自动工作、推进修订，再写 `session/title` 事件，来源为 `user`。之后收到新消息时，`onUserMessage` 对用户标题提前返回，不安排自动生成。[重命名](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/session/session-title/src/index.ts#L448-L476) · [自动调度](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/session/session-title/src/index.ts#L555-L575) · [修订推进](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/session/session-title/src/index.ts#L770-L778)
2. 注册了可选标题生成器时，`runProvider` 在等待生成后再次校验工作是否仍有效，然后验证标题和引用的来源消息才追加事件。即使生成器忽略取消信号、迟到返回，也会在写入点被拦住。显式 `refresh()` 是解除手动标题固定的操作。有 provider 时可重生成；无 provider 且能派生时可写入回退标题。[生成与写入](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/session/session-title/src/index.ts#L648-L685) · [回包校验](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/session/session-title/src/index.ts#L739-L751) · [显式刷新](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/session/session-title/src/index.ts#L479-L518)
3. 测试让一条自动生成请求保持在途，先手动改名再释放旧结果，确认用户标题仍然有效。另一测试覆盖后续消息不触发、显式刷新解除固定。本课覆盖所查会话标题服务，Web 输入框光标保护需另行核对。[固定与刷新测试](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/session/session-title/tests/rename.spec.ts#L89-L128) · [迟到结果测试](https://github.com/deepseek-ai/deepseek-harness/blob/a27af8b2726eccfcbdbffc1c79b5100248bb81bc/packages/session/session-title/tests/rename.spec.ts#L153-L193)

两条实现保护不同的状态边界。编辑器门槛可以避免 UI 打断用户，依赖当前视图知道编辑状态。服务端的修订与来源约束可以保护已提交状态，适用于多个消费方，但不知道用户当前光标在哪里。手动提交成功应以服务端确认及订阅端读到同一标题版本为准。

## PRD｜在编辑时保护草稿，确认后保护标题

- 打开重命名时记录会话 ID、编辑器实例 ID、已知标题版本。AI 建议回包只更新匹配的编辑器。光标位于文字中间或用户改过文字时，建议仅作为可点选的备选项，不移动光标。
- 用户点保存后，服务端按版本提交，写入手动来源。已在途的自动任务按旧版本失效，跨端订阅按版本更新。等待服务端时显示“保存中”，确认并读回版本后显示“已保存”。网络失败保留草稿，重试复用同一操作标识。
- 验收：移动光标但不输入时使建议返回，文本和光标都不动。另让自动任务忽略取消、在手动提交后返回，两端都保留手动标题，旧任务不产生新标题版本。两个设备同时手动提交时，后到的旧版本得到冲突响应并可在保留草稿的情况下重新确认。
- 建议指标：一万组迟到、乱序、断线回放中，光标误跳、手动标题被自动覆盖和误报保存均为 0。联网时从保存请求到双端显示确认版本 P95 ≤ 2 秒。

## 最近 24 小时默认分支更新

北京时间 2026-12-28 09:11:49 至 2026-12-29 09:11:49，逐仓按默认分支提交者时间核对。

**Codex main，共 2 条。**

- /rename 的建议只在未编辑且光标仍在末尾时预填，修复用户只移动光标却被迟到建议抢走插入点的问题。回归覆盖 Vim normal mode、离开末尾再回来、名称保留。直接影响本课。 [#71323](https://github.com/openai/codex/commit/8eb11e410dab255ba2cb9ab4545b73e4805a3e1a)
- TUI 支持按键上报为非拉丁字符时识别底层 Command+C。已有键绑定或组合键优先，并保留按键身份来处理长按和焦点切换。测试覆盖优先级、重复键与焦点变化。与本课标题链无直接关系。 [#71421](https://github.com/openai/codex/commit/cfbdbdcc4a6308425c91e70d30fca332f1bdd530)

窗口内另有 [alpha.33](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.33) 和 [alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34) 预发布。上列行为按默认分支源码核对。

**DeepSeek Harness master，窗口内无新提交。** 公开 Releases 最近是北京时间 12 月 27 日 00:14:27 的 [dsh-v0.4.0-rc.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-rc.1)，属于窗口前的候选版。标题生成能力取决于宿主是否挂载标题服务和可选 provider。
