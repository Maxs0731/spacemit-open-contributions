# SpacemiT AI Software Stack Co-Development Program

[中文](README.md) · [Report template](TEMPLATE.md) · [Browse entries](https://github.com/spacemit-com/spacemit-open-contributions/pulls?q=is%3Apr%20in%3Atitle%20%22K3-AI-2026%22) · [Repository](../README.md)

**30 December 2026, 04:00 UTC to 13 January 2027, 04:00 UTC** (12:00 Beijing time on both dates).

Individuals and teams worldwide can enter online in English or Chinese. Choose one of two official tasks, pick your own model or operator, and test it on **either a K1 or a K3**. To enter, submit one complete, ready-for-review pull request (PR) per project during the submission window.

SpacemiT has released the SpacemiT-EP inference plugin, the SpineKernel RISC-V kernel library and agent workflows for model adaptation and performance analysis. [Project background in Chinese](https://mp.weixin.qq.com/s/suQKbwhUj9-X3JKNQ4uSvg)

## 1. Choose a track and comment on its Issue

| Track | What to work on | Join |
| --- | --- | --- |
| [Model support](model/README.md#english) | Choose an ONNX model. Get it running with SpacemiT-EP, speed up inference or reproduce a bug. | [Model support Issue](https://github.com/spacemit-com/spacemit-open-contributions/issues?q=is%3Aissue%20in%3Atitle%20%22K3AI2026MODEL%22) |
| [Performance](performance/README.md#english) | Pick a SpineKernel or SpineTriton operator. Improve the implementation, tune tiling or find where an optimization helps. | [Performance Issue](https://github.com/spacemit-com/spacemit-open-contributions/issues?q=is%3Aissue%20in%3Atitle%20%22K3AI2026PERF%22) |

Check the track guide for test methods and evidence requirements. In the linked Issue list, open the maintainer’s post and comment with your plan, device and any cloud access needs. You can start as soon as you comment. Each task accepts multiple entries.

> I’ll use my own K1 to compare speech recognition outputs for audio clips of different lengths.

## 2. Test on K1 or K3

| Device | How to get started |
| --- | --- |
| Your own K1 or K3 | Pick either board, follow the track guide and save your test records. |
| Cloud K1 | Sign in to the [cloud platform](https://gdriscv.com/#/mainboard) and follow its instructions to request a K1. |
| Cloud K3 | Comment on the task, then [apply for 14 days of free K3 access](https://spacemit.feishu.cn/share/base/form/shrcnhvSLpG7uAK6ipLIDf328Hg). Approved applicants receive a code and instructions by email. |

For the K3 form, select `… → Copy link` on your own comment. Enter your GitHub username without `@`, the comment URL containing `#issuecomment-` and your email address. The email explains when access starts. All entries are due **13 January at 04:00 UTC**.

## 3. Submit one PR per entry

1. [Fork the repository](https://github.com/spacemit-com/spacemit-open-contributions) and create a branch from the latest `main`. Copy the [report template](TEMPLATE.md) to `ai-software-stack-co-dev-program/track/project-slug-GitHubUsername/README.md`. Replace `track` with `model` or `performance`. Teams use the submitting author's login and list each member's role in the report.
2. Describe the change, how to reproduce it and what you measured. Include small scripts or tests if helpful. Link to versioned models and large datasets. You can contribute fixes and features upstream. If you have an upstream PR, link it in your report.
3. Open your PR against `spacemit-com/spacemit-open-contributions` on `main`. On the web, switch to your branch in your fork, use **Add file → Create new file** at the root, enter the full path, paste the report, commit and select **Contribute → Open pull request**. For a draft, click **Ready for review** before the deadline. Push revisions to the same branch.

Each example shows the path followed by the PR title. Use lowercase letters, digits and hyphens in the project slug. Both devices use the event prefix `[K3-AI-2026]`.

```text
ai-software-stack-co-dev-program/model/asr-length-lin/README.md
[K3-AI-2026][model] lin/asr-length - Reproduce output drift on long audio clips

ai-software-stack-co-dev-program/performance/gemm-tiles-mei/README.md
[K3-AI-2026][performance] mei/gemm-tiles - Compare GEMM tile sizes across input shapes
```

Use a plain `Refs #NUMBER` reference so the shared Issue stays open. Replace `NUMBER` with the actual Issue number.

```markdown
Refs #NUMBER

- Contribution · I reproduced an output mismatch on long audio clips on K1 and included a minimal input and logs.
- Report · ai-software-stack-co-dev-program/model/asr-length-lin/README.md
```

## Review and prizes

Reviewers will respond on your PR. Describe your original work and provide enough K1 or K3 evidence to reproduce the finding or confirm the issue. Reproducible bugs, slowdowns and limits to an optimization are eligible.

Judges consider the problem, practical improvement, reproducibility and reuse. New applications and complex models are especially welcome in model support. Accepted reports, scripts and tests may be published with credit in the track directory.

| Award | Selection | Per entry |
| --- | --- | --- |
| Track prizes | One outstanding entry in each track | **CNY 666 after tax**, one New Year gift pack and one SpacemiT merchandise pack |
| Early submissions | Exclude the two track winners, then take the first 10 remaining eligible entries across both tracks combined | One SpacemiT merchandise pack |

Early submissions are ranked by the first time GitHub shows a complete, ready-for-review PR with the correct title, path, task reference and accessible report and evidence. A draft opened on 2 January, marked ready on 3 January and completed with logs on 5 January counts from 5 January.

Enter the same work in one track only. Team members share the prize for each winning entry. Reviewers use the version available at the deadline. You may clarify details and restore access to existing materials in the same PR afterwards.

Results will appear on this page and in the task Issues within two weeks of the deadline. Winners will be notified on their PRs. Cash prizes go to each winner’s designated bank account. Gift packs ship nationwide in China. The final notice will cover payment and shipping outside China. Winners provide payment and delivery details privately. Teams designate one member to collect their prize.
