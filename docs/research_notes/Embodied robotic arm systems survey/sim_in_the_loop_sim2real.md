# Sim-in-the-loop for LLM/VLM/VLA robotic-arm manipulation (2022–2026)

Slice: the "Simulation" stage of the reference pipeline (Human instruction → LLM/VLM/VLA → **Simulation** → Real robot, with a correction loop). Baseline: SHRIMP (LLM plan → Isaac Sim digital-twin preview and edit → real Franka).

Checked on 2026-11-26. Citation counts are from the Semantic Scholar Graph API (batch endpoint) on 2026-11-26. Venue status comes from the arXiv `comments`/`journal_ref` fields, S2 venue/DOI metadata, dblp, and web search. Where they disagree, this is noted. Thresholds used: ≥50 citations for 2022–23, ≥15 for 2024, ≥5 for 2025, any non-trivial uptake for 2026.

## Phase 1: Raw candidate list (title/abstract relevance only)

Sources: my seed knowledge; Semantic Scholar "cited-by" lists of Scaling Up and Distilling Down (2307.14535), GenSim (2310.01361), RoboGen (2311.01455) and Eureka (2310.12931), 1,431 unique citing papers keyword-filtered; and web searches on plan verification, digital-twin preview and simulate-before-act.

| # | Title | Year | arXiv | Sub-theme |
|---|---|---|---|---|
| 1 | Scaling Up and Distilling Down: Language-Guided Robot Skill Acquisition | 2023 | 2307.14535 | LLM→sim data→distill→real (seed) |
| 2 | Plan-Seq-Learn: Language Model Guided RL for Solving Long Horizon Robotics Tasks | 2024 | 2405.01534 | LLM plan + sim RL (seed) |
| 3 | GenSim: Generating Robotic Simulation Tasks via LLMs | 2023 | 2310.01361 | LLM-generated sim tasks |
| 4 | GenSim2: Scaling Robot Data Generation with Multi-modal and Reasoning LLMs | 2024 | 2410.03645 | LLM/MLLM-generated sim tasks + sim2real |
| 5 | RoboGen: Towards Unleashing Infinite Data for Automated Robot Learning via Generative Simulation | 2023 | 2311.01455 | LLM-generated tasks/scenes/rewards |
| 6 | Eureka: Human-Level Reward Design via Coding LLMs | 2023 | 2310.12931 | LLM reward code |
| 7 | DrEureka: Language Model Guided Sim-To-Real Transfer | 2024 | 2406.01967 | LLM reward + domain randomisation for sim2real |
| 8 | Text2Reward: Reward Shaping with Language Models for RL | 2023 | 2309.11489 | LLM reward code |
| 9 | Language to Rewards for Robotic Skill Synthesis (L2R) | 2023 | 2306.08647 | LLM reward → MPC in sim → real |
| 10 | RoboGSim: A Real2Sim2Real Robotic Gaussian Splatting Simulator | 2024 | 2411.11839 | real2sim2real (3DGS) |
| 11 | RialTo: Reconciling Reality through Simulation (real-to-sim-to-real) | 2024 | 2403.03949 | real2sim2real digital twin |
| 12 | URDFormer: Constructing Articulated Simulation Environments from Real-World Images | 2024 | 2405.11656 | real2sim scene generation |
| 13 | ACDC: Automated Creation of Digital Cousins for Robust Policy Learning | 2024 | 2410.07408 | real2sim digital cousins |
| 14 | Video2Policy: Scaling up Manipulation Tasks in Simulation through Internet Videos | 2025 | 2502.09886 | video→sim tasks + LLM reward |
| 15 | ManipGen: Local Policies Enable Zero-shot Long-horizon Manipulation | 2024 | 2410.22332 | VLM plan + sim-trained local policies → real |
| 16 | MimicGen | 2023 | 2310.17596 | sim data generation |
| 17 | DexMimicGen | 2024 | 2410.24185 | sim data generation |
| 18 | SkillMimicGen | 2024 | 2410.18907 | sim data generation |
| 19 | Gen2Sim: Scaling up Robot Learning in Simulation with Generative Models | 2023 | 2310.18308 | LLM tasks/rewards + generated assets |
| 20 | Holodeck: Language Guided Generation of 3D Embodied AI Environments | 2023 | 2312.09067 | LLM scene generation (navigation) |
| 21 | RoboVerse: Unified Platform, Dataset and Benchmark | 2025 | 2504.18904 | platform/benchmark |
| 22 | ManiSkill3 | 2024 | 2410.00425 | simulator/benchmark |
| 23 | Real-is-Sim: Bridging the Sim-to-Real Gap with a Dynamic Digital Twin | 2025 | 2504.03597 | always-on digital twin |
| 24 | SIMPLER: Evaluating Real-World Robot Manipulation Policies in Simulation | 2024 | 2405.05941 | sim evaluation of VLAs |
| 25 | RoboCasa | 2024 | 2406.02523 | LLM-assisted sim benchmark |
| 26 | Real2Code: Reconstruct Articulated Objects via Code Generation | 2024 | 2406.08474 | LLM code → articulated twin |
| 27 | Articulate-Anything | 2024 | 2410.13882 | VLM → articulated twin |
| 28 | RoboTwin (early version) | 2024 | 2409.02920 | generative digital twins, dual-arm |
| 29 | RoboTwin 2.0 | 2025 | 2506.18088 | MLLM code-gen data generator + benchmark |
| 30 | Re³Sim: High-Fidelity Simulation Data via 3D-Photorealistic Real-to-Sim | 2025 | 2502.08645 | real2sim2real |
| 31 | Real2Render2Real | 2025 | 2505.09601 | render-only data generation |
| 32 | DemoGen | 2025 | 2502.16932 | synthetic demo editing |
| 33 | CyberDemo | 2024 | 2402.14795 | sim-augmented human demos |
| 34 | Sim-and-Real Co-Training: A Simple Recipe | 2025 | 2503.24361 | sim+real co-training |
| 35 | RoboPoint | 2024 | 2406.10721 | VLM trained on procedurally generated sim data |
| 36 | Manipulate-Anything | 2024 | 2406.18915 | VLM generates demos (sim + real) |
| 37 | LLM3: LLM-based TAMP with Motion Failure Reasoning | 2024 | 2403.11552 | LLM plan checked by motion planner in sim |
| 38 | Video Language Planning (VLP) | 2023 | 2310.10625 | video world model previews VLM plans |
| 39 | UniSim: Learning Interactive Real-World Simulators | 2023 | 2310.06114 | learned simulator |
| 40 | GraspVLA | 2025 | 2505.03233 | VLA pre-trained on synthetic sim data |
| 41 | SplatSim | 2024 | 2409.10161 | 3DGS sim2real |
| 42 | GRS: Generating Robotic Simulation Tasks from Real-World Images | 2024 | 2410.15536 | VLM real2sim task gen |
| 43 | RoboPearls: Editable Video Simulation | 2025 | 2506.22756 | LLM-edited video sim |
| 44 | GenManip | 2025 | 2506.10966 | LLM-driven sim benchmark |
| 45 | Ctrl-World: Controllable Generative World Model | 2025 | 2510.10125 | world model to evaluate/improve VLA |
| 46 | VLA-RL | 2025 | 2505.18719 | sim RL for VLA |
| 47 | SimpleVLA-RL | 2025 | 2509.09674 | sim RL for VLA |
| 48 | Scalable Real2Sim: Physics-Aware Asset Generation | 2025 | 2503.00370 | real2sim assets |
| 49 | PhyPlan | 2024 | 2402.15767 | physics sim-informed planning |
| 50 | PhysWorld: Robot Learning from a Physical World Model | 2025 | 2511.07416 | video gen → physical world model → RL → real |
| 51 | IKER: Real-to-Sim-to-Real with VLM-Generated Iterative Keypoint Rewards | 2025 | 2502.08643 | VLM reward → sim RL → real loop |
| 52 | SIMPACT: Simulation-Enabled Action Planning using VLMs | 2025 | 2512.05955 | VLM plans verified/refined in sim before real |
| 53 | CoEnv / CoEx: Code-Driven Exploration in Real-to-Sim Digital Twins | 2026 | 2604.05484 | coding agent verifies in twin → real |
| 54 | AntiGrounding | 2025 | 2506.12374 | twin-validated VLM trajectory selection |
| 55 | VPTwin: Real-Sim-Real Video Prediction | 2026 | 2609.33104 | twin-anchored world model verifies VLM actions |
| 56 | PerceptTwin: Semantic Scene Reconstruction for Iterative LLM Planning and Verification | 2026 | 2606.04226 | perception→sim twin verifies LLM plans |
| 57 | Verify2Act | 2026 | 2611.25243 | latent world model verifies VLM plans |
| 58 | VerifLM | 2026 | 2611.03268 | parallel-world sim verification of goal poses |
| 59 | DREAM: Deployment-Time Demonstration Generation via Real-to-Sim | 2026 | 2608.29078 | real2sim data for VLA fine-tune |
| 60 | Agentic Neuro-Symbolic Planning ... Industrial Robotics with Digital Twins | 2026 | 2606.08214 | LLM plan + Unity twin human preview |
| 61 | PRISM: Protocol Refinement through Intelligent Simulation Modeling | 2026 | 2601.05356 | LLM lab-protocol twin validation |
| 62 | TRANSIC: Sim-to-Real Transfer by Learning from Online Correction | 2024 | 2405.10315 | sim2real + human correction loop |
| 63 | ReBot: Real-to-Sim-to-Real Robotic Video Synthesis | 2025 | 2503.14526 | real2sim2real data for VLAs |
| 64 | AnyTask | 2025 | 2512.17853 | LLM task + data generation → sim2real |
| 65 | Blox-Net | 2024 | 2409.17126 | VLM design + physics-sim check → real assembly |
| 66 | DreamGen | 2025 | 2505.12705 | video world model data |
| 67 | Real-Time Verification of Embodied Reasoning for Generative Skill Acquisition | 2025 | 2505.11175 | verification model for LLM skill gen |
| 68 | ArticuBot | 2025 | 2503.03045 | large-scale sim data → real |
| 69 | RoboScript | 2024 | 2402.14623 | LLM code across sim and real |
| 70 | HumanoidGen | 2025 | 2507.00833 | LLM data gen, bimanual |
| 71 | Simulation-Guided Fine-Tuning (SGFT) | 2025 | 2502.02705 | sim-guided real RL |
| 72 | SimLauncher | 2025 | 2507.04452 | sim-bootstrapped real RL |
| 73 | RoboSnap | 2026 | 2607.06699 | one-shot real2sim scene |
| 74 | Real2Gym | 2026 | 2609.37089 | video → gyms → robot |
| 75 | GPC: Inference-Time Enhancement via Predictive World Modeling | 2025 | 2502.00622 | world-model preview of policy actions |
| 76 | Prompting with the Future: Open-World MPC with Interactive Digital Twins | 2025 | (ID not verified) | VLM + twin MPC (found via SIMPACT) |

