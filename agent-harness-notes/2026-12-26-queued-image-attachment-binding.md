# 每日 Agent 源码课 32｜照片随任务入队时，系统应该保存什么？

2026-12-26（北京时间）

用户在手机上拍了一张停车楼柱号照片，说“上车后告诉我停车区是哪一层”。相册随后清理了原图，车端稍后接续才开始识图。同一个问题摆在两个框架面前：任务接收后，模型读到的还是用户提交的那张照片吗？

**结论**：可靠的排队入口需要固定图片内容或可再次读取的附件引用。Codex 的本地队列路径先快照图片，再写入队列。DeepSeek Harness 的上传路径先将会话收据解析成已存附件引用，将引用放进消息，模型请求时再读取适合该模型的版本。传输应答、任务已接收、识图完成各有自己的判据。

源码快照：[Codex main](https://github.com/openai/codex/commit/f8cc658d4616a071489aa0d2d67a04b57cb20412) · [DeepSeek Harness master](https://github.com/deepseek-ai/deepseek-harness/commit/e018ed8b99eca2bef24dcd5299146e4e9ab002c4)。本期检查输入图片绑定，前期大工具输出一课讨论输出预览。源码和测试为静态核查。

## Codex｜入队前快照本地图片

1. `QueuedItemService::enqueue_item` 先运行 `prepare_queued_user_input`，再序列化并写队列。准备函数只对含本地媒体的输入走阻塞读盘任务；快照失败映射成 `InvalidAttachment`，这条入队写入尚未发生。[入队入口](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/ext/queue/src/service.rs#L332-L364) · [输入准备](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/ext/queue/src/service.rs#L649-L689)
2. `snapshot_local_user_input` 有界读取 `LocalImage`，经提示图准备后改写成 `UserInput::Image`，使用内嵌 data URL 并保留 detail。Original 和其他档走不同准备模式。队列业务载荷因此已脱离本地路径，排队成功后删除原照片不会让这条已形成的载荷改为读取同名新图。快照也可能按策略变换图片，不能等同于保存原始文件。[图片快照](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/user-input/src/local_media.rs#L19-L37) · [有界读取](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/user-input/src/local_media.rs#L59-L80)
3. 测试验证不同 detail 的转换，以及非法和超限本地媒体被拒绝。证据范围为 Codex 本地队列的 `LocalImage` 支路，未用它推断其他入口、远端 URL 或客户端跨设备同步的行为。[快照测试](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/user-input/src/local_media_tests.rs#L16-L49) · [失败测试](https://github.com/openai/codex/blob/f8cc658d4616a071489aa0d2d67a04b57cb20412/codex-rs/user-input/src/local_media_tests.rs#L82-L132)

## DeepSeek Harness｜入队保存附件引用，推理时读取

1. 适用的 Host 组合先上传图片并签发收据。`resolvePromptFileReceipts` 在提交提示时，用目标 Agent 查收据，找不到则返回 `FILE_NOT_STAGED`。`admitPromptContent` 对已存图像检查单条消息的聚合图片额度，并保留附件引用。控制器检查已选模型明确声明的输入模态，创建消息，绑定收据，调用 `followup` 或 `steer` 后提交绑定。上传成功和提示接收是两个动作。[提交入口](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/api/session-controller/src/commands.ts#L373-L420) · [收据解析](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/api/session-controller/src/commands.ts#L639-L658) · [附件接纳](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/attachment/attachment/src/index.ts#L126-L156)
2. DeepSeek Messages 适配器的 `prepareImages` 从本次请求保留的图像引用去重，在校验视觉模型、附件服务和消息角色后，按目标模型读取图像版本，再检查请求的原始字节预算。若走本地附件后端，`requestVersion` 可按变体键共享在途转换。从产品角度，引用方案可复用内容并按模型准备，运行时仍依赖附件可读和具体部署的配额。[适配器图像准备](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/llm/llm-deepseek/src/images.ts#L35-L63) · [本地附件变体](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/attachment/attachment-local/src/index.ts#L273-L312)
3. 测试覆盖上传图片被接纳、模型明确不支持图像、整条消息超限，以及会话对象之间的收据隔离。这里核对到 Host 上传入口、附件服务和 DeepSeek Messages 适配器，不能据此推断所有适配器或媒体都会按同样方式发送。[接纳与额度测试](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/api/session-controller/tests/commands-upload-file.host.spec.ts#L252-L305) · [收据会话隔离](https://github.com/deepseek-ai/deepseek-harness/blob/e018ed8b99eca2bef24dcd5299146e4e9ab002c4/packages/api/session-controller/tests/commands-upload-file.host.spec.ts#L484-L502)

两者都在任务接收边界确定图片来源。Codex 在此处把内容放入队列输入，减少后续对本机照片的依赖，代价是入队前须读图和准备载荷。DeepSeek 保留附件引用，推理端可以按模型读取不同版本，代价是必须协调引用生命周期、读取能力、权限和额度。两处源码都只覆盖各自路径。跨设备可见性、保留期限、原照片删除后能否继续使用均需业务明确定义。

## PRD｜停车照片可以随后处理

- 触发：用户上传停车柱号照片并选择稍后识别。服务端保存照片对象及所属任务，用同一提交 ID 幂等绑定。上传时显示“正在保存照片”；对象和任务绑定都已确认后，显示“照片已保存，等候识别”。
- 执行：座舱或云端 worker 按任务附件 ID 取同一照片，核对归属和可读性。读取失败时显示“照片暂不可用”，可重试或请用户补图。跨设备继续使用已提交副本的规则应向用户说明。若用户在产品内撤回任务附件，按撤回规则结束或要求补图。
- 完成：柱号和楼层达到了可用置信阈值并写回同一任务后显示结果；局部模糊则反馈“识别到 B12，楼层无法确认”，将任务标为待补充。
- 验收：入队后删掉或替换手机原图，座舱仍读取已提交照片。模拟上传成功、任务绑定应答丢失，重试只产生一个任务。模拟附件权限失效、对象丢失或切换到不支持视觉的模型，产品应给出明确状态，不能悄悄丢弃照片继续报识别成功。
- 建议指标：正常联网且照片不超过 5 MiB 时，从上传完成到确认入队 P95 ≤ 1 秒。1 万次删除、替换、断线重试及跨账号回放中，错图、串用、重复入队和误报完成均为 0。

## 最近 24 小时默认分支更新

北京时间 2026-12-25 09:54:09 至 2026-12-26 09:54:09。逐仓按默认分支提交者时间查询。

- **Codex main：无新提交。** HEAD 的提交者时间为 12 月 25 日 09:37:59，早于窗口。窗口内有独立的预发布记录，`rust-v0.181.0-alpha.22` 于 12 月 25 日 12:29:15 发布，标签指向 `cacd49c86025a53056acde33fe921b6ec337e1ae`。主课以默认分支 HEAD 为准。 [HEAD](https://github.com/openai/codex/commit/f8cc658d4616a071489aa0d2d67a04b57cb20412) · [Alpha 发布](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)
- **DeepSeek Harness master：无新提交。** 公开 Releases 中最新一条为 12 月 23 日 21:50:08 的 `dsh-v0.4.0-alpha.1` 预发布，早于窗口。 [HEAD](https://github.com/deepseek-ai/deepseek-harness/commit/e018ed8b99eca2bef24dcd5299146e4e9ab002c4) · [发布记录](https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.4.0-alpha.1)
