# 模型支持 · Model Support

**[模型支持 · 前往 Issue #1 留言报名](https://github.com/spacemit-com/spacemit-open-contributions/issues/1)** · [English](#english) · [活动规则](../README.md) · [English rules](../README.en.md) · [作品模板 / Report template](../TEMPLATE.md)

## 选你想适配的模型

从机器人、语音识别、计算机视觉、图像超分辨率等应用场景出发，**选一个你想适配的 ONNX 模型**，在 K3 或 K1 上用 [SpacemiT-EP](https://github.com/spacemit-com/spacemit-ep) 试一试。也欢迎挑战视觉语言动作模型（VLA），或探索 SpacemiT-EP 与 llama.cpp 协同运行多模态大模型（VLM 等）。

你可以让 SpacemiT-EP 支持原本跑不通的模型，也可以在保证输出正确的前提下，让模型推理得更快。如果在适配过程中发现了 Bug，提交能够稳定复现问题的实测报告，同样可以参评。**我们尤其期待新应用场景和复杂模型的适配成果，这些探索也会是作品评选中的亮点。**

留言即可报名，例如 `【报名】适配 Whisper tiny`。需要 K3 云真机时，在留言末尾加上“申请 K3 云真机”，再[填写申请表](../README.md#cloud)。提交作品时，PR 正文首行写 `Refs #1`。

## 实测与交付

| 你想验证什么 | 报告里放什么 |
| --- | --- |
| 让原本跑不通的模型跑起来 | 模型版本、输入与预处理、改动前的现象、改动后的参考值对照 |
| 在保证输出正确的前提下缩短推理耗时 | 同一块设备、相同模型和输入下的输出校验，以及改动前后的原始计时记录 |
| 复现模型加载失败、输出异常或意外回退 | 最小输入、触发条件、预期结果与实际报错或日志。分析计算分配时附 EP 执行记录，说明哪些环节由各组件执行 |

参考[SpacemiT-EP 快速入门](https://github.com/spacemit-com/spacemit-ep/blob/main/doc/quick_start.md)和[ONNX 测试工具](https://github.com/spacemit-com/spacemit-ep/blob/main/doc/tools/onnx_test_runner/README.md)准备环境。完成后按[活动投稿示例](../README.md)提交。

## English

**[Sign up on Issue #1](https://github.com/spacemit-com/spacemit-open-contributions/issues/1)** · Start your PR description with `Refs #1`.

Choose an ONNX model and test with SpacemiT-EP on a K1 or K3. Robotics, speech recognition, computer vision and super-resolution are good starting points. You can also explore vision-language-action (VLA) models or combine SpacemiT-EP and llama.cpp to run multimodal models such as VLMs. To register, comment on the track Issue, e.g. `[Sign-up] Adapt Whisper tiny`. If you need a cloud K3, mention that in the comment and follow the [application steps](../README.en.md#cloud).

- **Adapt a model**. Include the model version, input and preprocessing steps. Describe the original behavior and compare device output with a reference after the change.
- **Speed up inference**. Check outputs first, then include raw timings before and after the change on the same device with the same model and input.
- **Reproduce a bug**. Include the minimal input or trigger, expected behavior and the actual output or error. Add an EP trace when investigating placement and identify each component’s role in a multi-component run.

Use the [SpacemiT-EP quick start](https://github.com/spacemit-com/spacemit-ep/blob/main/doc/quick_start.md) and the [ONNX test runner guide](https://github.com/spacemit-com/spacemit-ep/blob/main/doc/tools/onnx_test_runner/README.md). Submit one report through the [event’s PR process](../README.en.md). Judges are especially interested in new applications and complex models.