## Phase 2: Quality filter

Pipeline stage codes: **I** = human instruction, **L** = LLM/VLM/VLA, **S** = simulation (physics sim, digital twin/cousin, or learned world model used as a simulator), **R** = real robot, **C** = correction/feedback loop.
Access: **OA** = open access (PMLR, roboticsproceedings.org, OpenReview, CVF). **Login** = IEEE Xplore, usually needs a university login (the arXiv version is always OA).
Where only the proceedings volume is given, the paper-level URL was not resolved in this pass (dblp was unreachable), but the venue itself was confirmed from the arXiv comment, the S2 venue/DOI, or a proceedings page.

### (1) KEEP

| Title | Year | Venue | Official link (+ OA / login) | arXiv | Citations (S2, 2026-11-26) | Rel. 1–5 | Pipeline stages | Base system improved / problem solved | Real robot? | Wrist cam? | Justification |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **SIMPACT**: Simulation-Enabled Action Planning using VLMs | 2025 | CVPR 2026 (arXiv comment: "Accepted to CVPR 2026; camera-ready") | CVF Open Access, CVPR 2026 (paper URL not resolved), OA | [2512.05955](https://arxiv.org/abs/2512.05955) | 18 | **5** | I→L(Gemini 2.5 Pro)→S(MuJoCo + PD/MPM twin built from one RGB-D image)→C(VLM refines plans from sim rollouts, up to 3 iterations)→R(Franka FR3) | Named: π0.5, VoxPoser and MOKA lack physical dynamics. Extends **Prompting-with-the-Future** by adding multi-physics sim and VLM sampling/optimisation | Yes: 7 real tasks, 40–90% vs 0–20% for baselines; sim/real outcome agreement 89% ([arXiv HTML](https://arxiv.org/html/2512.05955)) | Not stated (single calibrated D435i) | Closest automated analogue to SHRIMP: VLM writes a primitive plan, a twin auto-built from perception rolls it out, the VLM edits it, and the accepted plan runs on a real Franka. Stated limits (single-view reconstruction, VLM-guessed physics parameters, open-loop execution) map directly onto SHRIMP's open issues. |
| **Prompting with the Future (PWTF)**: Open-World MPC with Interactive Digital Twins | 2025 | RSS 2025 | [roboticsproceedings.org/rss21/p145](https://www.roboticsproceedings.org/rss21/p145.html), OA | [2506.13761](https://arxiv.org/abs/2506.13761) | 18 | **5** | I→L(VLM)→S(interactive twin from handheld video scan)→C(MPC: VLM scores simulated outcomes of candidate actions)→R | Problem: VLM controllers cannot foresee action outcomes. Abstract reports gains over "state-of-the-art VLM-based control methods" (exact baselines not re-verified) | Yes: 8 real tasks (contact-rich, reorientation, tool use) | Not verified | Digital-twin "preview before act" with a VLM in the loop, published at RSS, and the direct predecessor SIMPACT builds on. Recommended as the canonical related work for SHRIMP's preview stage. |
| **ManipGen**: Local Policies Enable Zero-shot Long-horizon Manipulation | 2024 | ICRA 2025 | [doi:10.1109/ICRA55743.2025.11128407](https://doi.org/10.1109/ICRA55743.2025.11128407), login | [2410.22332](https://arxiv.org/abs/2410.22332) | 44 | **5** | I→L(GPT-4o decomposes)→S(local policies trained by RL in sim, distilled)→R(Franka Panda) | **Fixes Plan-Seq-Learn**: same first author (Dalal); paper says PSL/BOSS "must train on the test task", while ManipGen is zero-shot and real. Beats SayCan +36%, OpenVLA +76%, LLMTrajGen +62%, VoxPoser +60% ([abs](https://arxiv.org/abs/2410.22332)) | Yes: 50 real tasks; 76% on 5 long-horizon real tasks | **Yes**: "Local observations use wrist camera depth maps" ([HTML](https://arxiv.org/html/2410.22332)) | A textbook "improves a named seed" paper: takes the PSL design (LLM plan + motion planning + wrist-cam RL) from sim-only to zero-shot real. Matches the user's wrist-camera preference. |
| **LLM3**: LLM-based Task and Motion Planning with Motion Failure Reasoning | 2024 | IROS 2024 | [doi:10.1109/IROS58592.2024.10801328](https://doi.org/10.1109/IROS58592.2024.10801328), login | [2403.11552](https://arxiv.org/abs/2403.11552) | 144 | **4** | I→L(LLM proposes symbolic actions + continuous params)→S(motion planner checks feasibility in sim)→C(motion-failure reasons fed back to LLM)→R | Problem: LLM-TAMP needing "domain-specific and labor-intensive modules"; LLM plans are physically infeasible | Qualitative demo only ("qualitative experiments on a physical manipulator") | No | The clearest "LLM + physics/motion check before execution" loop with strong uptake. The feedback is automated rather than human-in-the-loop, so it complements SHRIMP's rule-based repair step. Code: [github.com/AssassinWS/LLM-TAMP](https://github.com/AssassinWS/LLM-TAMP). |
| **Language to Rewards (L2R)** for Robotic Skill Synthesis | 2023 | CoRL 2023 | PMLR v229 ([volume](https://proceedings.mlr.press/v229/)), OA | [2306.08647](https://arxiv.org/abs/2306.08647) | 493 | **4** | I→L(LLM writes reward params)→S(MuJoCo MPC synthesises motion)→C(user gives language corrections interactively)→R(arm) | Problem: LLMs used only as semantic planners or tied to hand-engineered primitives | Yes: real arm; non-prehensile pushing "emerges through our interactive system" | No | Instruction→LLM→sim optimiser→real, with an explicit human-language correction loop. Highly cited and a strong precedent for SHRIMP's re-prompting step. |
| **Scaling Up and Distilling Down** (seed) | 2023 | CoRL 2023 | PMLR v229 ([volume](https://proceedings.mlr.press/v229/)), OA | [2307.14535](https://arxiv.org/abs/2307.14535) | 278 | **4** | I→L(LLM plans + writes success checks)→S(sampling planners; verify & retry)→distil→R | Human demos do not scale | Yes: 1 real task, 76% zero-shot (from seed notes) | No | Seed. The base system for Manipulate-Anything and GenSim2-style data engines. Its limitation (success checks read privileged sim state) is targeted by later work. |
| **Manipulate-Anything**: Automating Real-World Robots using VLMs | 2024 | CoRL 2024 | PMLR v270 ([volume](https://proceedings.mlr.press/v270/)), OA | [2406.18915](https://arxiv.org/abs/2406.18915) | 142 | **4** | I→L(VLM plans, generates actions, verifies sub-tasks)→C(VLM verification + retry)→S and R (generates demos in both) | Names and beats **Scaling-up**, VoxPoser and Code-as-Policies as demo generators; BC policies trained on its data beat those trained on human demos | Yes: 7 real tasks + 14 sim | Not verified | Directly improves on seed *Scaling Up* by moving VLM-driven demo generation with self-verification to the real robot. Code and prompts on the project page. |
| **GenSim2**: Scaling Robot Data Generation with Multi-modal and Reasoning LLMs | 2024 | CoRL 2024 | PMLR v270 ([volume](https://proceedings.mlr.press/v270/)), OA | [2410.03645](https://arxiv.org/abs/2410.03645) | 88 | **4** | I→L(multimodal/reasoning LLM generates tasks + planners)→S(data)→R(zero-shot or co-train) | Improves **GenSim** (named predecessor) toward complex/articulated tasks. Also tackles "many sim-to-real methods focus on a single task" | Yes: zero-shot sim2real; co-training +20% vs real-only | Not verified (point-cloud PPT policy) | The successor to a seed-adjacent system, with an explicit LLM→Sim→Real chain. |
| **ACDC**: Automated Creation of Digital Cousins | 2024 | CoRL 2024 | PMLR v270 ([volume](https://proceedings.mlr.press/v270/)), OA | [2410.07408](https://arxiv.org/abs/2410.07408) | 164 | **4** | Real RGB→L(foundation models / GPT for asset matching)→S(digital cousins)→R(zero-shot) | Problem: exact digital twins are costly and policies overfit to them. "Cousins" keep affordances without exact replication | Yes: zero-shot sim2real | Not verified | A real-to-sim scene-construction method directly relevant to building SHRIMP's Isaac twin from perception. Suggests that a twin need not be exact to be useful. |
| **Blox-Net**: Generative Design-for-Robot-Assembly using VLM Supervision, Physics Simulation and a Robot | 2024 | ICRA 2025 | [doi:10.1109/ICRA55743.2025.11127489](https://doi.org/10.1109/ICRA55743.2025.11127489), login | [2409.17126](https://arxiv.org/abs/2409.17126) | 24 | **4** | I(text prompt)→L(VLM designs + judges)→S(physics stability + perturbation redesign)→R(robot assembly) | New problem (GDfRA): language → physically assemblable design with zero human intervention | Yes: near-perfect success across 10 consecutive real assemblies | No | A clear "language → sim verification/repair → real execution" system. The perturbation-redesign step mirrors SHRIMP's rule-based plan repair. |
| **Video Language Planning (VLP)** | 2023 | ICLR 2024 | OpenReview, ICLR 2024 (paper URL not resolved), OA | [2310.10625](https://arxiv.org/abs/2310.10625) | 232 | **3** | I→L(VLM proposes)→S(text-to-video world model previews futures; tree search)→R(goal-conditioned policy) | Long-horizon planning beyond prior methods | Yes: 3 hardware platforms | Not verified | The canonical "simulate before act" with a *learned* video simulator previewing VLM plans. Supports the world-model alternative to a physics twin. |
| **Ctrl-World**: Controllable Generative World Model for Robot Manipulation | 2025 | ICLR 2026 (S2 venue; not stated in arXiv comment) | OpenReview, ICLR 2026, OA | [2510.10125](https://arxiv.org/abs/2510.10125) | 249 | **3** | VLA (π0.5)→S(world model "imagination" rollouts for evaluation and data)→C(SFT on imagined successes)→R | Evaluating and improving generalist VLAs needs costly real rollouts; +44.7% success after imagined-data SFT | Yes (DROID-trained; real evaluation implied by abstract, not re-verified) | Not verified (DROID setups include a wrist cam) | VLA→learned-sim→real with an improvement loop. The leading 2025 example of a world model as a VLA's simulator. |
| **GenSim**: Generating Robotic Simulation Tasks via LLMs | 2023 | ICLR 2024 (arXiv journal_ref) | OpenReview, ICLR 2024, OA | [2310.01361](https://arxiv.org/abs/2310.01361) | 204 | **3** | L(GPT-4 writes sim tasks)→S(CLIPort-style multitask data)→R(minimal adaptation) | Builds on **CLIPort**/Ravens (seed). Real-world transfer to unseen long-horizon tasks +25% over baselines | Yes (with minimal sim-to-real adaptation) | No (top-down) | The foundational "LLM writes simulation tasks" paper, built directly on seed CLIPort. |
| **DrEureka**: Language Model Guided Sim-To-Real Transfer | 2024 | RSS 2024 | [roboticsproceedings.org/rss20](https://www.roboticsproceedings.org/rss20/), OA | [2406.01967](https://arxiv.org/abs/2406.01967) | 159 | **3** | L(reward code + domain-randomisation params)→S→R | Fixes **Eureka**'s sim-only scope and manual reward/DR tuning ("slow and human-labor intensive") | Yes (quadruped + dexterous in-hand cube; manipulation part on a hand, not an arm gripper) | No | LLM automates the sim-to-real design itself. Mixed embodiment lowers fit for arm-focused systems. Open-source code. |
| **Text2Reward**: Reward Shaping with Language Models for RL | 2023 | ICLR 2024 | OpenReview, ICLR 2024, OA | [2309.11489](https://arxiv.org/abs/2309.11489) | 256 | **3** | I→L(dense reward code)→S(RL)→R; C(human feedback refines reward) | Replaces expert-written reward code | Yes: "policies trained in the simulator … can be deployed in the real world" | No | LLM→sim→real with a human feedback loop on the reward. A key reference for the "LLM-generated rewards" sub-theme. |
| **RialTo**: Reconciling Reality through Simulation (real-to-sim-to-real) | 2024 | RSS 2024 | [roboticsproceedings.org/rss20](https://www.roboticsproceedings.org/rss20/), OA | [2403.03949](https://arxiv.org/abs/2403.03949) | 272 | **3** | Real scan→S(digital twin; RL fine-tunes an imitation policy)→R | Brittle imitation-learning policies; unsafe real RL | Yes | Not verified | The canonical real-to-sim-to-real digital-twin system. There is no language stage, but it is the reference design for "twin from real scene → train/verify → real". |
| **Real-is-Sim**: Bridging the Sim-to-Real Gap with a Dynamic Digital Twin | 2025 | ICRA 2026 (S2 DOI) | [doi:10.1109/ICRA57385.2026.11697400](https://doi.org/10.1109/ICRA57385.2026.11697400), login | [2504.03597](https://arxiv.org/abs/2504.03597) | 22 | **3** | Policy acts on S(twin synced to real at 60 Hz)→R. The twin mediates every action and allows safe pre-deployment testing | Real-only BC "lack[s] the ability to safely test policies before deployment" | Yes (PushT) | **Option**: compares rendered static *and robot-mounted* camera views | An architectural analogue of SHRIMP: the twin sits permanently between policy and robot, so preview equals execution. No LLM. |
| **Articulate-Anything**: Automatic Modeling of Articulated Objects via a VLM | 2024 | ICLR 2025 | OpenReview, ICLR 2025, OA | [2410.13882](https://arxiv.org/abs/2410.13882) | 147 | **3** | Real input→L(VLM actor-critic builds articulated asset)→S(train policy)→R | Problem: manual articulated-asset creation (specific baselines not re-verified in this pass) | Yes: "policies are then transferred to a real robotic system" | Not verified | VLM-driven real-to-sim for articulated objects, which fills a known gap in perception-to-twin pipelines (SHRIMP twins only rigid YOLO-detected objects). Open-source code. |
| **TRANSIC**: Sim-to-Real Policy Transfer by Learning from Online Correction | 2024 | CoRL 2024 | PMLR v270 ([volume](https://proceedings.mlr.press/v270/)), OA | [2405.10315](https://arxiv.org/abs/2405.10315) | 113 | **3** | S(policy)→R→C(humans intervene online; residual policy learned) | Sim-to-real gap in contact-rich assembly | Yes | Not verified | The strongest example of a **human correction loop** layered on sim-to-real. No LLM, but the loop design is directly reusable. |
| **ReBot**: Real-to-Sim-to-Real Robotic Video Synthesis | 2025 | IROS 2025 | [doi:10.1109/IROS60139.2025.11246305](https://doi.org/10.1109/IROS60139.2025.11246305), login | [2503.14526](https://arxiv.org/abs/2503.14526) | 42 | **3** | Real videos→S(replay in sim + composite)→VLA fine-tune→R | VLAs (Octo, OpenVLA) limited by real-data cost | Yes: Franka, +17% Octo / +20% OpenVLA | Not verified | Real-to-sim-to-real data engine for VLAs with measured real-robot gains on named base VLAs. |
| **SimpleVLA-RL**: Scaling VLA Training via RL | 2025 | ICLR 2026 (S2 venue) | OpenReview, ICLR 2026, OA | [2509.09674](https://arxiv.org/abs/2509.09674) | 226 | **3** | VLA(OpenVLA-OFT)→S(RL in LIBERO/RoboTwin)→R | VLA SFT data scarcity and poor generalisation. Outperforms π0 on RoboTwin | Yes: "surpasses SFT in real-world tasks" | Not verified | The leading example of the VLA→Sim(RL)→Real pattern. Code on GitHub. |
| **UniSim**: Learning Interactive Real-World Simulators | 2023 | ICLR 2024 | OpenReview, ICLR 2024, OA | [2310.06114](https://arxiv.org/abs/2310.06114) | 652 | **3** | Learned simulator→train VLA/RL "purely in simulation"→R | No universal simulator of real interaction | Claimed zero-shot real deployment (not re-verified here) | No | The foundational learned "real-world simulator" paper. Context for any world-model preview stage. |
| **GPC**: Inference-Time Enhancement of Generative Robot Policies via Predictive World Modeling | 2025 | RA-L (2026 issue, S2 DOI) | [doi:10.1109/LRA.2026.3673995](https://doi.org/10.1109/LRA.2026.3673995), login | [2502.00622](https://arxiv.org/abs/2502.00622) | 47 | **3** | Policy proposes→S(action-conditioned world model previews)→rank→R | A frozen diffusion policy with no lookahead | Yes (sim + real) | Not verified | A preview-and-select-before-act loop at the action level. No LLM, but it is the same verify-then-execute structure as SHRIMP. |
| **Plan-Seq-Learn** (seed) | 2024 | ICLR 2024 | OpenReview, ICLR 2024, OA | [2405.01534](https://arxiv.org/abs/2405.01534) | 116 | **3** | I→L(GPT-4 plan)→S(motion planning + wrist-cam RL) | Seed; LLM planners need skill libraries | **No** (sim only) | **Yes** (seed notes) | Seed and the named base system that ManipGen fixes. Kept only for lineage; sim-only lowers its relevance. |

### (2) DISCARD

| Title | Year | Reason |
|---|---|---|
| Eureka (2310.12931) | 2023 | ICLR 2024, 914 cites, but sim-only (dexterous hands in Isaac Gym). Kept as the named **base system** of DrEureka (KEEP) and IKER. |
| RoboGen (2311.01455) | 2023 | ICML 2024, 357 cites, but sim-only generative pipeline with no real robot. Base system that Video2Policy/GenSim2-style work positions against. |
| Gen2Sim (2310.18308) | 2023 | ICRA 2024, 104 cites, but sim-only (abstract frames contributions as "simulated assets, tasks and demonstrations"). |
| MimicGen (2310.17596) | 2023 | CoRL 2023, 634 cites. No language/LLM stage; a demo-multiplication data engine (component, not a pipeline match). |
| DexMimicGen (2410.24185) | 2024 | ICRA 2025, 266 cites. Same reason as MimicGen (bimanual dexterous, no LLM). |
| SkillMimicGen (2410.18907) | 2024 | CoRL 2024, 116 cites. Same reason; no LLM. |
| Holodeck (2312.09067) | 2023 | CVPR 2024. LLM scene generation for navigation agents, not arm manipulation. |
| ManiSkill3 (2410.00425) | 2024 | Simulator/benchmark, arXiv-only per S2. Not a system contribution. |
| RoboVerse (2504.18904) | 2025 | RSS 2025 (per [BigAI](https://www.bigai.ai/?p=8950)), 89 cites. Platform/benchmark/dataset, not a system. |
| RoboCasa (2406.02523) | 2024 | RSS 2024, 712 cites. Simulation framework/benchmark. |
| GenManip (2506.10966) | 2025 | CVPR 2025, 34 cites. LLM-driven sim benchmark, not a deployed system. |
| SIMPLER (2405.05941) | 2024 | CoRL 2024, 716 cites. Real-to-sim *evaluation* of VLAs (RT-1, Octo). Benchmark/evaluation method. Worth citing as the standard "sim proxy for real VLA performance". |
| VLA-RL (2505.18719) | 2025 | 232 cites, but LIBERO-sim-only. SimpleVLA-RL (KEEP) covers the same idea with real-robot results. |
| URDFormer (2405.11656) | 2024 | RSS 2024, 155 cites. Real-image→articulated sim scene construction tool. Real-robot deployment not confirmed from abstract; ACDC/Articulate-Anything cover the same need with real transfer. |
| Real2Code (2406.08474) | 2024 | ICLR 2025, 103 cites. LLM-code articulated reconstruction; reconstruction-focused, weaker pipeline fit. |
| RoboTwin (early, 2409.02920) | 2024 | ECCV Workshop only; superseded by RoboTwin 2.0. |
| Re³Sim (2502.08645) | 2025 | ICRA 2026, 74 cites. 3DGS real-to-sim data generation; no language stage (rendering-fidelity tool). |
| SplatSim (2409.10161) | 2024 | ICRA 2025, 118 cites. 3DGS sim2real for RGB policies; no language stage. |
| CyberDemo (2402.14795) | 2024 | CVPR 2024, 52 cites. Sim augmentation of human demos for dexterous hands; no LLM. |
| Sim-and-Real Co-Training (2503.24361) | 2025 | RSS 2025, 86 cites. Training recipe, no LLM/plan stage. |
| DemoGen (2502.16932) | 2025 | RSS 2025, 151 cites. Synthetic point-cloud demo editing, not simulation-in-the-loop. |
| ArticuBot (2503.03045) | 2025 | RSS 2025, 27 cites. Large-scale sim data → real articulated opening; no language stage. |
| Scalable Real2Sim (2503.00370) | 2025 | IROS 2025, 54 cites. Asset generation via robot pick-and-place; component-level. |
| DreamGen (2505.12705) | 2025 | CoRL 2025 ([PMLR v305](https://proceedings.mlr.press/v305/jang25a.html)), 248 cites. Video world model as a *data source* for policy training; no preview/verify stage. Ctrl-World (KEEP) is the closer fit. |
| HumanoidGen (2507.00833) | 2025 | NeurIPS 2025, 31 cites. LLM data generation for humanoid bimanual tasks; sim-focused, not arm-centric. |
| SGFT: Simulation-Guided Fine-Tuning (2502.02705) | 2025 | ICLR 2025, 31 cites. Sim-guided real RL; no language stage. |
| SimLauncher (2507.04452) | 2025 | IROS 2025, 10 cites. Sim-bootstrapped real RL; no language stage. |
| GRS (2410.15536) | 2024 | CVPR *Workshop* only, 21 cites. Weak venue for the criteria. |
| RoboPearls (2506.22756) | 2025 | ICCV 2025, but only 4 cites (<5). Editable *video* sim, not physics. |
| PhyPlan (2402.15767) | 2024 | arXiv only, 6 cites. |
| RoboScript (2402.14623) | 2024 | arXiv only (46 cites). Code-gen across real and sim. |
| Real-Time Verification of Embodied Reasoning for Generative Skill Acquisition (2505.11175) | 2025 | arXiv only, 7 cites. Verification model for LLM-generated skills, sim-focused. |
| Real2Render2Real (2505.09601) | 2025 | No dynamics sim by design; venue not confirmed (search found no proceedings entry). |
| RoboGSim (2411.11839) | 2024 | 91 cites but arXiv only (no acceptance found; [project page](https://robogsim.github.io)). 3DGS real2sim2real with no language stage. |
| AntiGrounding (2506.12374) | 2025 | arXiv only ("Submitted to ICRA 2027"), 0 cites. The current abstract contains unresolved LaTeX placeholders (`\AstraOverall\%`, "GPT-6 Astra"), so its reported numbers can't be used. |
| PRISM (2601.05356) | 2026 | Lab-automation protocol refinement in Omniverse (submitted to *Digital Discovery*). Outside arm-manipulation focus; 1 cite. |

### (3) Possibly relevant but unverified (high topical fit; fails or not yet passed the venue/recognition check)

- **IKER**: A Real-to-Sim-to-Real Approach to Robotic Manipulation with VLM-Generated Iterative Keypoint Rewards (2025, [2502.08643](https://arxiv.org/abs/2502.08643)). **ICRA 2025** ([doi:10.1109/ICRA55743.2025.11127585](https://doi.org/10.1109/ICRA55743.2025.11127585), login). Pipeline: VLM writes keypoint reward code → RL in a real-to-sim twin → real deployment, with iterative re-specification ("spontaneous error recovery, on-the-fly strategy adjustments"). Relevance **5** (I→L→S→R→C). Venue is fine, but S2 reports only **2** citations, which looks anomalously low for an ICRA 2025 paper (possibly a split record; S2 was rate-limited on re-check). Verify on Google Scholar. If the count is ≥5, promote to KEEP.
- **PerceptTwin**: Semantic Scene Reconstruction for Iterative LLM Planning and Verification (2026, [2606.04226](https://arxiv.org/abs/2606.04226)). **ICRA 2026** ([doi:10.1109/ICRA57385.2026.11696188](https://doi.org/10.1109/ICRA57385.2026.11696188)). Auto-builds an interactive sim from robot perception to verify and refine LLM plans before hardware; ~39% plan-success gain for GPT-5-family planners; improves *human* plan verification. Code: [github.com/Velythyl/PerceptTwin](https://github.com/Velythyl/PerceptTwin). Relevance **5**: the closest match to SHRIMP's "twin for human/LLM plan verification". Held back because: 0 citations, real-robot hardware not identified on the [project page](https://percept-twin.github.io/), and the human-verification gain is stated as "up to 18%" in the abstract vs "up to 8%" on the project page (inconsistent).
- **CoEnv / CoEx**: Code-Driven Exploration in Real-to-Sim Digital Twins for Multi-Arm Manipulation (2026, [2604.05484](https://arxiv.org/abs/2604.05484)). arXiv only, 3 cites. Coding agent writes and debugs programs in a real-to-sim twin, sends verified programs to up to 3 real arms; 70% vs 50% without the code agent; compares against Code-as-Monitor and SIMPACT. π0.5 fine-tuned on 200 agent rollouts reaches 100%/70% real. Relevance **5**.
- **VPTwin**: Real-Sim-Real Video Prediction for Manipulation Planning (2026, [2609.33104](https://arxiv.org/abs/2609.33104)). arXiv only, 2 cites. Isaac Sim twin + video predictor visually verify VLM-proposed actions before real execution. Relevance **5**.
- **Verify2Act**: Critic-Guided Latent World Models for Verifying Language-Conditioned Manipulation Plans (2026, [2611.25243](https://arxiv.org/abs/2611.25243)). arXiv only, 0 cites. Latent world model + critic trained on digital-twin data verify VLM plans; real arm: no planning-induced failures. Relevance 4.
- **VerifLM** (2026, [2611.03268](https://arxiv.org/abs/2611.03268)). Submitted to ICRA 2027, 0 cites. Parallel-world sim validation of VLM/image-edit goal poses before execution. Relevance 4.
- **Agentic Neuro-Symbolic Planning and Commissioning for Human-in-the-Loop Industrial Robotics with Digital Twins** (2026, [2606.08214](https://arxiv.org/abs/2606.08214)). arXiv only, 0 cites. LLM + symbolic verification; a **Unity3D twin supports human inspection, modification and re-verification before physical execution**. Relevance **5**: the most SHRIMP-like human-preview design found, in an industrial setting.
- **DREAM**: Deployment-Time Demonstration Generation via Real-to-Sim (2026, [2608.29078](https://arxiv.org/abs/2608.29078)). arXiv only, 3 cites. Real-to-sim twin generates verified demos to fine-tune a VLA in a new workspace; real-robot experiments. Relevance 4.
- **AnyTask** (2025, [2512.17853](https://arxiv.org/abs/2512.17853)). arXiv only (no venue found), 15 cites. LLM-driven task design + ViPR/ViPR-Eureka/ViPR-RL data agents → BC policies, zero-shot real, 44% average. Relevance 4.
- **Video2Policy** (2025, [2502.09886](https://arxiv.org/abs/2502.09886)). 42 cites. No ICML/PMLR entry found in search. Internet videos → sim tasks + iterative LLM rewards → Real2Sim2Real. Relevance 3.
- **GraspVLA** (2025, [2505.03233](https://arxiv.org/abs/2505.03233)). 170 cites. Venue not confirmed. VLA pre-trained on billion-frame synthetic (sim) grasp data, zero-shot real. Relevance 3 (VLA trained in sim).
- **RoboTwin 2.0** (2025, [2506.18088](https://arxiv.org/abs/2506.18088)). 849 cites. GitHub said "Under Review 2025". A PMLR v306 entry ([chen26j](https://proceedings.mlr.press/v306/chen26j.html)) appeared in search, but its conference was not identified. MLLM code-gen data generator with expert feedback loop, sim-to-real claims. Relevance 3.
- **PhysWorld**: Robot Learning from a Physical World Model (2025, [2511.07416](https://arxiv.org/abs/2511.07416)). 23 cites. Project page has an `@inproceedings` BibTeX, but no venue found. Video generation → physical world model → residual RL → real. Relevance 3.
- **RoboPoint** (2024, [2406.10721](https://arxiv.org/abs/2406.10721)). **CoRL 2024** ([PMLR v270/yuan25c](https://proceedings.mlr.press/v270/yuan25c.html), OA), 374 cites. Recognition and venue pass. Held here only because sim is a *training-data* stage for the VLM (procedurally generated), not a runtime stage. Relevance 3; promote if the KB tracks "sim-generated VLM training data".
- **RoboSnap** (2026, [2607.06699](https://arxiv.org/abs/2607.06699), 14 cites) and **Real2Gym** (2026, [2609.37089](https://arxiv.org/abs/2609.37089), 6 cites). One-shot real-to-sim scene/gym generation; arXiv only. Relevance 3.

### Notes for the report writer (synthesis, gaps, caveats)

**Takeaway.** The Sim stage appears in four distinct roles. (a) **Plan preview/verification before real execution**: SIMPACT, PWTF, LLM3, Blox-Net, VLP, GPC, plus 2026 preprints PerceptTwin, CoEnv, VPTwin, Verify2Act and the Unity-twin industrial system. (b) **LLM-generated sim tasks/rewards/data → distilled policy → real**: Scaling Up, GenSim/GenSim2, Manipulate-Anything, L2R, Text2Reward, DrEureka, ManipGen. (c) **Real-to-sim(-to-real) digital twins/cousins for training**: RialTo, ACDC, Articulate-Anything, ReBot, Real-is-Sim. (d) **Learned world models as simulators for VLAs**: UniSim, Ctrl-World, SimpleVLA-RL's sim-RL. Role (a) is SHRIMP's role, and it is the fastest-growing cluster (most 2025–26 entries).

**Inferences.**
- SHRIMP's nearest *peer-reviewed* neighbours are **SIMPACT (CVPR 2026)** and **PWTF (RSS 2025)**: both auto-build a twin from perception and let a VLM preview and refine plans in it before real execution. Neither puts a *human* editor in the loop. The only human-preview-in-twin designs found (PerceptTwin's human verification study and the Unity3D industrial system) are 2026 and not yet recognised. That gap is consistent with SHRIMP's contribution, inferred from the absence of peer-reviewed human-in-the-loop twin-preview systems in this search.
- Recurring limitations that SHRIMP-like systems inherit: single-view reconstruction and occlusion (SIMPACT), VLM-guessed physical parameters causing sim/real mismatch (SIMPACT), open-loop execution after preview (SIMPACT), and twin fidelity and contact modelling (AntiGrounding's own caveat, despite its quality issues). ACDC suggests exact twins may be unnecessary ("digital cousins").
- The only wrist-camera system that passed is **ManipGen** (wrist depth), with seed PSL. Wrist-cam use is rare in sim-in-the-loop work, likely because twins are built from fixed RGB-D views. Real-is-Sim is the one twin paper that explicitly renders robot-mounted camera views.
- "Improves a named base system" pairs found: PSL→ManipGen; GenSim→GenSim2; Eureka→DrEureka; Scaling Up→Manipulate-Anything (names it as a beaten baseline); PWTF→SIMPACT; CLIPort→GenSim; Octo/OpenVLA→ReBot; OpenVLA-OFT/π0→SimpleVLA-RL; π0.5→Ctrl-World (as the evaluated/improved policy).

**Gaps / caveats.**
- Paper-level PMLR/OpenReview/CVF URLs were not resolved for most CoRL/ICLR/RSS/CVPR entries because dblp was unreachable in this session. The volume or proceedings is given instead. Exact pages are confirmed only for PWTF (rss21/p145), DreamGen (v305/jang25a) and RoboPoint (v270/yuan25c).
- Venues for Ctrl-World (ICLR 2026), SimpleVLA-RL (ICLR 2026), Real-is-Sim (ICRA 2026) and RialTo (RSS 2024) come from Semantic Scholar venue/DOI metadata, not the arXiv comment field.
- Wrist-camera use was verified only for ManipGen (and PSL from seed notes). "Not verified" means not checked, not "no".
- Citation counts are Semantic Scholar, which typically runs lower than Google Scholar. IKER's count (2) is likely an artefact.
- Some 2026 preprints quote unusual model names (e.g. "GPT-6 Astra" in AntiGrounding) or have inconsistent numbers (PerceptTwin 18% vs 8%). Treat their figures as unconfirmed.
