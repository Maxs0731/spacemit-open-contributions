# 性能优化 · Performance

[赛题 Issue / Task Issue](https://github.com/spacemit-com/spacemit-open-contributions/issues?q=is%3Aissue%20in%3Atitle%20%22K3AI2026PERF%22) · [活动规则](../README.md) · [English rules](../README.en.md) · [作品模板 / Report template](../TEMPLATE.md)

## 选你想优化的算子

从已有算子测试或真实推理任务出发，任选一个 SpineKernel 或 SpineTriton 算子。可以修改实现、调整分块参数，或测试同一项优化在哪些输入尺寸下有效。请按设备与软件版本选择可运行的实现，并在赛题 Issue 下说明算子、设备、测试计划和云真机需求。

## 实测与交付

1. 在同一块 K1 或 K3 上，对比两种实现或两组参数。固定输入、精度和线程设置，先核对计算结果。
2. 两组使用相同的预热和计时方法，每组重复测量，报告原始耗时、单位和汇总方法。测试不同形状时，每种形状各做一组前后对照。
3. 按[作品模板](../TEMPLATE.md)说明对照条件、复现方法和结果。能复现的性能回退，或能说明优化在哪些条件下有效的实测，也欢迎投稿。

[SpineKernel 单测与基准](https://github.com/spacemit-com/spine-kernel/blob/main/README.md#unit-tests-and-benchmarks) · [SpineTriton 教程（以 K3 为例）](https://github.com/spacemit-com/spine-triton-tutorial)

## English

Pick any operator from SpineKernel or SpineTriton, starting from an existing test or an inference workload. Improve the implementation, tune tiling or find which inputs benefit. Choose an implementation supported by your device and software version. Comment on the task Issue with your operator, device, test plan and any cloud access needs.

1. Compare two implementations or two sets of parameters on the same K1 or K3. Keep input, precision and thread settings fixed, and check output correctness first.
2. Use the same warm-up and timing method for both runs. Repeat the test and include raw timings, units and how you summarized the results. Compare before and after separately for each input shape.
3. Use the [report template](../TEMPLATE.md) to describe what you compared, how to reproduce it and what you measured. Reproducible slowdowns and findings about when an optimization helps are eligible.

[SpineKernel tests and benchmarks](https://github.com/spacemit-com/spine-kernel/blob/main/README.md#unit-tests-and-benchmarks) · [SpineTriton tutorial (uses K3)](https://github.com/spacemit-com/spine-triton-tutorial)
