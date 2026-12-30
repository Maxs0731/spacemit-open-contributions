# 进迭时空 AI 软件栈共建计划

[English](README.en.md) · [作品模板](TEMPLATE.md) · [查看投稿](https://github.com/spacemit-com/spacemit-open-contributions/pulls?q=is%3Apr%20in%3Atitle%20%22K3-AI-2026%22) · [仓库首页](../README.md)

**2026 年 12 月 30 日 12:00 至 2027 年 1 月 13 日 12:00（北京时间）**

全球线上，个人和团队均可参加，接受中文或英文投稿。

从两道官方赛题中选一道，自己决定要适配的模型或优化的算子。在 **K1 或 K3** 上完成实测，每份作品在征集期内提交一条材料齐全的正式 PR，即可参评。

进迭时空已开源推理加速插件 SpacemiT-EP、RISC-V 算子库 SpineKernel，并开放了用于模型适配和性能排查的 Agent 工作流。[了解开源项目和工作流](https://mp.weixin.qq.com/s/suQKbwhUj9-X3JKNQ4uSvg)

## 1. 选赛道，在赛题 Issue 下留言

| 赛道 | 你可以做什么 | 参与入口 |
| --- | --- | --- |
| [模型支持](model/) | 自选 ONNX 模型，用 SpacemiT-EP 跑通模型、提升推理速度，或复现 Bug | [模型支持 Issue](https://github.com/spacemit-com/spacemit-open-contributions/issues?q=is%3Aissue%20in%3Atitle%20%22K3AI2026MODEL%22) |
| [性能优化](performance/) | 自选 SpineKernel 或 SpineTriton 算子，改进实现、调整分块，或找出优化适用的输入范围 | [性能优化 Issue](https://github.com/spacemit-com/spacemit-open-contributions/issues?q=is%3Aissue%20in%3Atitle%20%22K3AI2026PERF%22) |

点赛道名称查看测试方法和交付要求。从右侧入口打开维护者发布的赛题 Issue，留言介绍测试计划、所用设备和云真机需求。留言后即可开始，同一道题可以多人参与。

> 我准备用 K1 测试一个语音识别模型，比较不同音频长度下的输出。我有开发板，可以直接实测。

## 2. 在 K1 或 K3 上实测

<a name="cloud"></a>

| 设备 | 如何开始 |
| --- | --- |
| 自有 K1 或 K3 | 任选一款，按所选赛道的说明准备环境和输入，保存实测记录 |
| K1 云真机 | 登录[云真机平台](https://gdriscv.com/#/mainboard)，按平台指引申请 K1 |
| K3 云真机 | 在赛题下留言后，填写[免费 14 天 K3 云真机体验码申请表](https://spacemit.feishu.cn/share/base/form/shrcnhvSLpG7uAK6ipLIDf328Hg)。审核通过后，体验码和使用说明会发到你的邮箱 |

申请 K3 体验码时，点自己留言右上角的 `… → Copy link`，复制带 `#issuecomment-` 的链接。表单中填写 GitHub 用户名（去掉 `@`）、本人留言链接和收码邮箱。云真机体验期按邮件说明计算，投稿统一在北京时间 **1 月 13 日 12:00** 截止。

## 3. 每份作品提交一条 PR

1. Fork [协作仓库](https://github.com/spacemit-com/spacemit-open-contributions)，从最新的 `main` 新建分支。把[作品模板](TEMPLATE.md)复制到 `ai-software-stack-co-dev-program/赛道/项目短名-GitHub用户名/README.md`。把“赛道”换成 `model` 或 `performance`。团队用主提交人的账号建目录，报告中列出成员及分工。
2. 写清做了什么、怎样复现、实测结果如何。脚本和小型测试用例可随报告提交，模型和大型数据可提供固定版本链接。有修复或新功能，欢迎向原项目提交代码。已有上游 PR 时，在报告中附上链接。
3. 向 `spacemit-com/spacemit-open-contributions` 的 `main` 提交 PR。已有草稿请在截止前点 **Ready for review**，后续修改继续用同一条 PR。[网页提交步骤](../CONTRIBUTING.md#first-pr)

**路径和标题示例**　每组第一行是文件路径，第二行是 PR 标题。两款设备共用本期前缀 `[K3-AI-2026]`。项目短名用小写英文、数字和连字符。

模型支持

```text
ai-software-stack-co-dev-program/model/asr-length-lin/README.md
[K3-AI-2026][model] lin/asr-length - 复现语音模型在长音频下的输出偏差
```

性能优化

```text
ai-software-stack-co-dev-program/performance/gemm-tiles-mei/README.md
[K3-AI-2026][performance] mei/gemm-tiles - 对比不同输入尺寸下的 GEMM 分块耗时
```

**PR 正文示例**　把 `赛题号` 换成对应 Issue 标题旁的数字。共享赛题用普通文本 `Refs #赛题号` 引用，完整数据写在报告中。

```markdown
Refs #赛题号

- 本次贡献　在 K1 上复现长音频触发的输出偏差，附最小输入和日志。
- 报告路径　ai-software-stack-co-dev-program/model/asr-length-lin/README.md
```

## 评审与奖励

评审人会在 PR 下反馈。作品须说明本次新增的工作，并附上 K1 或 K3 的实测证据，让评审人能复现主要结论或确认所报问题。能稳定复现 Bug 或性能回退，或能说明某项优化在哪些条件下有效，都可以参评。

评选关注解决的问题、实际改进，以及其他开发者能否复现和复用成果。模型支持赛道尤其关注新应用场景和复杂模型。通过验收的报告、脚本和测试用例可在赛道目录中署名收录。

| 奖项 | 评选方式 | 每份奖励 |
| --- | --- | --- |
| 芯年双红包 | 两条赛道各评选 1 份优秀作品 | **666 元现金红包（税后）**、新年礼包 1 份、进迭周边礼包 1 份 |
| 投稿早鸟礼 | 除两份优秀作品外，两条赛道其余通过审核的作品合并排序，取前 10 份 | 进迭周边礼包 1 份 |

**早鸟顺序**按 GitHub 上首次完整提交的时间计算。此时 PR 已正式提交并引用对应赛题，标题与目录正确，报告和证据齐全可访问。例如，1 月 2 日开草稿，3 日转为正式 PR，5 日补齐实测日志，按 5 日补齐的时间排序。

同一成果选一条赛道。团队作品按件发奖，由成员共享。评审以截止时的版本为准，之后可在原 PR 回答问题、恢复已有材料的访问链接。

**公示与领取**　活动结束后两周内在本页和赛题 Issue 公示结果，并在作品 PR 下通知作者。奖金转入获奖者指定的银行卡，礼包全国寄送。海外领取及寄送安排以最终通知为准。收款和寄送信息私下登记，团队由一名代表领取。
