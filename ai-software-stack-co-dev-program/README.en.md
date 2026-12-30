# SpacemiT AI Software Stack Co-Development Program

[中文规则](README.md) · [Report template](TEMPLATE.md) · [Browse entries](https://github.com/spacemit-com/spacemit-open-contributions/pulls?q=is%3Apr%20%28in%3Atitle%20%22%E8%BF%9B%E8%BF%AD%E6%97%B6%E7%A9%BA%20AI%20%E8%BD%AF%E4%BB%B6%E6%A0%88%E5%85%B1%E5%BB%BA%E8%AE%A1%E5%88%92%22%20OR%20in%3Atitle%20%22K3-AI-2026%22%29) · [Repository](../README.md)

**30 December 2026, 04:00 UTC to 13 January 2027, 04:00 UTC** (12:00 Beijing time on both dates).

Individuals and teams worldwide can submit in English or Chinese. Choose a track, test on **a K1 or K3**, and submit one pull request (PR) per entry.

## 1. Choose a track and sign up

| Comment to sign up | What you can work on |
| --- | --- |
| **[Model support · Issue #1](https://github.com/spacemit-com/spacemit-open-contributions/issues/1)** | Use SpacemiT-EP to run an ONNX model, speed up inference or reproduce a bug. [Model testing and review criteria](model/README.md#english) |
| **[Performance optimization · Issue #2](https://github.com/spacemit-com/spacemit-open-contributions/issues/2)** | Improve an operator in SpineKernel or SpineTriton, tune tile sizes or test when an optimization helps. [Operator testing and review criteria](performance/README.md#english) |

**Comment on the issue for your track to sign up. You can start right away.** Name the model, operator or problem you want to work on. Each track welcomes multiple participants. For teams, the person submitting the PR should comment.

- Model support example　`[Sign-up] Adapt Whisper tiny`
- Performance optimization example　`[Sign-up] Compare GEMM tile sizes`

If you need a cloud K3, add “Requesting a cloud K3” to your comment and follow the steps below. The organizers update the progress table using sign-up comments and PRs.

SpacemiT has released the SpacemiT-EP inference plugin, the SpineKernel RISC-V kernel library and agent workflows for model adaptation and performance analysis. [Project background in Chinese](https://mp.weixin.qq.com/s/suQKbwhUj9-X3JKNQ4uSvg)

## 2. Test on K1 or K3

<a name="cloud"></a>

| Device | How to get started |
| --- | --- |
| Your own K1 or K3 | Pick either board, follow the track guide and save your test records. |
| Cloud K1 | Sign in to the [cloud platform](https://gdriscv.com/#/mainboard) and follow its instructions to request a K1. |
| Cloud K3 | Comment on your track’s issue, then [apply for 14 days of free K3 access](https://spacemit.feishu.cn/share/base/form/shrcnhvSLpG7uAK6ipLIDf328Hg). Approved applicants receive a code and instructions by email. |

For the K3 form, select `… → Copy link` on your own comment. Enter your GitHub username without `@`, the comment URL containing `#issuecomment-` and your email address. The email explains when access starts. All entries are due **13 January at 04:00 UTC**.

## 3. Submit one PR per entry

1. [Fork the repository](https://github.com/spacemit-com/spacemit-open-contributions) and create a branch from the latest `main`. Copy the [report template](TEMPLATE.md) to `ai-software-stack-co-dev-program/track/project-slug-GitHubUsername/README.md`. Replace `track` with `model` or `performance`. Teams use the submitting author's login and list each member's role in the report.
2. **Complete every field in the template.** In Results, fill in the items that apply to your entry. You can add scripts, tests, charts or a demo video. Link to versioned models and large datasets. You can contribute fixes and features upstream. If you have an upstream PR, link it in your report.
3. Open your PR against `spacemit-com/spacemit-open-contributions` on `main`. Start your PR description with `Refs #1` for model support or `Refs #2` for performance optimization. On the web, switch to your branch in your fork, use **Add file → Create new file** at the root, enter the full path, paste the report, commit and select **Contribute → Open pull request**. For a draft, click **Ready for review** before the deadline. Push revisions to the same branch.

Each example shows the report path, PR title and PR description, in that order. Keep the track prefix in brackets exactly as shown, including the Chinese text for model support. Keep the `Refs` line and replace the project slug, GitHub username and contribution details. Use lowercase letters, digits and hyphens in the slug.

### [Model support · Issue #1](https://github.com/spacemit-com/spacemit-open-contributions/issues/1)

```text
ai-software-stack-co-dev-program/model/asr-length-lin/README.md
[进迭时空 AI 软件栈共建计划][模型支持赛道] asr-length - Reproduce an output mismatch on long audio clips
```

```markdown
Refs #1

- Contribution · I reproduced an output mismatch on long audio clips on K1 and included a minimal input and logs.
- Report · ai-software-stack-co-dev-program/model/asr-length-lin/README.md
```

### [Performance optimization · Issue #2](https://github.com/spacemit-com/spacemit-open-contributions/issues/2)

```text
ai-software-stack-co-dev-program/performance/gemm-tiles-mei/README.md
[K3-AI-2026][performance] mei/gemm-tiles - Compare GEMM tile sizes across input shapes
```

```markdown
Refs #2

- Contribution · I compared two GEMM tiling configurations on K3 and reproduced a slowdown on small matrices. I included correctness checks and individual timings.
- Report · ai-software-stack-co-dev-program/performance/gemm-tiles-mei/README.md
```

## Review and prizes

Reviewers will respond on your PR. Describe your original work and provide enough K1 or K3 evidence to reproduce the finding or confirm the issue. Reproducible bugs, slowdowns and limits to an optimization are eligible.

Judges consider the problem, practical improvement, reproducibility and reuse. New applications and complex models are especially welcome in model support. Accepted reports, scripts and tests may be published with credit in the track directory.

| Award | Selection | Per entry |
| --- | --- | --- |
| Track prizes | One outstanding entry in each track | **CNY 666 after tax**, one New Year gift pack and one SpacemiT merchandise pack |
| Early submissions | Exclude the two track winners, then take the first 10 remaining eligible entries across both tracks combined | One SpacemiT merchandise pack |

For the early submission prizes, we use the time when your PR is first ready for review and complete. It must have the correct title, report path and issue reference, with a report and evidence that reviewers can access. A draft opened on 2 January, marked ready on 3 January and completed with logs on 5 January counts from 5 January.

Enter the same work in one track only. Team members share the prize for each winning entry. Reviewers use the version available at the deadline. You may clarify details and restore access to existing materials in the same PR afterwards.

Results will appear on this page and in the task Issues within two weeks of the deadline. Winners will be notified on their PRs. Cash prizes go to each winner’s designated bank account. Gift packs ship nationwide in China. The final notice will cover payment and shipping outside China. Winners provide payment and delivery details privately. Teams designate one member to collect their prize.

## Questions and discussion

Scan the QR code to join the event’s WeChat group for announcements, key dates and help with topic selection, setup, testing and submission.

<img src="wechat-group.jpg" alt="SpacemiT AI Software Stack Co-Development Program WeChat group QR code" width="200">
