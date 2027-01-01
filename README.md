<p align="center"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/ENGINEERING-World-Model-Series/main/assets/cover-mobile.webp"><img src="assets/cover.webp" alt="Cover: World Model Series" width="100%"></picture></p>

# World Model Series

**Letao (Theodore) Ouyang** · Technology and strategy research · July – August 2026 · English and Chinese editions

<p><a href="articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md" title="Where the future enters"><img src="assets/readme/five-policies.svg" alt="Where the future enters" width="38%" height="48" align="top"></a><a href="research/2026-08-02-pi0-vla-flow/README.en.md" title="π₀"><img src="assets/readme/pi0.svg" alt="π₀" width="21%" height="48" align="top"></a><a href="research/2026-08-03-manifold-world-model-landscape/README.en.md" title="The overseas world-model market"><img src="assets/readme/market-study.svg" alt="The overseas world-model market" width="41%" height="48" align="top"></a></p>

**GigaWorld-Policy learns from future video and can switch off its video branch at deployment.** I compared five robot policies to find out where prediction enters the process of generating an action and how much of that work remains when the robot runs.

For Manifold, I studied how world-model developers outside China deliver their systems. I found publicly priced APIs, access by application and components customers could host themselves. Across the five cases, I found no public statement from a customer confirming paid production use by July 14, 2026.

<p><a name="research-map"></a><a href="docs/research-route.md" title="Follow the complete argument"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/ENGINEERING-World-Model-Series/main/assets/readme/research-map-mobile.svg"><img src="assets/readme/research-map.svg" alt="Where does the prediction enter? GigaWorld-Policy can disable its video branch when the robot runs. Separate training signals from runtime costs. At 20 Hz, π₀ executes 16 of 50 planned steps before observing again. Compare the time to replan on matched hardware. I found priced APIs but no public customer confirmation of paid production use. Track access and adoption separately. I would put planning and critique beside a fast control loop, then measure end-to-end latency." width="100%" align="top"></picture></a><br>
<a href="https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=world-models&amp;step=A5#path" title="Trace the decision in the interactive atlas"><img src="assets/readme/atlas.svg" alt="Explore the interactive atlas · Reassessing a pilot" width="54%" height="66" align="top"></a><a href="#argument-network" title="Full research map · 32 steps and 32 connections"><img src="assets/readme/outline.svg" alt="Full research map · 32 steps and 32 connections" width="46%" height="66" align="top"></a></p>

## Where the future enters

<p align="center"><img src="assets/future-spectrum.png" alt="Five robot policies ordered by their use of future visual prediction, from direct action generation in π₀ to joint video and action generation in DreamZero" width="100%"></p>

The labels *vision-language-action model* and *world-action model* leave three questions open. What is the model trained to predict? What representation reaches the action generator? Which computations remain active at deployment?

π₀ generates actions directly from the current observation and instruction. GigaWorld-Policy also learns to predict future video. A causal mask lets predicted actions guide video generation while keeping future video tokens out of the action prediction path.

Fast-WAM retains a world encoder that processes the current observation once. VPP extracts predictive visual features in one pass through a video model. DreamZero generates future video and actions jointly.

To compare their speed, I would measure median and 95th-percentile end-to-end latency on matched hardware, recording the command rate and replanning interval.

<p><a href="articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.zh-CN.md" title="中文全文"><img src="assets/readme/guide/article-zh.svg" alt="中文全文" width="26%" height="42" align="top"></a><a href="articles/2026-08-03-from-vision-and-instructions-to-robot-actions/wam-vla-two-paths-en.png" title="Comparison diagram"><img src="assets/readme/guide/comparison.svg" alt="Comparison diagram" width="40%" height="42" align="top"></a><a href="articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md#en-primary-sources" title="Five primary papers"><img src="assets/readme/guide/papers.svg" alt="Five primary papers" width="34%" height="42" align="top"></a></p>

## How π₀ turns an instruction into motion

<p align="center"><img src="assets/pi0-loop.png" alt="The π₀ execution loop generates a 50-action chunk with ten flow updates, executes 16 actions at 20 Hz or 25 at 50 Hz, then observes the scene again and replans" width="100%"></p>

When a robot clears a table, recognizing a cup and controlling a gripper draw on different kinds of knowledge. In π₀, the action expert reads PaliGemma’s hidden representations of the scene and instruction alongside the robot’s joint and gripper state. I see this interface between general semantic knowledge and continuous control as π₀’s most reusable design choice.

