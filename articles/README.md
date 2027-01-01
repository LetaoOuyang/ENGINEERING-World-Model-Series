# Articles

## [From Vision and Instructions to Robot Actions: Two Emerging Paths](2026-08-03-from-vision-and-instructions-to-robot-actions/README.md)

<p><a href="2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md" title="English"><img src="../assets/readme/guide/english-lead.svg" alt="English" width="25%" height="42" align="top"></a><a href="2026-08-03-from-vision-and-instructions-to-robot-actions/README.zh-CN.md" title="中文"><img src="../assets/readme/guide/chinese.svg" alt="中文" width="17%" height="42" align="top"></a><a href="2026-08-03-from-vision-and-instructions-to-robot-actions/wam-vla-two-paths-en.png" title="Comparison diagram"><img src="../assets/readme/guide/diagram.svg" alt="Comparison diagram" width="31%" height="42" align="top"></a><a href="2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md#en-primary-sources" title="Primary papers"><img src="../assets/readme/guide/papers.svg" alt="Primary papers" width="27%" height="42" align="top"></a></p>

VPP extracts the features it needs for control in one pass through a video model. DreamZero generates future video and actions together. GigaWorld-Policy can turn off its video branch altogether when the robot acts.

I compare these designs with Fast-WAM and π₀ by following the training objective, the representation passed to the action generator and the computations that remain at inference. The [five-model comparison](2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md#en-comparison) brings the two routes together.

For a closer look at continuous control, follow [π₀’s execution loop](../research/2026-08-02-pi0-vla-flow/README.en.md#en-execution-loop) from a camera observation to the next round of replanning.

<details>
<summary>More from the series</summary>

- [Research](../research/README.md)
- [Desk research](../docs/desk-research.md)
- [World Model Series](../README.md)

</details>
