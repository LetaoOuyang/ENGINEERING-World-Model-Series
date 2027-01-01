# Manifold and the Overseas World-Model Landscape

**Letao (Theodore) Ouyang** · Market study · Research cutoff July 14, 2026 · English and Chinese editions

<p><a href="README.en.md" title="English edition"><img src="../../assets/readme/guide/english-lead.svg" alt="English edition" width="23%" height="42" align="top"></a><a href="README.zh-CN.md" title="中文版"><img src="../../assets/readme/guide/chinese.svg" alt="中文版" width="17%" height="42" align="top"></a><a href="source-snapshot/archive/manifold-world-model-landscape/10_deck/manifold_world_model_landscape_v1_4.pptx" title="Ten-page deck"><img src="../../assets/readme/guide/slides.svg" alt="Ten-page deck" width="20%" height="42" align="top"></a><a href="MATERIALS.md" title="Materials"><img src="../../assets/readme/guide/files.svg" alt="Materials" width="21%" height="42" align="top"></a><a href="AUDIT.md" title="Checks"><img src="../../assets/readme/guide/checks.svg" alt="Checks" width="19%" height="42" align="top"></a></p>

**Decart listed its driving API preview at US$0.02 per second.** Across the five cases, public sources documented prices, access procedures, partner tests and downloadable model materials. I found no public customer confirmation of paid production use or renewal by the research cutoff.

The [final conclusions · 最终结论](source-snapshot/docs/overview/final-conclusions.md) distinguish three ways to obtain a world model outside China and set out what Manifold should test, deliver and secure rights to before scaling.

## How the five cases were chosen

The [eligibility register](source-snapshot/archive/manifold-world-model-landscape/03_universe/eligibility_register.csv) accounts for all 23 discovery leads. Nine advanced to validation, 13 fell outside the study’s scope and one was discarded. Adding Overworld brought the total to ten.

[Technical qualification](README.en.md#en-qualification) required evidence that actions, control inputs or sustained interaction had a temporally consistent effect on the modeled future state. I assessed potential competition against [Manifold’s public WorldScape record](source-snapshot/archive/manifold-world-model-landscape/02_anchor/manifold_anchor.md), then selected five cases that represented distinct risks.

| Case | Public evidence at the cutoff | What would prompt a review |
| --- | --- | --- |
| World Labs | Public pricing for Marble and the World API, with separate research on spatial memory | Independent replication of dynamic interaction or a versioned service |
| Odyssey | Documented developer access to real-time world streams | Independent, sustained use under published prices and service guarantees |
| Runway | Applications for Worlds early access and separate Robotics work on action-conditioned rollouts | Independent access and partner confirmation of production use |
| Decart | A priced driving preview with stateful controls | General availability with service, data and liability terms |
| NVIDIA Cosmos 3 | Downloadable components for self-hosted, action-conditioned prediction | A stable action runtime with independent reproduction |

The [five dossiers · 五份 Dossier](source-snapshot/archive/manifold-world-model-landscape/06_dossiers/) document the evidence for each judgment. The [watch list](source-snapshot/docs/results/watchlist.md) covers Genie 3, MIRA, Meta V-JEPA and Overworld. AMI Labs remained an early signal.

## Trace a slide to its sources

1. Find the statement in the [slide evidence map](source-snapshot/archive/manifold-world-model-landscape/08_content/slide_evidence_map.csv). It contains 63 distinct page-to-evidence mappings across the ten-page deck.
2. Follow the claim to the [evidence ledger](source-snapshot/archive/manifold-world-model-landscape/04_evidence/evidence_ledger.csv), which records 111 atomic claims.
3. Use the [source registry](source-snapshot/archive/manifold-world-model-landscape/04_evidence/sources.csv) to locate the corresponding [source card](source-snapshot/archive/manifold-world-model-landscape/04_evidence/sources/). Each of the 141 registered sources has a card recording what it supports and what remains open.
4. Compare the [competitive matrix](source-snapshot/archive/manifold-world-model-landscape/07_synthesis/competitive_matrix.csv) with the [red-team report](source-snapshot/archive/manifold-world-model-landscape/09_red_team/red_team_report.md) to see how the review affected claims about access, pilots and competition.

## Research method and checks

I used [meta prompting](README.en.md#2-method-meta-prompting) to set the rules before searching. A [20-section charter · 章程](source-snapshot/archive/manifold-world-model-landscape/01_inputs/governance/Manifold_World_Model_Research_Project_Plan_v2.0_CN.md) established the evidence standards and four approval gates. A [three-paragraph launch prompt · 启动 Prompt](source-snapshot/archive/manifold-world-model-landscape/01_inputs/governance/Manifold_Launch_Prompt_v2.0_CN.md) started the study from [three lead reports](source-snapshot/archive/manifold-world-model-landscape/01_inputs/desk_research/).

Of the 58 targeted dossier queries, 28 sought supporting evidence and 30 sought evidence against the working conclusions. The [decision log](source-snapshot/archive/manifold-world-model-landscape/00_brief/decision_log.md) records how the findings were resolved.

From this study directory, run the [published PowerShell audit](README.en.md#en-audit).

```powershell
$audit = "source-snapshot/scripts/audit"
powershell -NoProfile -File `
  "$audit/verify_repository.ps1"
```

The audit checks the five inputs, source and claim counts, queries, evidence mappings and the SHA-256 digest of the deck.

<details>
<summary>Sources and related research</summary>

- [Snapshot manifest](SOURCE-MANIFEST.sha256)
- [Source notice](source-snapshot/NOTICE.md)
- [Research](../README.md)
- [World Model Series](../../README.md)

</details>