Ten Euler updates turn a block of Gaussian noise into one 50-step action chunk. On the platforms described in the paper, the robot executes the first 16 actions at 20 Hz or the first 25 at 50 Hz. It observes the scene again after roughly 0.8 or 0.5 seconds, respectively, and replans.

<p><a href="research/2026-08-02-pi0-vla-flow/README.zh-CN.md" title="中文报告"><img src="assets/readme/guide/report-zh.svg" alt="中文报告" width="25%" height="42" align="top"></a><a href="https://arxiv.org/html/2410.24164v4" title="π₀ paper"><img src="assets/readme/guide/pi0-paper.svg" alt="π₀ paper" width="23%" height="42" align="top"></a><a href="research/2026-08-02-pi0-vla-flow/README.en.md#en-flow-matching" title="Flow-matching derivation"><img src="assets/readme/guide/derivation.svg" alt="Flow-matching derivation" width="29%" height="42" align="top"></a><a href="https://github.com/Physical-Intelligence/openpi" title="openpi"><img src="assets/readme/guide/openpi.svg" alt="openpi" width="23%" height="42" align="top"></a></p>

## The overseas world-model market

<p align="center"><img src="assets/decision-funnel.png" alt="The study began with 23 leads and assessed ten cases, selecting five for detailed study, four to watch and one early signal. Each published conclusion links back to claims and sources." width="100%"></p>

Nine of the 23 discovery leads advanced to validation. Adding Overworld brought the total to ten. I selected five cases to examine distinct competitive risks for Manifold.

World Labs offers spatial-world products, Odyssey streams interactive worlds, Runway extends a content platform into robotics, Decart prices a driving API, and NVIDIA Cosmos 3 provides components customers can host themselves.

My recommendation for Manifold is to define what each product or service delivers, agree on shared tests for action fidelity, persistent state, collision behavior, latency and total cost, and settle data, model-improvement and deployment rights before scaling.

<p><a href="research/2026-08-03-manifold-world-model-landscape/README.zh-CN.md" title="中文报告"><img src="assets/readme/guide/report-zh.svg" alt="中文报告" width="30%" height="42" align="top"></a><a href="research/2026-08-03-manifold-world-model-landscape/source-snapshot/archive/manifold-world-model-landscape/10_deck/manifold_world_model_landscape_v1_4.pptx" title="Ten-page deck"><img src="assets/readme/guide/slides.svg" alt="Ten-page deck" width="34%" height="42" align="top"></a><a href="research/2026-08-03-manifold-world-model-landscape/README.md" title="Dossiers, evidence and checks"><img src="assets/readme/guide/evidence.svg" alt="Dossiers, evidence and checks" width="36%" height="42" align="top"></a></p>

## How the series was built

Before the first market search, I wrote a [research charter](research/2026-08-03-manifold-world-model-landscape/source-snapshot/archive/manifold-world-model-landscape/01_inputs/governance/Manifold_World_Model_Research_Project_Plan_v2.0_CN.md) that set evidence standards and four approval gates. A review of the dossiers changed the framework itself. I made every judgment about competitive overlap conditional on Manifold’s public WorldScape record.

<p><a name="argument-network"></a><a href="assets/route.webp"><picture><source media="(max-width: 645px), (min-width: 768px) and (max-width: 961px)" srcset="https://raw.githubusercontent.com/LetaoOuyang/ENGINEERING-World-Model-Series/main/assets/readme/network.svg"><img src="assets/route.webp" alt="Where does the prediction enter? The full network links 32 steps of the argument. The accompanying research notes explain each connection." width="100%"></picture></a></p>

[Read the reasoning behind each connection](docs/research-route.md) · [Explore the interactive map](https://theodore-ouyang-research-atlas.jiligualapiqiu.chatgpt.site/?study=world-models&view=map#path)

The [research route](docs/research-route.md) and [diagram](assets/route.webp) trace that revision and the decisions behind all three works. The [desk research](docs/desk-research.md) connects the [article](articles/README.md) and [both reports](research/README.md) to the papers and market evidence they draw on.

## Citation

Letao (Theodore) Ouyang, [*World Model Series*](https://github.com/LetaoOuyang/ENGINEERING-World-Model-Series/blob/main/articles/2026-08-03-from-vision-and-instructions-to-robot-actions/README.en.md) (2026).
See [CITATION.cff](CITATION.cff).

<p align="center"><sub><a href="mailto:theodore.oy2025@gmail.com">theodore.oy2025@gmail.com</a> · <a href="mailto:10@alumni.duke.edu">10@alumni.duke.edu</a></sub></p>

© Letao (Theodore) Ouyang. All rights reserved.
