# 从视觉与指令到机器人动作：两条正在形成的路径

<p><a href="README.zh-CN.md" title="中文完整文章"><img src="../../assets/readme/guide/article-zh-lead.svg" alt="中文完整文章" width="34%" height="42" align="top"></a><a href="README.en.md" title="Full English article"><img src="../../assets/readme/guide/english.svg" alt="Full English article" width="33%" height="42" align="top"></a><a href="wam-vla-two-paths-en.png" title="路线比较图"><img src="../../assets/readme/guide/comparison-zh.svg" alt="路线比较图" width="33%" height="42" align="top"></a></p>

**机器人可以在训练时学习预测未来画面，部署时只生成动作。** Fast-WAM 和 GigaWorld-Policy 都省去了部署时的未来视频生成，但两者保留的计算不同。

我从三个问题入手比较五个模型。训练时预测什么？动作生成器读到什么表示？机器人实际运行时，哪些计算仍然保留？

## 五个模型的动作生成路径

| 原始论文 | 部署时如何生成动作 |
| --- | --- |
| [π₀](https://arxiv.org/abs/2410.24164) | 动作专家读取视觉语言模型的隐藏表示，结合机器人自身状态生成连续动作。 |
| [GigaWorld-Policy](https://arxiv.org/abs/2603.17240) | 因果注意力掩码使动作预测独立于未来视频，部署时可以关闭视频分支。 |
| [Fast-WAM](https://arxiv.org/abs/2603.16666) | 当前观测经过世界编码器的一次前向计算，得到供动作专家使用的隐表示。 |
| [VPP](https://arxiv.org/abs/2412.14803) | 视频模型通过一次前向计算提取预测性视觉特征，经 Video Former 压缩后交给扩散策略。 |
| [DreamZero](https://arxiv.org/abs/2602.15922) | 在同一个生成过程中联合预测未来视频与机器人动作。 |

[英文原文的对照分析](README.en.md#en-comparison)解释了这些设计如何影响推理时的计算与内存需求。文章依据截至 2026 年 7 月 29 日可查的[论文版本](README.en.md#en-primary-sources)。

<details>
<summary>相关研究与目录</summary>

- [π₀ 专题研究](../../research/2026-08-02-pi0-vla-flow/README.md)
- [文章目录](../README.md)
- [World Model Series](../../README.md)

</details>
