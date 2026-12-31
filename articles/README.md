# Articles

## [From Vision and Instructions to Robot Actions: Two Emerging Paths](2026-08-03-from-vision-and-instructions-to-robot-actions/README.md)

[English](2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md) · [中文](2026-08-03-from-vision-and-instructions-to-robot-actions/README.zh-CN.md) · [Comparison diagram](2026-08-03-from-vision-and-instructions-to-robot-actions/wam-vla-two-paths-en.png) · [Primary papers](2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md#en-primary-sources)

VPP extracts the features it needs for control in one pass through a video model. DreamZero generates future video and actions together. GigaWorld-Policy can turn off its video branch altogether when the robot acts.

I compare these designs with Fast-WAM and π₀ by following the training objective, the representation passed to the action generator and the computations that remain at inference. The [five-model comparison](2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md#en-comparison) brings the two routes together.

For a closer look at continuous control, follow [π₀’s execution loop](../research/2026-08-02-pi0-vla-flow/README.en.md#en-execution-loop) from a camera observation to the next round of replanning.

[Research](../research/README.md) · [Desk research](../docs/desk-research.md) · [World Model Series](../README.md)
