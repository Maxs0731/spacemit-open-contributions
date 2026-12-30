# 模型支持 · Model Support

[赛题 Issue / Task Issue](https://github.com/spacemit-com/spacemit-open-contributions/issues?q=is%3Aissue%20in%3Atitle%20%22K3AI2026MODEL%22) · [活动规则](../README.md) · [English rules](../README.en.md) · [作品模板 / Report template](../TEMPLATE.md)

## 选你想适配的模型

任选一个 ONNX 模型，在 K1 或 K3 上用 SpacemiT-EP 实测。可以从机器人、语音识别、计算机视觉或图像超分辨率入手，也欢迎尝试视觉语言动作模型（VLA），或探索 SpacemiT-EP 与 llama.cpp 怎样协同运行视觉语言模型（VLM）等多模态模型。选好后，在赛题 Issue 下写明应用场景、模型、设备、测试计划和云真机需求。

## 实测与交付

| 你想验证什么 | 报告里放什么 |
| --- | --- |
| 让原本跑不通的模型跑起来 | 模型版本、输入与预处理、改动前的现象、改动后的参考值对照 |
| 在保证输出正确的前提下缩短推理耗时 | 同一块设备、相同模型和输入下的输出校验，以及改动前后的原始计时记录 |
| 复现模型加载失败、输出异常或意外回退 | 最小输入、触发条件、预期结果与实际报错或日志。分析计算分配时附 EP 执行记录，说明哪些环节由各组件执行 |

参考[SpacemiT-EP 快速入门](https://github.com/spacemit-com/spacemit-ep/blob/main/doc/quick_start.md)和[ONNX 测试工具](https://github.com/spacemit-com/spacemit-ep/blob/main/doc/tools/onnx_test_runner/README.md)准备环境。完成后按[活动投稿示例](../README.md)提交。新应用场景和复杂模型是本赛道评选关注的方向。

## English

Choose an ONNX model and test with SpacemiT-EP on a K1 or K3. Robotics, speech recognition, computer vision and super-resolution are good starting points. You can also explore vision-language-action (VLA) models or combine SpacemiT-EP and llama.cpp to run multimodal models such as VLMs. Comment on the task Issue with your use case, model, device, test plan and any cloud access needs.

- **Adapt a model**. Include the model version, input and preprocessing steps. Describe the original behavior and compare device output with a reference after the change.
- **Speed up inference**. Check outputs first, then include raw timings before and after the change on the same device with the same model and input.
- **Reproduce a bug**. Include the minimal input or trigger, expected behavior and the actual output or error. Add an EP trace when investigating placement and identify each component’s role in a multi-component run.

Use the [SpacemiT-EP quick start](https://github.com/spacemit-com/spacemit-ep/blob/main/doc/quick_start.md) and the [ONNX test runner guide](https://github.com/spacemit-com/spacemit-ep/blob/main/doc/tools/onnx_test_runner/README.md). Submit one report through the [event’s PR process](../README.en.md). Judges are especially interested in new applications and complex models.
