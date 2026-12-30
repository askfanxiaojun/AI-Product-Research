# 每日 Agent 源码课 36｜退出账号后，本机会话文件的权限由谁决定？

2026-12-30（北京时间）

车载助手在断网前缓存了一次接机对话，包含目的地和联系人。后来用户退出账号，界面里已经看不到对话。此时要验收另一个问题：如果车端为不同资料配置了不同的操作系统身份，新写入的会话文件、标题索引或迁移暂存文件，是否允许其他本机身份读取？

**结论**：界面的账号可见性和本地文件的创建权限是两处控制。Codex 在 Unix 会话日志和索引的创建点请求私有模式；DeepSeek Harness 在 POSIX JSONL 的发布前就用私有模式创建暂存文件，SQLite 路径也有独立的私有创建点。创建模式只覆盖这里核对到的新对象。旧文件、同系统身份运行的不同 App 账号、副本和 Windows 需要独立验证。

[Codex main HEAD](https://github.com/openai/codex/commit/cfbdbdcc4a6308425c91e70d30fca332f1bdd530) · [DeepSeek Harness master HEAD](https://github.com/deepseek-ai/deepseek-harness/commit/c66d0951286d8351e85186dc50d660ae2703ba4c)。源码和测试为静态核对。POSIX 下，`0600` 表示所有者可读写，`0700` 允许所有者访问目录，组和其他身份不获这些权限位。实际环境仍需验证身份映射和文件系统策略。

## Codex｜直接为新日志与标题索引设创建模式

1. `open_log_file` 创建日志所在目录并以追加模式打开日志。Unix 分支给新目录请求 `0700`，给新文件请求 `0600`；已存在路径的模式不会由这个打开动作改写。[日志创建](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/rollout/src/recorder.rs#L1918-L1946)
2. `append_session_index_entry` 在索引锁内追加 JSONL。Unix 下，新建的 `session_index.jsonl` 也请求 `0600`。这条索引带线程标题，保护范围延伸到会话列表的元数据。[标题索引](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/rollout/src/session_index.rs#L43-L78)
3. 回归在 `umask 022` 的子进程验证新文件和目录权限，并覆盖已有 `0640` 日志、`0750` 目录和已有索引在追加等操作后维持原模式。证据覆盖本地 rollout 和索引，不推及所有 Codex 状态文件。[Unix 权限回归](https://github.com/openai/codex/blob/cfbdbdcc4a6308425c91e70d30fca332f1bdd530/codex-rs/rollout/src/recorder_tests.rs#L165-L218)

## DeepSeek Harness｜先私有暂存，再发布 JSONL

1. POSIX 的 `materializePosix` 以 `0700` 请求创建目录，调用 `writeSyncedTempFile` 以独占创建 `wx`、`0600` 打开同目录暂存文件，写入并同步后，通过硬链接发布最终路径，再同步目录。最终路径指向同一个已受限文件，目标已存在时硬链接失败。迁移生成也有单独的 `wx`、`0600` 暂存点。[JSONL 发布](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/session/session-persistence-jsonl/src/index.ts#L1559-L1596) · [私有暂存](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/session/session-persistence-jsonl/src/index.ts#L1636-L1645) · [迁移暂存](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/session/session-persistence-jsonl/src/generation.ts#L713-L735)
2. SQLite 的 `openDatabase` 同样先用 `wx`、`0600` 尝试创建主库，遇到已有路径才继续交给 SQLite 打开；路由标记通过 `0600` 暂存文件发布。此处证实主库与路由标记的创建路径，WAL、备份和已有权限没有逐项纳入验证。[SQLite 主库](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/session/session-persistence-sqlite/src/sqlite.ts#L401-L425) · [路由标记](https://github.com/deepseek-ai/deepseek-harness/blob/c66d0951286d8351e85186dc50d660ae2703ba4c/packages/session/session-persistence-sqlite/src/persistence.ts#L156-L187)

两者共同把权限放在创建点。Codex 直接创建可追加文件，DeepSeek 的 JSONL 路径先限制暂存文件，再发布最终名称，还要照看同步和清理。同样重要的是区分会话存储与用户工具产物：DeepSeek 的 RC.2 发布说明将某些工具新建文件调整为 0644，这与本课的会话持久层是不同调用点。 [RC.2 发布](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-rc.2)

## PRD｜车端会话缓存按身份验收

触发：将能识别个人的接机对话保存到本机时，按车主资料隔离存储；多个 App 账号共用系统服务身份时，另设应用层访问检查。日志、标题索引、临时迁移文件一起纳入清单。切换资料后立即关闭旧会话视图及文件句柄。基础能力校验失败时，保留在线使用，提示“此设备暂不能保存离线历史”。只有私有路径写入、索引落盘回执以及使用原身份重新打开成功后，才显示“可离线查看”。

验收：用不同系统身份读取另一资料的新文件与标题索引，均应拒绝。预置组可读的旧日志，再启动升级，产品须单独检查旧文件，按策略迁移或停用旧缓存。迁移进程中断时，验证留下的暂存文件访问范围和重启行为。两个 App 资料共享同一系统身份时，仍要验证第二资料无法经应用读到第一资料的历史。

建议指标：1 万组新建、账号切换和迁移中断回放，跨资料读取成功、误报“可离线”均为 0。历史版本升级样本中，会话目录和索引权限检查覆盖率 100%。

## 最近 24 小时默认分支更新

北京时间 2026-12-29 09:44:32 至 2026-12-30 09:44:32，按默认分支提交者时间核对。

**Codex main：无新提交。** HEAD 早于窗口。公开 Releases 最新为北京时间 12 月 29 日 01:39:14 的 [rust-v0.181.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34)，也早于窗口。

**DeepSeek Harness master：82 条，精选 5 项**

- 文件工具的宿主写入 API 要求调用方显式传入创建模式。测试覆盖旧式位置参数拒绝与权限位校验。影响集成，和本课同属创建权限设计，所读会话后端仍走自己的创建点。[#11266](https://github.com/deepseek-ai/deepseek-harness/commit/f51aa1df791bef2ff91cf5aa99603df6d6af68ab)
- 终止已持久化的轮，即使随后还有尾部工作，也可显示合适的分支按钮。修复 UI 误把尾部工作当成轮仍未闭合，含 Web 测试。与本课无直接关系。[#11439](https://github.com/deepseek-ai/deepseek-harness/commit/29eacede0b60be1d4943f53ab40854d55a207ffd)
- Office 预览、分块读取和超时按显式 hostId 路由。测试覆盖远端分块、未授权主机与相对路径。与本课无直接关系。[#10902](https://github.com/deepseek-ai/deepseek-harness/commit/45600e817b65e09a26a44700bc9152a3a0a8fceb)
- 默认只展示 Agent 模式，打开已有 Chat 会话时提供 Chat。测试覆盖首次启用及用户关闭后的偏好保存。与本课无直接关系。[#11419](https://github.com/deepseek-ai/deepseek-harness/commit/fee17c3130c0174dad8a71bab81e71806ae055b0)
- Linux Python SDK runtime wheel 打包 Landlock launcher。测试覆盖包内探测和构建产物。影响 Linux 部署集成，与本课的文件创建模式独立。[#11435](https://github.com/deepseek-ai/deepseek-harness/commit/0cbeb5d8de2a52c3d25472d48a663ec8a04f0805)

上述是默认分支源码合入。窗口内另发布 [0.4.0-rc.2](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-rc.2) 与 [0.4.1-alpha.1](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.1-alpha.1)，均为预发布。会话日志取决于实际启用的存储后端与平台。
