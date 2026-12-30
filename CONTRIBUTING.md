# 参与指南

在[仓库首页](README.md)查看有哪些活动和任务。名额、时间、奖励和验收要求见活动页与任务 Issue。

## 认领已有任务

1. 打开[任务列表](https://github.com/spacemit-com/spacemit-open-contributions/issues)，找到维护者发布或确认的任务，先看目标、交付方式和验收人。
2. 在任务下留言，说明你想负责的部分、预计进度和需要的支持。限额任务等负责人确认名额后开始。允许多人参与的任务，可以各自提交作品。
3. 在原帖同步进展。遇到问题时附上环境和第一处报错。需要延期或退出时，写清已完成的部分，方便其他人接手。
4. 按任务要求交付。上游补测可将测试结论发到原项目，再把回复链接贴回任务。需要在这里收录的成果，按活动模板提交 PR。

<a name="projects"></a>

## 提交自己的项目或成果

**参加活动**　进入对应活动目录，按该活动的路径、命名规则和模板提交。每份作品用一个独立目录和一条 PR。

**自主发起项目**　在仓库根目录新建 `projects/项目短名-GitHub用户名/README.md`，提交你的想法、适配计划或已有成果。写清希望解决的问题、当前进展和需要的支持。源码已有公开仓库时，附上版本链接和运行方法即可。

例如，开发者 lin 想把机器人的视觉节点移植到进迭平台，可以这样提交。

```text
projects/robot-vision-lin/README.md
[项目提案] lin/robot-vision - 移植机器人视觉节点
```

还在讨论方案时可以先开 Draft PR。已有可复验成果时，标题前缀用 `[项目成果]`，附测试结果或演示链接。项目进展和维护者的反馈都留在这条 PR 下。

## 反馈上游问题

[需求收集](upstream-requests/)目前为 **WIP · 正在建设中，待开放**。开放后全年接收上游问题，进迭评估后可发布悬赏或安排官方修复。已有任务中遇到的问题，请继续在原 Issue 下讨论。

<a name="first-pr"></a>

## 第一次在 GitHub 提交 PR

1. 在[仓库首页](https://github.com/spacemit-com/spacemit-open-contributions)点 **Fork**。从自己副本最新的 `main` 新建工作分支，每份作品单独使用一个分支。
2. 切换到自己的工作分支，在副本根目录点 **Add file → Create new file**，填入作品的完整路径。GitHub 会按路径创建目录。粘贴报告内容并点 **Commit changes** 保存。使用本地 Git 时，将工作分支推送到自己的 Fork。
3. 在工作分支点 **Contribute → Open pull request**，或在[比较页面](https://github.com/spacemit-com/spacemit-open-contributions/compare)选择 **compare across forks**。目标选 `spacemit-com/spacemit-open-contributions` 的 `main`，来源选自己的工作分支。
4. 按活动或项目示例填写标题和正文。关联任务时，在正文单独一行写 `Refs #任务号`，把任务号换成实际数字。多人任务由负责人统一关帖。
5. 核对改动文件，点 **Create pull request**。已有草稿请在材料齐全后点 **Ready for review**。按评审意见修改时，继续推送到原分支即可。

## 评审与归档

维护者在 PR 中反馈复验结果，验收后将材料合入相应目录。相关代码按原项目的贡献规范提交，在本仓库的报告或任务中附上链接。原项目有了新的评审或采用记录，欢迎补回讨论。

大文件请提供下载链接并注明版本。分享日志时请删去访问凭证和个人联系方式。
