<p align="center"><img src="assets/cover.webp" alt="Cover: World Model Series" width="100%"></p>

# World Model Series

**Letao (Theodore) Ouyang** · Technology and strategy research · July – August 2026 · English and Chinese editions

[Where the future enters](articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md) · [π₀](research/2026-08-02-pi0-vla-flow/README.en.md) · [The overseas world-model market](research/2026-08-03-manifold-world-model-landscape/README.en.md) · [Research route](docs/research-route.md) · [Desk research](docs/desk-research.md)

**GigaWorld-Policy learns from future video and can switch off its video branch at deployment.** I compared five robot policies to find out where prediction enters the process of generating an action and how much of that work remains when the robot runs.

For Manifold, I studied how world-model developers outside China deliver their systems. I found publicly priced APIs, access by application and components customers could host themselves. Across the five cases, I found no public statement from a customer confirming paid production use by July 14, 2026.

## Where the future enters

<p align="center"><img src="assets/future-spectrum.png" alt="Five robot policies ordered by their use of future visual prediction, from direct action generation in π₀ to joint video and action generation in DreamZero" width="100%"></p>

The labels *vision-language-action model* and *world-action model* leave three questions open. What is the model trained to predict? What representation reaches the action generator? Which computations remain active at deployment?

π₀ generates actions directly from the current observation and instruction. GigaWorld-Policy also learns to predict future video. A causal mask lets predicted actions guide video generation while keeping future video tokens out of the action prediction path.

Fast-WAM retains a world encoder that processes the current observation once. VPP extracts predictive visual features in one pass through a video model. DreamZero generates future video and actions jointly.

To compare their speed, I would measure median and 95th-percentile end-to-end latency on matched hardware, recording the command rate and replanning interval.

[中文全文](articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.zh-CN.md) · [Comparison diagram](articles/2026-08-03-from-vision-and-instructions-to-robot-actions/wam-vla-two-paths-en.png) · [Five primary papers](articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md#en-primary-sources)

## How π₀ turns an instruction into motion

<p align="center"><img src="assets/pi0-loop.png" alt="The π₀ execution loop generates a 50-action chunk with ten flow updates, executes 16 actions at 20 Hz or 25 at 50 Hz, then observes the scene again and replans" width="100%"></p>

When a robot clears a table, recognizing a cup and controlling a gripper draw on different kinds of knowledge. In π₀, the action expert reads PaliGemma’s hidden representations of the scene and instruction alongside the robot’s joint and gripper state. I see this interface between general semantic knowledge and continuous control as π₀’s most reusable design choice.

Ten Euler updates turn a block of Gaussian noise into one 50-step action chunk. On the platforms described in the paper, the robot executes the first 16 actions at 20 Hz or the first 25 at 50 Hz. It observes the scene again after roughly 0.8 or 0.5 seconds, respectively, and replans.

[中文报告](research/2026-08-02-pi0-vla-flow/README.zh-CN.md) · [π₀ paper](https://arxiv.org/html/2410.24164v4) · [Flow-matching derivation](research/2026-08-02-pi0-vla-flow/README.en.md#en-flow-matching) · [openpi](https://github.com/Physical-Intelligence/openpi)

## The overseas world-model market

<p align="center"><img src="assets/decision-funnel.png" alt="The study began with 23 leads and assessed ten cases, selecting five for detailed study, four to watch and one early signal. Each published conclusion links back to claims and sources." width="100%"></p>

Nine of the 23 discovery leads advanced to validation. Adding Overworld brought the total to ten. I selected five cases to examine distinct competitive risks for Manifold.

World Labs offers spatial-world products, Odyssey streams interactive worlds, Runway extends a content platform into robotics, Decart prices a driving API, and NVIDIA Cosmos 3 provides components customers can host themselves.

My recommendation for Manifold is to define what each product or service delivers, agree on shared tests for action fidelity, persistent state, collision behavior, latency and total cost, and settle data, model-improvement and deployment rights before scaling.

[中文报告](research/2026-08-03-manifold-world-model-landscape/README.zh-CN.md) · [Ten-page deck](research/2026-08-03-manifold-world-model-landscape/source-snapshot/archive/manifold-world-model-landscape/10_deck/manifold_world_model_landscape_v1_4.pptx) · [Dossiers, evidence and checks](research/2026-08-03-manifold-world-model-landscape/README.md)

## How the series was built

Before the first market search, I wrote a [research charter](research/2026-08-03-manifold-world-model-landscape/source-snapshot/archive/manifold-world-model-landscape/01_inputs/governance/Manifold_World_Model_Research_Project_Plan_v2.0_CN.md) that set evidence standards and four approval gates. A review of the dossiers changed the framework itself. I made every judgment about competitive overlap conditional on Manifold’s public WorldScape record.

The [research route](docs/research-route.md) and [diagram](assets/route.webp) trace that revision and the decisions behind all three works. The [desk research](docs/desk-research.md) connects the [article](articles/README.md) and [both reports](research/README.md) to the papers and market evidence they draw on.

## Citation

Letao (Theodore) Ouyang, *World Model Series* (2026),
<https://github.com/LetaoOuyang/ENGINEERING-World-Model-Series/blob/main/articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md>.
See [CITATION.cff](CITATION.cff).

[theodore.oy2025@gmail.com](mailto:theodore.oy2025@gmail.com) · [10@alumni.duke.edu](mailto:10@alumni.duke.edu)

© Letao (Theodore) Ouyang. All rights reserved.
