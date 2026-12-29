# scAutoPilot 用户反馈经验库

这里公开经独立复核的技术排错经验和单项常规 Methods 参数。任何人都可以阅读 [当前有效目录](catalog.json)。初建时目录为空，未用演示数据充当用户经验。

## 如何投稿

在 [scAutoPilot](https://github.com/Zhixiong26/scAutoPilot) 中运行 `python3 scripts/agent_control.py feedback options` 查看可选条目。新项目使用 `python3 workflow.py agent feedback options`。先用 `preview` 本地预览，申请独立私有投稿入口后再使用 `submit`。请勿在公开 Issue、PR 或评论中提交经验、数据、日志或联系方式。没有私有入口时请保留在本地。

每次只接收一条预定义技术经验或一个常规技术值。未发表项目也仅限本人有权公开、将来可以写入 Methods 的通用技术参数。禁止上传研究设想、设计、完整参数组合、分组、样本、分析结果、原始数据和路径。系统不读取项目进行自动投稿。

## 谁能看到

正式投稿需本人逐条明确同意。私有端保留投稿及复核凭据，公开目录不包含作者或审核账号。开发沙箱不连接正式库。复核人必须与作者不同，并独立核验适用条件、依据与反例。仅经维护者发布的有效条目可供引用。条目自复核起有效 90 天。作者可通过原投稿入口申请撤回。维护者更新目录后停止分发，历史提交、缓存和第三方副本可能保留。

## 免责声明

经验只用于辅助技术判断，不代表已发表证据、标准参数、科研结论或执行许可。请独立核对软件版本、实验条件和证据，不要直接改写研究方案。拒绝投稿不影响分析。

[操作和审核指南](https://github.com/Zhixiong26/scAutoPilot/blob/main/references/offline-experience.md)

## 使用速查

已安装 scAutoPilot 的项目可直接在项目根目录操作。公开检索下载整份目录后在本地匹配，检索词不会提交给 GitHub。当前没有命中时请勿将允许的候选值当成推荐参数。

| 操作 | 命令 |
| --- | --- |
| 查看允许的技术条目 | `python3 workflow.py agent feedback options` |
| 在本地预览单个值，不发送 | `python3 workflow.py agent feedback preview figure.dpi 300` |
| 搜索已公开条目 | `python3 workflow.py agent feedback search 分辨率` |
| 提交到授权的私有入口 | `python3 workflow.py agent feedback submit figure.dpi 300 --via PRIVATE_ALIAS` |
| 查自己的回执 | `python3 workflow.py agent feedback mine --via PRIVATE_ALIAS` |
| 撤回 | `python3 workflow.py agent feedback withdraw ID --via PRIVATE_ALIAS` |
| 引用前检查实时状态 | `python3 workflow.py agent feedback reuse ID --via PRIVATE_ALIAS` |

PRIVATE_ALIAS 表示管理员分配的专用 SSH 别名。ID 是单条回执的编号。上述 300 dpi 仅为语法示例。没有授权入口时可以预览和公开检索。正式投稿的确认短语必须由本人输入，不允许委托智能体、脚本或批量任务代答。

第一版允许的技术范围包括读段质量编码相关阈值、最短读长、接头修剪重叠、排序线程、压缩级别、位图分辨率，以及依赖导入、压缩包截断、中文字体和临时空间问题。请只选择能够脱离课题背景独立理解的一项。不要通过多次投稿重建完整方案。

独立复核人需验证实际修复或对照工具手册核验参数定义，排错条目必须复现。目录中的 `basis` 描述复核方式，`verify` 说明当前使用者仍需核对的条件，`expires` 为 Unix 秒级到期时间。审核通过只表示该项已完成技术复核，不表示数值在所有环境下有效。
