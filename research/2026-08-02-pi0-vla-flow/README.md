# π₀：机器人怎样把“看懂任务”变成连续动作

<p><a href="README.zh-CN.md" title="中文完整报告"><img src="../../assets/readme/guide/report-zh-lead.svg" alt="中文完整报告" width="34%" height="42" align="top"></a><a href="README.en.md" title="Full English report"><img src="../../assets/readme/guide/english.svg" alt="Full English report" width="33%" height="42" align="top"></a><a href="SOURCES.yaml" title="来源清单"><img src="../../assets/readme/guide/sources-zh.svg" alt="来源清单" width="33%" height="42" align="top"></a></p>

**π₀ 对同一个动作块做 10 次欧拉更新，得到 50 步连续动作。** 在论文中的 50 Hz 平台上，机器人执行前 25 步，约 0.5 秒后重新观察场景并规划下一段动作。在 20 Hz 平台上，它执行前 16 步，约 0.8 秒后重新规划。

我关注的是视觉语言模型与连续控制之间的接口。PaliGemma 编码图像和指令，动作专家读取这些隐藏表示，结合关节角度、夹爪状态等信息，生成机器人可以执行的动作。

## 从训练目标到真实执行

- [条件流匹配](README.en.md#en-flow-matching)从高斯噪声与示范动作之间的插值出发，推导配对样本的目标速度 `A_t − ε`，再说明模型如何学习条件向量场。
- [欧拉积分](README.en.md#en-inference)解释如何从新采样的噪声生成动作块。[恒定速度算例](README.en.md#en-inference-no-proof)的前提是速度已知。实际模型采用 10 步，是生成质量、数值精度与计算成本之间的工程取舍。
- [执行循环](README.en.md#en-execution-loop)解释机器人为什么只执行动作块的前一部分，以及新观测如何影响下一轮控制。
- [实验结果](README.en.md#en-evidence)区分直接提示、新任务适配与复杂任务评估。直接提示实验中的五类任务均出现在预训练中，复杂任务的部分进度得分也需要与整项任务的成功率分开理解。

## 论文与公开实现

报告的公式和实验依据 [π₀ 论文 v4](https://arxiv.org/html/2410.24164v4)，早期的零样本表述可对照 [v1](https://arxiv.org/html/2410.24164v1)。

核对 [openpi](https://github.com/Physical-Intelligence/openpi) 时，可以先看[实现差异](README.en.md#en-verification)。论文中的流时间 `τ` 从 0 走到 1，报告核对的代码中 `t` 从 1 走到 0，两者满足 `t = 1 − τ`。论文的跨机器人数据接口填充到 18 维，报告记录的 `Pi0Config` 默认值为 `action_dim=32`。

<details>
<summary>项目资料与目录</summary>

- [Physical Intelligence 项目页](https://www.pi.website/blog/pi0)
- [五个机器人模型的比较](../../articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.md)
- [研究目录](../README.md)
- [World Model Series](../../README.md)

</details>
