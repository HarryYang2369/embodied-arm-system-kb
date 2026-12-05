# VLA Models and Hierarchical VLA Systems for Robotic-Arm Manipulation (2022–2026): Base Models and Enhancement Lineages

Slice: end-to-end and hierarchical VLAs and the papers that extend a named base VLA to fix its limitations. Excluded by scope (covered by other researchers): pure LLM-planner-over-primitives, failure-detection-only, and sim data-generation papers.

Checked on: 2026-11-26.
Method:
- Citation counts come from the Semantic Scholar Graph API batch endpoint (`/graph/v1/paper/batch`), queried 2026-11-26.
- Venues were checked against several sources: the arXiv API `comment`/`journal_ref` fields, the OpenReview API v2 (`venue` field), DBLP, and the proceedings index pages themselves: PMLR v229 (CoRL 2023), v270 (CoRL 2024), v305 (CoRL 2025), and roboticsproceedings.org rss19/rss20/rss21 (RSS 2023/2024/2025).
- Relevance, wrist-camera and real-robot notes come from the arXiv abstracts plus prior knowledge of the method sections. Where a detail was not re-verified against the full paper, it is marked "?".

Venue corrections versus the brief:
- **π0 is published at RSS 2025.** Sources: [RSS 2025 proceedings p010](https://www.roboticsproceedings.org/rss21/p010.html); the arXiv comment also says "Published in RSS 2025".
- **π0.5 is published at CoRL 2025.** Source: [PMLR v305 black25a](https://proceedings.mlr.press/v305/black25a.html).
- Neither is arXiv-only any more, so both pass the venue check.

---

## Phase 1: Raw candidate list (77 candidates; judged on title and abstract only)

Sources searched:
- The Semantic Scholar batch API.
- Proceedings index pages: CoRL 2023/24/25 (PMLR) and RSS 2023/24/25.
- OpenReview search.
- Web search for "VLA self-correction / reflection".
- Candidates seeded from known VLA lineages: the RT family, OpenVLA, the π family, the GR family, the RL fine-tuning line, and reasoning/CoT VLAs.

| # | Title (short) | Year | arXiv |
|---|---|---|---|
| 1 | RT-1: Robotics Transformer | 2022 | 2212.06817 |
| 2 | RT-2: VLA Models Transfer Web Knowledge | 2023 | 2307.15818 |
| 3 | RT-H: Action Hierarchies Using Language | 2024 | 2403.01823 |
| 4 | RT-Trajectory: Hindsight Trajectory Sketches | 2023 | 2311.01977 |
| 5 | Octo: Open-Source Generalist Robot Policy | 2024 | 2405.12213 |
| 6 | OpenVLA | 2024 | 2406.09246 |
| 7 | OpenVLA-OFT (Fine-Tuning VLAs: Optimizing Speed and Success) | 2025 | 2502.19645 |
| 8 | π0: VLA Flow Model | 2024 | 2410.24164 |
| 9 | π0.5: Open-World Generalization | 2025 | 2504.16054 |
| 10 | FAST / π0-FAST: Efficient Action Tokenization | 2025 | 2501.09747 |
| 11 | RDT-1B: Diffusion Foundation Model for Bimanual Manipulation | 2024 | 2410.07864 |
| 12 | CogACT | 2024 | 2411.19650 |
| 13 | TinyVLA | 2024 | 2409.12514 |
| 14 | Diffusion-VLA / DiVLA | 2024 | 2412.03293 |
| 15 | Embodied Chain-of-Thought (ECoT) | 2024 | 2407.08693 |
| 16 | CoT-VLA: Visual Chain-of-Thought | 2025 | 2503.22020 |
| 17 | ThinkAct (seed) | 2025 | 2507.16815 |
| 18 | HAMSTER (seed) | 2025 | 2502.05485 |
| 19 | Hi Robot | 2025 | 2502.19417 |
| 20 | GR-1: Video Generative Pre-training | 2023 | 2312.13139 |
| 21 | GR-2: Generative Video-Language-Action Model | 2024 | 2410.06158 |
| 22 | 3D-VLA | 2024 | 2403.09631 |
| 23 | SpatialVLA | 2025 | 2501.15830 |
| 24 | RoboMamba | 2024 | 2406.04339 |
| 25 | LLARP: LLMs as Generalizable Policies for Embodied Tasks | 2023 | 2310.17722 |
| 26 | MolmoAct | 2025 | 2508.07917 |
| 27 | GR00T N1 | 2025 | 2503.14734 |
| 28 | Gemini Robotics | 2025 | 2503.20020 |
| 29 | UniVLA: Task-centric Latent Actions | 2025 | 2505.06111 |
| 30 | Magma | 2025 | 2502.13130 |
| 31 | RoboVLMs (What Matters in Building VLAs) | 2024 | 2412.14058 |
| 32 | ConRFT | 2025 | 2502.05450 |
| 33 | RLDG | 2024 | 2412.09858 |
| 34 | iRe-VLA (Improving VLA with Online RL) | 2025 | 2501.16664 |
| 35 | VLA-RL | 2025 | 2505.18719 |
| 36 | LAPA: Latent Action Pretraining from Videos | 2024 | 2410.11758 |
| 37 | RoboFlamingo | 2023 | 2311.01378 |
| 38 | Knowledge Insulating VLAs (π0 + KI) | 2025 | 2505.23705 |
| 39 | YAY Robot (Yell At Your Robot) | 2024 | 2403.12910 |
| 40 | Interactive Language | 2022 | 2210.06407 |
| 41 | OneTwoVLA | 2025 | 2505.11917 |
| 42 | Dita | 2025 | 2503.19757 |
| 43 | HybridVLA | 2025 | 2503.10631 |
| 44 | DexVLA | 2025 | 2502.05855 |
| 45 | PointVLA | 2025 | 2503.07511 |
| 46 | GraspVLA | 2025 | 2505.03233 |
| 47 | Real-Time Chunking (RTC) for flow VLAs | 2025 | 2506.07339 |
| 48 | Phoenix: Motion-based Self-Reflection | 2025 | 2504.14588 |
| 49 | RoboMonkey: Test-time Sampling & Verification | 2025 | 2506.17811 |
| 50 | V-GPS: Steering Your Generalists | 2024 | 2410.13816 |
| 51 | TraceVLA | 2024 | 2412.10345 |
| 52 | LLaRA | 2024 | 2406.20095 |
| 53 | DeeR-VLA | 2024 | 2411.02359 |
| 54 | RoboDual | 2024 | 2410.08001 |
| 55 | HiRT: Hierarchical Robot Transformers | 2024 | 2410.05273 |
| 56 | GR-3 Technical Report | 2025 | 2507.15493 |
| 57 | SmolVLA | 2025 | 2506.01844 |
| 58 | FLOWER VLA | 2025 | 2509.04996 |
| 59 | UP-VLA | 2025 | 2501.18867 |
| 60 | Seer: Predictive Inverse Dynamics Models | 2024 | 2412.15109 |
| 61 | Video Prediction Policy (VPP) | 2024 | 2412.14803 |
| 62 | Gemini Robotics 1.5 | 2025 | 2510.03342 |
| 63 | π*0.6 / RECAP | 2025 | 2511.14759 |
| 64 | SimpleVLA-RL | 2025 | 2509.09674 |
| 65 | RIPT-VLA (Interactive Post-Training) | 2025 | 2505.17016 |
| 66 | Hume: System-2 Thinking in VLA | 2025 | 2505.21432 |
| 67 | DexGraspVLA | 2025 | 2502.20900 |
| 68 | InstructVLA | 2025 | 2507.17520 |
| 69 | ChatVLA | 2025 | 2502.14420 |
| 70 | Long-VLA | 2025 | 2508.19958 |
| 71 | PA-RL: Policy-Agnostic RL | 2024 | 2412.06685 |
| 72 | SC-VLA: Self-Correcting VLA (fast/slow) | 2024 | 2405.17418 |
| 73 | CollabVLA: Self-Reflective VLA | 2025 | 2509.14889 |
| 74 | FailSafe: Reasoning & Recovery from Failures in VLAs | 2025 | 2510.01642 |
| 75 | CycleVLA: Proactive Self-Correcting VLA | 2026 | 2601.02295 |
| 76 | Sentinel-VLA: Metacognitive VLA | 2026 | 2605.01191 |
| 77 | Reflective Self-Adaptation for Self-Improving VLA | 2025 | 2510.12710 |

---

## Phase 2: Quality filter (written in batches)

### Legend
- **OA** = open access.
- **Login** = official version is behind a paywall or university login (IEEE Xplore). An arXiv version is always OA.
- **Citations** = Semantic Scholar `citationCount`, as of 2026-11-26.
- **Stages** (the user's pipeline):
  - **I** = human instruction parsing
  - **P** = high-level planning/reasoning (LLM/VLM)
  - **A** = low-level action generation (VLA)
  - **S** = simulation
  - **R** = real robot
  - **C** = correction/feedback/replanning loop
- **Wrist cam:** Y = uses a wrist camera; N = third-person/head camera only; ? = not re-verified.

## (1) KEEP table

### Batch A: base end-to-end VLAs (the "named base systems" that later papers improve on)

| Title | Year | Venue | Official link (+ OA/login) | arXiv | Citations (2026-11-26) | Rel. 1–5 | Pipeline stages | Base system improved / problem solved | Real robot? | Wrist cam? | Justification |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RT-1: Robotics Transformer for Real-World Control at Scale | 2022 (RSS 2023) | RSS 2023 | [roboticsproceedings rss19/p025](https://www.roboticsproceedings.org/rss19/p025.html) (OA) | [2212.06817](https://arxiv.org/abs/2212.06817) | 3341 | 3 | I, A, R | Problem: does a single high-capacity transformer absorb large, diverse real-robot data (130k episodes, 700+ tasks)? It is the executor used by SayCan and PaLM-E (seeds) | Yes (Everyday Robots mobile manipulator) | N | The root of the RT lineage, and the low-level policy under the seed planners. It has no language reasoning and no correction loop, which is exactly what RT-2 and RT-H fix. |
| RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control | 2023 | CoRL 2023 | [PMLR v229 zitkovich23a](https://proceedings.mlr.press/v229/zitkovich23a.html) (OA) | [2307.15818](https://arxiv.org/abs/2307.15818) | 5419 | 4 | I, (P), A, R | Improves RT-1: co-fine-tuning a web-scale VLM (PaLI-X/PaLM-E) with actions as text tokens yields semantic generalisation RT-1 lacks | Yes | N | Coined "VLA". It is the base system that RT-H, ECoT-style reasoning and OpenVLA react against. It is closed-weight, with slow inference (1–3 Hz on cloud TPU) and no explicit correction loop. |
| Octo: An Open-Source Generalist Robot Policy | 2024 | RSS 2024 | [rss20/p090](https://www.roboticsproceedings.org/rss20/p090.html) (OA) | [2405.12213](https://arxiv.org/abs/2405.12213) | 2388 | 3 | I, A, R | Problem: generalist policies were closed and inflexible. Octo is an open transformer diffusion policy trained on 800k Open X-Embodiment episodes, with flexible observation/action heads | Yes (9 platforms) | Y (optional wrist input) | The open base policy later improved by ConRFT, RLDG and V-GPS. It accepts wrist-camera input, which matches the user's wrist-only preference. Code and weights are open. |
| OpenVLA: An Open-Source Vision-Language-Action Model | 2024 | CoRL 2024 | [PMLR v270 kim25c](https://proceedings.mlr.press/v270/kim25c.html) (OA) | [2406.09246](https://arxiv.org/abs/2406.09246) | 4735 | 4 | I, A, R | Improves RT-2 (closed, 55B) with an open 7B Prismatic/Llama-2 VLA. It beats RT-2-X by 16.5% absolute with 7× fewer params, and supports LoRA fine-tuning | Yes (WidowX, Franka) | N (single third-person image) | The most-extended open base VLA: OFT, TraceVLA, ECoT, RoboMonkey, VLA-RL, SimpleVLA-RL, iRe-VLA, MiniVLA. Its stated limits (single image, ~6 Hz, no action chunking) define many later papers. |
| π0: A Vision-Language-Action Flow Model for General Robot Control | 2024 (RSS 2025) | RSS 2025 | [rss21/p010](https://www.roboticsproceedings.org/rss21/p010.html) (OA) | [2410.24164](https://arxiv.org/abs/2410.24164) | 3883 | 4 | I, A, R (P via external high-level VLM in paper) | Improves autoregressive VLAs (RT-2/OpenVLA) by adding a flow-matching "action expert" on PaliGemma. Outputs 50 Hz action chunks for dexterous tasks (laundry folding) | Yes (7 platforms incl. bimanual) | Y (base + wrist cams) | Passes the venue check (published at RSS 2025; it is not an arXiv-only tech report). It is the base for π0.5, Hi Robot, KI, RTC, FAST, OneTwoVLA and DexVLA comparisons. Weights are open (openpi). |
| FAST: Efficient Action Tokenization for VLA Models (π0-FAST) | 2025 | RSS 2025 | [rss21/p012](https://www.roboticsproceedings.org/rss21/p012.html) (OA) | [2501.09747](https://arxiv.org/abs/2501.09747) | 922 | 3 | A, R | Fixes autoregressive VLAs' failure on high-frequency dexterous data (per-dim binning). DCT-based tokenization lets AR π0-FAST match diffusion π0 with 5× less training time | Yes | Y | A core action-representation fix used by many later VLAs. It is not a planner and has no correction loop, but it is directly relevant to choosing the VLA's action head. |
| RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation | 2024 | ICLR 2025 | [OpenReview yAzN4tz7oI](https://openreview.net/forum?id=yAzN4tz7oI) (OA) | [2410.07864](https://arxiv.org/abs/2410.07864) | 1120 | 3 | I, A, R | Problem: bimanual data scarcity and multimodal action distributions. A 1.2B diffusion transformer with a physically interpretable unified action space, pretrained cross-embodiment | Yes (ALOHA dual-arm) | Y (2 wrist + 1 exterior) | The leading open bimanual diffusion VLA, and a common baseline. Wrist cameras are central to its observation space. |
| π0.5: a VLA Model with Open-World Generalization (SEED) | 2025 | CoRL 2025 | [PMLR v305 black25a](https://proceedings.mlr.press/v305/black25a.html) (OA) | [2504.16054](https://arxiv.org/abs/2504.16054) | 3045 | 5 | I, P, A, R, (C: re-predicts subtask every step) | Improves π0: co-training on heterogeneous data, with a hierarchical "predict subtask text then actions" in one model. Enables cleaning unseen homes | Yes (mobile manipulators in real homes) | Y | Seed paper. It is **published at CoRL 2025**, contrary to the brief's assumption that it is a tech report. It is the reference hierarchical-in-one-model VLA. |

### Batch B: hierarchical VLAs, reasoning VLAs, and correction-capable VLAs (highest relevance to the user's pipeline)

| Title | Year | Venue | Official link (+ OA/login) | arXiv | Citations | Rel. | Stages | Base system improved / problem solved | Real robot? | Wrist cam? | Justification |
|---|---|---|---|---|---|---|---|---|---|---|---|
| RT-H: Action Hierarchies Using Language | 2024 | RSS 2024 | [rss20/p049](https://www.roboticsproceedings.org/rss20/p049.html) (OA) | [2403.01823](https://arxiv.org/abs/2403.01823) | 298 | 5 | I, P, A, R, **C** | Improves RT-2. It first predicts a "language motion" ("move arm forward"), then the action. Humans correct the robot by editing the language motion, and these corrections are used for further training | Yes | N | The clearest "fix a named base VLA plus a human correction loop" paper in this slice. It shares data across tasks via the motion level, and the correction interface is in language rather than teleoperation. |
| Yell At Your Robot (YAY Robot): Improving On-the-Fly from Language Corrections | 2024 | RSS 2024 | [rss20/p025](https://www.roboticsproceedings.org/rss20/p025.html) (OA) | [2403.12910](https://arxiv.org/abs/2403.12910) | 190 | 5 | I, P, A, R, **C** | Problem: long-horizon dexterous tasks fail with flat policies. A high-level language policy plus a language-conditioned low-level policy. Real-time verbal corrections override the high level, and are then used to fine-tune it | Yes (ALOHA bimanual) | Y | A hierarchical language-interface VLA system with a human-in-the-loop correction loop that improves the planner over time. This directly matches the user's feedback-loop goal. |
| Interactive Language: Talking to Robots in Real Time | 2022 | IEEE RA-L 2023 (per S2) | IEEE Xplore (RA-L; Login). DOI not retrieved, see S2 record | [2210.06407](https://arxiv.org/abs/2210.06407) | 376 | 4 | I, A, R, **C** | Problem: robots cannot take real-time natural-language guidance. A language-conditioned visuomotor policy trained on ~600k language-annotated trajectories accepts continuous corrective speech during execution | Yes (UR5 tabletop, 87% on 87k instructions) | N | An early real-time language-feedback policy. PaLM-E (seed) used it as a low-level executor. Pre-VLM, but it established the "language correction to policy" interface. Dataset released (Language-Table). |
| Hi Robot: Open-Ended Instruction Following with Hierarchical VLA Models | 2025 | ICML 2025 | [PMLR v267 shi25d](https://proceedings.mlr.press/v267/shi25d.html) (OA) | [2502.19417](https://arxiv.org/abs/2502.19417) | 366 | 5 | I, P, A, R, **C** | Improves π0 (a flat VLA cannot follow complex, open-ended prompts or mid-task feedback). A high-level VLM generates low-level language commands for π0, and incorporates user interjections and corrections ("that's not trash") during execution | Yes (single-arm, bimanual, mobile) | Y | A hierarchical VLA with a correction loop through language interjections, on a named base (π0). It reports better instruction following than GPT-4o as the high level. |
| Robotic Control via Embodied Chain-of-Thought Reasoning (ECoT) | 2024 | CoRL 2024 | [PMLR v270 zawalski25a](https://proceedings.mlr.press/v270/zawalski25a.html) (OA) | [2407.08693](https://arxiv.org/abs/2407.08693) | 487 | 5 | I, P, A, R, **C** (human edits to reasoning) | Improves OpenVLA (no reasoning before acting). Trains it to emit plan, sub-task, motion, gripper position and bounding boxes before actions: +28% absolute success. Humans can correct failures by editing the reasoning text | Yes (WidowX/Bridge) | N | A reasoning VLA on a named base, with an interpretable failure-correction interface. Code and data are open. The main cost is slower inference, addressed by later follow-ups. |
| CoT-VLA: Visual Chain-of-Thought Reasoning for VLA Models | 2025 | CVPR 2025 | [CVF open access](https://openaccess.thecvf.com/content/CVPR2025/html/Zhao_CoT-VLA_Visual_Chain-of-Thought_Reasoning_for_Vision-Language-Action_Models_CVPR_2025_paper.html) (OA) | [2503.22020](https://arxiv.org/abs/2503.22020) | 707 | 4 | I, P (visual subgoal), A, R | Improves direct input-to-action VLAs (OpenVLA-style), which lack temporal planning. Autoregressively predicts a future subgoal image, then the action chunk. Reports +17% on real tasks | Yes (Franka) | N? | Visual rather than textual CoT. Highly cited. It is a natural comparison point for the user's "VLM plans, VLA acts" stage. No explicit correction loop. |
| ThinkAct: VLA Reasoning via Reinforced Visual Latent Planning (SEED) | 2025 | NeurIPS 2025 | [OpenReview 72UR53jN7T](https://openreview.net/forum?id=72UR53jN7T) (OA) | [2507.16815](https://arxiv.org/abs/2507.16815) | 202 | 4 | I, P, A, S, (C: shown qualitatively) | Problem: end-to-end VLAs plan poorly over long horizons. An RL-trained reasoning MLLM produces a visual latent plan for a DiT action model | **No (sim only)** | ? | Seed. Kept because it is peer-reviewed and a seed, but note it fails the real-robot check and its self-correction is only qualitative. |
| HAMSTER: Hierarchical Action Models for Open-World Robot Manipulation (SEED) | 2025 | ICLR 2025 | [OpenReview h7aQxzKbq6](https://openreview.net/forum?id=h7aQxzKbq6) (OA) | [2502.05485](https://arxiv.org/abs/2502.05485) | 189 | 4 | I, P (2D path), A, R | Improves OpenVLA-style monolithic VLAs (need in-domain data, poor viewpoint robustness). A VLM draws a 2D path, and a 3D policy (RVT-2 / 3D Diffuser Actor) follows it | Yes | N (RGB-D third-person) | Seed. Hierarchical; it does not replan. |
| OneTwoVLA: A Unified VLA Model with Adaptive Reasoning | 2025 | ICLR 2026 | [OpenReview tWMfhoP3as](https://openreview.net/forum?id=tWMfhoP3as) (OA) | [2505.11917](https://arxiv.org/abs/2505.11917) | 143 | 5 | I, P, A, R, **C** | Problem: dual-system VLAs separate reasoning from acting, and flat VLAs do not reason. One model switches adaptively between explicit reasoning at critical moments and acting. Covers error detection and recovery plus human interaction | Yes (long-horizon dexterous tasks, e.g. hotpot, cocktails) | ? (π0-based; likely Y, not re-verified) | Explicitly lists "error detection and recovery" and "natural human-robot interaction" as evaluated capabilities, so it is a strong fit for the feedback-loop stage. |
| MolmoAct: Action Reasoning Models that can Reason in Space | 2025 | ICRA 2026 | [IEEE Xplore DOI 10.1109/ICRA57385.2026.11696546](https://doi.org/10.1109/ICRA57385.2026.11696546) (Login) | [2508.07917](https://arxiv.org/abs/2508.07917) | 259 | 5 | I, P (depth tokens + 2D trajectory trace), A, R, **C** (user trajectory steering) | Improves flat VLAs (π0, OpenVLA) with a 3-stage "perceive depth → plan trace → act" reasoning. Users can steer the robot by editing or drawing the trajectory trace. Reports +10%/+22.7% task progression over π0-FAST in real fine-tuning | Yes (Franka single-arm and bimanual) | ? | A fully open (weights, code, data) action-reasoning model with an explicit human-editable plan. That plan-editing is conceptually close to the SHRIMP baseline. |
| Phoenix: A Motion-based Self-Reflection Framework for Fine-grained Robotic Action Correction | 2025 | CVPR 2025 | [CVF open access](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_Phoenix_A_Motion-based_Self-Reflection_Framework_for_Fine-grained_Robotic_Action_Correction_CVPR_2025_paper.html) (OA) | [2504.14588](https://arxiv.org/abs/2504.14588) | 34 | 5 | P (reflection), A, S, R, **C** | Problem: VLM reflection produces semantic corrections that low-level policies cannot execute. It uses motion instructions as the bridge (MLLM reflects → motion correction → diffusion policy executes) and learns continually from corrections | Yes | ? | A self-correction loop that turns reflection into executable fine-grained motion. It directly addresses Inner Monologue's limitation that "low-level policies can't read feedback". |
| RoboMonkey: Scaling Test-Time Sampling and Verification for VLAs | 2025 | CoRL 2025 | [PMLR v305 kwok25a](https://proceedings.mlr.press/v305/kwok25a.html) (OA) | [2506.17811](https://arxiv.org/abs/2506.17811) | 96 | 4 | A, S, R, **C** (verify-and-select each step) | Improves OpenVLA (and other VLAs) at deployment. It samples actions, perturbs and votes, then a VLM verifier picks the best. +25% absolute on OOD tasks | Yes | N (Bridge-style) | A test-time verification loop layered on a named base VLA without retraining it. The verifier is trained on synthetic data. |
| Steering Your Generalists (V-GPS): Improving Robotic Foundation Models via Value Guidance | 2024 | CoRL 2024 | [PMLR v270 nakamoto25a](https://proceedings.mlr.press/v270/nakamoto25a.html) (OA) | [2410.13816](https://arxiv.org/abs/2410.13816) | 186 | 4 | A, R, **C** (value re-ranking) | Improves Octo, OpenVLA, RT-1-X and others: an offline-RL value function re-ranks sampled actions at deployment. Plug-and-play, with no fine-tuning of the generalist | Yes (WidowX, 12 tasks) | N | A lightweight "critic on top of a base VLA" pattern. The ancestor of RoboMonkey-style test-time steering. |
| HiRT: Enhancing Robotic Control with Hierarchical Robot Transformers | 2024 | CoRL 2024 | [PMLR v270 zhang25b](https://proceedings.mlr.press/v270/zhang25b.html) (OA) | [2410.05273](https://arxiv.org/abs/2410.05273) | 109 | 4 | I, P (slow VLM latent), A (fast policy), R | Improves RT-2/OpenVLA-style VLAs (slow, low control frequency). A slow VLM produces latent conditioning at low rate, and a lightweight fast policy runs at high rate | Yes | ? | An early dual-system (slow VLM + fast policy) VLA. It helps the user frame where the LLM/VLM and VLA split in the pipeline. |
| Long-VLA: Unleashing Long-Horizon Capability of VLA Models | 2025 | CoRL 2025 | [PMLR v305 fan25a](https://proceedings.mlr.press/v305/fan25a.html) (OA) | [2508.19958](https://arxiv.org/abs/2508.19958) | 81 | 4 | I, A, S, R | Problem: VLAs fail on long-horizon tasks because of skill chaining. Phase-aware input masking (moving vs interaction phases) in an end-to-end VLA. Introduces the L-CALVIN benchmark | Yes | ? | End-to-end long-horizon fix that does not need an external planner. Relevant as the "VLA-only" alternative to a hierarchical planner. |
| DexGraspVLA: A VLA Framework Towards General Dexterous Grasping | 2025 | AAAI 2026 | AAAI 2026 proceedings (OJS; OA). Exact URL not retrieved; DBLP key conf/aaai/ZhongHLZCGZLYLY26 | [2502.20900](https://arxiv.org/abs/2502.20900) | 152 | 4 | I, P (VLM planner), A (diffusion controller), R, (C: planner monitors and retries) | Problem: dexterous grasping generalisation in cluttered scenes. A hierarchical system: pre-trained VLM high-level planner plus diffusion low-level controller on domain-invariant features. 90%+ zero-shot success | Yes (arm + dexterous hand) | Y (head + wrist) | A hierarchical VLM→policy system on an arm. It uses a wrist camera and has a planner-in-the-loop. Code is open. |
| CollabVLA: Self-Reflective VLA Model Dreaming Together with Human | 2025 | ICRA 2026 | [OpenReview vjf6lpAjMW](https://openreview.net/forum?id=vjf6lpAjMW) (ICRA 2026 record; official IEEE Xplore version: Login) | [2509.14889](https://arxiv.org/abs/2509.14889) | 7 | 5 | I, P, A, **C** (self-reflection + asks human) | Problem: prior VLAs overfit to their domain, have uninterpretable reasoning, and slow generative "dreaming" agents. MoE of VLM reflective reasoning and a diffusion action head. Self-reflects and proactively asks humans for guidance under uncertainty or repeated failure | ? (not re-verified) | ? | Low citations, but that is acceptable for a late-2025 paper (≥5). One of the few published VLAs whose loop explicitly includes the human as the correction channel. |
| FailSafe: Reasoning and Recovery from Failures in VLA Models | 2025 | IROS 2026 (per arXiv comment) | IEEE Xplore (Login). Exact URL not retrieved | [2510.01642](https://arxiv.org/abs/2510.01642) | 55 | 4 | S (failure generation), P (recovery VLM), A, **C** | Improves π0-FAST, OpenVLA and OpenVLA-OFT, which cannot recover from failures. It auto-generates failure cases with executable recovery actions in simulation, and trains FailSafe-VLM to detect failures and output recovery actions | ? (not re-verified) | ? | The core contribution overlaps the sim data-generation slice, but the deliverable is a recovery module that wraps named base VLAs. Flag this for de-duplication with that researcher. |

### Batch C: enhancement lineages (efficiency, action head, spatial/3D, RL fine-tuning, video/latent pretraining)

| Title | Year | Venue | Official link (+ OA/login) | arXiv | Citations | Rel. | Stages | Base system improved / problem solved | Real robot? | Wrist cam? | Justification |
|---|---|---|---|---|---|---|---|---|---|---|---|
| OpenVLA-OFT: Fine-Tuning VLA Models: Optimizing Speed and Success | 2025 | RSS 2025 | [rss21/p017](https://www.roboticsproceedings.org/rss21/p017.html) (OA) | [2502.19645](https://arxiv.org/abs/2502.19645) | 1306 | 4 | I, A, S, R | Improves OpenVLA (slow AR decoding, poor at high-frequency bimanual tasks). Parallel decoding, action chunking, continuous actions and L1 loss give 25–50× faster inference and 97.1% on LIBERO; FiLM improves language grounding | Yes (ALOHA bimanual) | Y (adds wrist cams) | The canonical "fix the named base's stated limits" paper. Also the base for SimpleVLA-RL. Code is open. |
| TinyVLA: Fast, Data-Efficient VLA Models | 2024 | IEEE RA-L 2025 | [IEEE Xplore DOI 10.1109/LRA.2025.3544909](https://doi.org/10.1109/LRA.2025.3544909) (Login) | [2409.12514](https://arxiv.org/abs/2409.12514) | 515 | 3 | I, A, R | Improves OpenVLA (slow inference, needs large robot-data pretraining). Compact VLM plus diffusion policy decoder, with no robot-data pretraining | Yes | ? | An efficiency and data-efficiency fix on a named base. Useful if the user needs a VLA that runs on-board. |
| DiffusionVLA (Diffusion-VLA): Scaling Robot Foundation Models via Unified Diffusion and Autoregression | 2024 | ICML 2025 | [PMLR v267 wen25g](https://proceedings.mlr.press/v267/wen25g.html) (OA) | [2412.03293](https://arxiv.org/abs/2412.03293) | 58 | 3 | I, P (self-generated reasoning), A, R | Problem: AR VLAs are poor at continuous actions, and diffusion policies lack reasoning. AR reasoning is injected into a diffusion action head via a reasoning-injection module | Yes (Franka, bimanual) | ? | A hybrid reasoning plus diffusion VLA. Interpretable reasoning text, but no correction loop. The arXiv title differs from the ICML title. |
| HybridVLA: Collaborative Diffusion and Autoregression in a Unified VLA | 2025 | ICLR 2026 | OpenReview (ICLR 2026 Poster; two records found: [H1KDMNOKQn](https://openreview.net/forum?id=H1KDMNOKQn) / [PklMD8PwUy](https://openreview.net/forum?id=PklMD8PwUy); OA) | [2503.10631](https://arxiv.org/abs/2503.10631) | 237 | 3 | I, A, S, R | Improves diffusion-head VLAs (CogACT/π0-style), which do not exploit the LLM's token-level reasoning. Diffusion and AR are combined in one LLM with collaborative ensembling. +14% sim / +19% real | Yes | ? | Action-head design lineage. Check which OpenReview record is canonical before citing. |
| DexVLA: VLM with Plug-In Diffusion Expert for General Robot Control | 2025 | CoRL 2025 | [PMLR v305 wen25b](https://proceedings.mlr.press/v305/wen25b.html) (OA) | [2502.05855](https://arxiv.org/abs/2502.05855) | 281 | 4 | I, P (sub-step reasoning), A, R | Improves π0/OpenVLA/Octo (limited action representation, costly training). A 1B diffusion action expert with a 3-stage embodiment curriculum. Handles long-horizon laundry folding with sub-step reasoning | Yes (multiple embodiments incl. dexterous) | Y | Strong cross-embodiment results with a named comparison against π0. Code is open. |
| Dita: Scaling Diffusion Transformer for Generalist VLA Policy | 2025 | ICCV 2025 | [CVF open access](https://openaccess.thecvf.com/content/ICCV2025/html/Hou_Dita_Scaling_Diffusion_Transformer_for_Generalist_Vision-Language-Action_Policy_ICCV_2025_paper.html) (OA) | [2503.19757](https://arxiv.org/abs/2503.19757) | 108 | 3 | I, A, S, R | Improves Octo/OpenVLA-style shallow action heads. In-context conditioning of a causal transformer that denoises action chunks directly over raw visual tokens. 10-shot real-world adaptation | Yes (Franka) | ? | An open, scalable diffusion VLA policy. Moderate relevance (action head only). |
| FLOWER: Democratizing Generalist Robot Policies with Efficient Vision-Language-Flow Models | 2025 | CoRL 2025 | [PMLR v305 reuss25a](https://proceedings.mlr.press/v305/reuss25a.html) (OA) | [2509.04996](https://arxiv.org/abs/2509.04996) | 84 | 3 | I, A, S, R | Improves large VLAs (π0/OpenVLA: costly to pretrain and run). A ~950M VLA with intermediate-modality fusion and action-specific global-AdaLN. Pretrained in about 200 H100 hours | Yes | ? | An efficient open VLA, suited to labs with limited compute. |
| SpatialVLA: Exploring Spatial Representations for VLA Models | 2025 | RSS 2025 | [rss21/p011](https://www.roboticsproceedings.org/rss21/p011.html) (OA) | [2501.15830](https://arxiv.org/abs/2501.15830) | 704 | 3 | I, A, S, R | Improves 2D-only VLAs (OpenVLA/RT-2). Ego3D position encoding plus adaptive action grids for cross-embodiment spatial reasoning | Yes (WidowX, Franka) | N | The 3D/spatial lineage. Open weights. |
| PointVLA: Injecting the 3D World into VLA Models | 2025 | IEEE RA-L 2026 (OpenReview record) | [OpenReview 2EbNuK525w](https://openreview.net/forum?id=2EbNuK525w) record; official IEEE Xplore (Login) | [2503.07511](https://arxiv.org/abs/2503.07511) | 141 | 3 | I, A, R | Improves pretrained 2D VLAs (DexVLA/π0-style) by adding point-cloud input via a lightweight injector, without retraining the backbone | Yes | ? | A 3D upgrade path for an existing VLA without full retraining. The venue comes from an OpenReview record (RA-L 2026); confirm on IEEE Xplore. |
| Knowledge Insulating VLA Models: Train Fast, Run Fast, Generalize Better | 2025 | NeurIPS 2025 (spotlight) | [OpenReview cb0xbZ3APM](https://openreview.net/forum?id=cb0xbZ3APM) (OA) | [2505.23705](https://arxiv.org/abs/2505.23705) | 207 | 3 | I, A, R | Improves π0. Training the continuous action expert degrades the VLM's knowledge and slows training. It stops gradients from the action expert into the VLM and co-trains with FAST tokens | Yes | Y | A direct fix of a named base (π0). It is the training recipe behind π0.5-KI. |
| Real-Time Execution of Action Chunking Flow Policies (RTC) | 2025 | NeurIPS 2025 | [OpenReview UkR2zO5uww](https://openreview.net/forum?id=UkR2zO5uww) (OA) | [2506.07339](https://arxiv.org/abs/2506.07339) | 451 | 3 | A, S, R | Improves π0/π0.5 deployment: inference latency causes pauses and jerky transitions between chunks. It freezes the executing actions and inpaints the next chunk, with no retraining | Yes | Y | A deployment-level fix that matters for any real-robot VLA pipeline. |
| ConRFT: Reinforced Fine-tuning Method for VLA Models via Consistency Policy | 2025 | RSS 2025 | [rss21/p019](https://www.roboticsproceedings.org/rss21/p019.html) (OA) | [2502.05450](https://arxiv.org/abs/2502.05450) | 215 | 4 | A, R, **C** (human interventions during online RL) | Improves Octo (SFT on limited demos is inconsistent on contact-rich tasks). Offline Cal-QL+BC, then online consistency-policy RL with human interventions. 96.3% on 8 real tasks in about 45–90 min | Yes (Franka) | Y (wrist + side) | Real-world RL fine-tuning of a named base VLA, with a human correction loop. Code is open. |
| RLDG: Robotic Generalist Policy Distillation via Reinforcement Learning | 2024 | RSS 2025 | [rss21/p028](https://www.roboticsproceedings.org/rss21/p028.html) (OA) | [2412.09858](https://arxiv.org/abs/2412.09858) | 69 | 4 | A, R | Improves OpenVLA/Octo fine-tuning (human demos are suboptimal for precise tasks). RL specialists (HIL-SERL) generate data to fine-tune generalists: up to 40% higher success | Yes (connector insertion, assembly) | Y | Shows RL-generated data is better than human teleop data for fine-tuning a VLA. |
| iRe-VLA: Improving VLA Model with Online Reinforcement Learning | 2025 | ICRA 2025 | [IEEE Xplore DOI 10.1109/ICRA55743.2025.11127299](https://doi.org/10.1109/ICRA55743.2025.11127299) (Login) | [2501.16664](https://arxiv.org/abs/2501.16664) | 154 | 4 | A, S, R | Problem: online RL on large VLAs is unstable and costly. It alternates RL (on a lightweight action head) with SFT to keep the VLM stable | Yes | ? | An early stable recipe for online RL improvement of a VLA. Real and sim validation. |
| SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning | 2025 | ICLR 2026 | [OpenReview TQhSodCM4r](https://openreview.net/forum?id=TQhSodCM4r) (OA) | [2509.09674](https://arxiv.org/abs/2509.09674) | 226 | 4 | A, **S** (RL in sim), (R?) | Improves OpenVLA-OFT (SFT data scarcity, poor distribution-shift generalisation). Outcome-reward GRPO-style RL in simulation: state of the art on LIBERO, beats π0 on RoboTwin | ? (abstract reports sim; paper reportedly has sim-to-real, not re-verified) | ? | The best published example of "train in simulation with RL, then deploy". This maps onto the user's Simulation → Real stage. Confirm real-robot results before relying on them. |
| UniVLA: Learning to Act Anywhere with Task-centric Latent Actions | 2025 | RSS 2025 | [rss21/p014](https://www.roboticsproceedings.org/rss21/p014.html) (OA) | [2505.06111](https://arxiv.org/abs/2505.06111) | 614 | 3 | I, A, S, R | Improves OpenVLA-style VLAs (need action-labelled data from one embodiment). Task-centric latent actions learned from videos give cross-embodiment planning with less compute | Yes | N? | Latent-action lineage. Code is open. |
| LAPA: Latent Action Pretraining from Videos | 2024 | ICLR 2025 | [OpenReview VYOe2eBQeh](https://openreview.net/forum?id=VYOe2eBQeh) (OA) | [2410.11758](https://arxiv.org/abs/2410.11758) | 467 | 3 | I, A, R | Problem: VLA pretraining needs action labels. It pretrains a VLA on latent actions from action-free (incl. human) videos. Beats OpenVLA in cross-embodiment real-world tasks | Yes | N | Addresses HAMSTER's future-work item "train on human video" from the VLA side. |
| TraceVLA: Visual Trace Prompting Enhances Spatial-Temporal Awareness | 2024 | ICLR 2025 | [OpenReview b1CVu9l5GO](https://openreview.net/forum?id=b1CVu9l5GO) (OA) | [2412.10345](https://arxiv.org/abs/2412.10345) | 384 | 4 | I, P (visual trace), A, S, R | Improves OpenVLA, which lacks spatial-temporal awareness of motion history. Overlays point-tracking traces on the input image: +10% SimplerEnv, 3.5× on real tasks | Yes (WidowX) | N | A trace-as-interface idea related to HAMSTER and RT-Trajectory, on a named base. |
| RT-Trajectory: Robotic Task Generalization via Hindsight Trajectory Sketches | 2023 | ICLR 2024 (spotlight) | [OpenReview F1TKzG8LJO](https://openreview.net/forum?id=F1TKzG8LJO) (OA) | [2311.01977](https://arxiv.org/abs/2311.01977) | 199 | 4 | I, P (2D sketch from human/VLM/video), A, R | Improves RT-1/RT-2 generalisation (language under-specifies motion). The policy is conditioned on coarse 2D trajectory sketches, which humans or VLMs can supply | Yes | N | The ancestor of HAMSTER/MolmoAct trace conditioning. A human-drawable sketch is a natural correction interface. |
| GR-1: Large-Scale Video Generative Pre-training for Visual Robot Manipulation | 2023 | ICLR 2024 | [OpenReview NxoFmGgWC9](https://openreview.net/forum?id=NxoFmGgWC9) (OA) | [2312.13139](https://arxiv.org/abs/2312.13139) | 602 | 3 | I, A, S, R | Problem: robot data scarcity. A GPT-style model pretrained on video prediction (Ego4D) then fine-tuned to jointly predict actions and future frames. CALVIN 88.9% → 94.9% | Yes | Y (static + gripper cam) | Video-pretraining lineage, leading to GR-2/GR-3 (tech reports, discarded below). |
| Video Prediction Policy (VPP) | 2024 | ICML 2025 (spotlight) | [PMLR v267 hu25g](https://proceedings.mlr.press/v267/hu25g.html) (OA) | [2412.14803](https://arxiv.org/abs/2412.14803) | 480 | 3 | I, A, S, R | Improves policies that use static vision encoders. Uses predictive visual representations from a fine-tuned video diffusion model | Yes (incl. dexterous hand) | Y? | Video-prediction lineage. High uptake. |
| Seer: Predictive Inverse Dynamics Models are Scalable Learners | 2024 | ICLR 2025 (oral) | [OpenReview meRCKuUpmc](https://openreview.net/forum?id=meRCKuUpmc) (OA) | [2412.15109](https://arxiv.org/abs/2412.15109) | 248 | 3 | I, A, S, R | Problem: vision and action are learned separately. End-to-end foresight (predict future image) plus inverse dynamics | Yes | Y | A strong end-to-end language-conditioned policy. Less VLM-centric, so borderline for the "VLA" label. |
| UP-VLA: Unified Understanding and Prediction Model for Embodied Agent | 2025 | ICML 2025 | [PMLR v267 zhang25w](https://proceedings.mlr.press/v267/zhang25w.html) (OA) | [2501.18867](https://arxiv.org/abs/2501.18867) | 124 | 3 | I, A, S, R | Improves VLM-based VLAs, whose pretraining favours high-level semantics over low-level spatial and dynamics information. Joint understanding plus future prediction | Yes | ? | Prediction-augmented VLA. Moderate relevance. |
| LLaRA: Supercharging Robot Learning Data for Vision-Language Policy | 2024 | ICLR 2025 | [OpenReview iVxxgZlXh6](https://openreview.net/forum?id=iVxxgZlXh6) (OA) | [2406.20095](https://arxiv.org/abs/2406.20095) | 73 | 3 | I, A, S, R | Problem: VLMs are not natively policies. It reformulates BC data into conversation-style instruction tuning, plus auxiliary self-supervised data | Yes | N | A VLM-as-policy recipe with open code. |
| Magma: A Foundation Model for Multimodal AI Agents | 2025 | CVPR 2025 | [CVF open access](https://openaccess.thecvf.com/content/CVPR2025/html/Yang_Magma_A_Foundation_Model_for_Multimodal_AI_Agents_CVPR_2025_paper.html) (OA) | [2502.13130](https://arxiv.org/abs/2502.13130) | 199 | 3 | I, P (Set-of-Mark/Trace-of-Mark), A, R | Problem: VLMs lack spatial-temporal action grounding. Set-of-Mark and Trace-of-Mark pretraining for UI and robot agents. Outperforms OpenVLA on manipulation | Yes (WidowX) | N | An agentic foundation model covering both digital and robot actions. Moderate relevance. |
| GraspVLA: Grasping Foundation Model Pre-trained on Billion-scale Synthetic Action Data | 2025 | CoRL 2025 | [PMLR v305 deng25a](https://proceedings.mlr.press/v305/deng25a.html) (OA) | [2505.03233](https://arxiv.org/abs/2505.03233) | 170 | 4 | I, A, **S → R** (zero-shot sim-to-real) | Problem: real-robot data is costly. A VLA pretrained only on synthetic (sim) action data, co-trained with internet grounding. Zero-shot real-world grasping | Yes | ? (not re-verified) | The clearest published VLA instance of the user's "Simulation → Real" stage. Overlaps the sim-data slice, but the contribution is the VLA. |
| InstructVLA: VLA Instruction Tuning from Understanding to Manipulation | 2025 | ICLR 2026 | [OpenReview tsxwloasw5](https://openreview.net/forum?id=tsxwloasw5) (OA) | [2507.17520](https://arxiv.org/abs/2507.17520) | 87 | 3 | I, P (textual reasoning), A, S, R | Improves SpatialVLA/OpenVLA (VLA fine-tuning destroys multimodal reasoning). MoE adaptation keeps reasoning: +33% over SpatialVLA, +96% over fine-tuned OpenVLA on SimplerEnv-Instruct | Yes (abstract mentions real-world) | ? | Keeps the VLM "thinking" while acting. Relevant to instruction parsing. |
| ChatVLA: Unified Multimodal Understanding and Robot Control | 2025 | EMNLP 2025 | ACL Anthology (EMNLP 2025, pp. 5377–5395; OA). Exact URL not retrieved | [2502.14420](https://arxiv.org/abs/2502.14420) | 157 | 3 | I, P, A, R | Improves VLAs (OpenVLA/ECoT) suffering spurious forgetting and task interference between VQA and control. Phased alignment plus MoE | Yes | ? | Same "keep VLM ability" lineage as InstructVLA and KI. |
| RoboMamba: Efficient VLA Model for Robotic Reasoning and Manipulation | 2024 | NeurIPS 2024 | [OpenReview JxOQeg1NkH](https://openreview.net/forum?id=JxOQeg1NkH) (OA) | [2406.04339](https://arxiv.org/abs/2406.04339) | 178 | 2 | I, P, A, S, R | Improves transformer MLLM VLAs (high inference cost). A Mamba backbone gives about 3× faster inference, with SE(3) pose prediction via a simple head | Yes (limited real demos) | ? | Efficiency lineage. It predicts end-effector poses rather than continuous control, so its relevance is lower. |

## (2) DISCARD table

| Title | Year | Reason |
|---|---|---|
| CogACT: Foundational VLA for Synergizing Cognition and Action (2411.19650) | 2024 | **Influential, but arXiv-only.** 539 citations. Neither the arXiv record nor OpenReview shows a venue (OpenReview shows CoRR only). Otherwise relevant: diffusion action module on an OpenVLA-style VLM, a key base for HybridVLA and Dita comparisons. User to decide. |
| GR00T N1: Open Foundation Model for Generalist Humanoid Robots (2503.14734) | 2025 | **Influential tech report, arXiv-only** (1928 citations). Humanoid focus. Dual-system VLM + DiT is relevant in design. |
| Gemini Robotics: Bringing AI into the Physical World (2503.20020) | 2025 | **Influential tech report, arXiv-only.** Closed model. The S2 entry is mis-matched (only 2 citations recorded), so its true uptake is much higher and the count is unreliable. |
| Gemini Robotics 1.5 (2510.03342) | 2025 | **Influential tech report, arXiv-only** (120 citations). Has an embodied-reasoning orchestrator plus VLA with "think before act". Relevant design, but not peer-reviewed. |
| π*0.6: a VLA That Learns From Experience (RECAP) (2511.14759) | 2025 | **Influential tech report, arXiv-only** (451 citations). RL from autonomous experience plus expert corrections on π0.6, so it is highly relevant to the correction loop. User to decide. |
| GR-2: Generative Video-Language-Action Model (2410.06158) | 2024 | **Tech report, arXiv-only** (394 citations). Video-pretraining successor of GR-1. |
| GR-3 Technical Report (2507.15493) | 2025 | **Tech report, arXiv-only** (122 citations). |
| SmolVLA (2506.01844) | 2025 | **Influential, arXiv-only** (811 citations; OpenReview shows CoRR only). Small, efficient VLA from LeRobot with asynchronous inference. Code is open. |
| RoboDual: Dual-System for Robotic Manipulation (2410.08001) | 2024 | **arXiv-only** (92 citations). It was submitted to ICLR 2025 but has no accepted-venue record. Relevant design: OpenVLA generalist plus diffusion specialist. |
| RIPT-VLA: Interactive Post-Training for VLA (2505.17016) | 2025 | **arXiv-only** (172 citations). OpenReview shows "Submitted to ICLR 2026" and a CVPR-2025 workshop poster, but no main-venue acceptance. |
| Hume: System-2 Thinking in VLA (2505.21432) | 2025 | **arXiv-only** (68 citations). Value-guided thinking over π0 with cascaded denoising. Relevant if it is published later. |
| PA-RL: Policy-Agnostic RL (2412.06685) | 2024 | Workshop-only (WRL@ICLR 2025 oral, FM-Wild workshop). No main-venue record. |
| RoboVLMs: What Matters in Building VLAs (2412.14058) | 2024 | Published in **Nature Machine Intelligence** ([DOI 10.1038/s42256-025-01168-7](https://doi.org/10.1038/s42256-025-01168-7); 115 citations), but it is an empirical design study and framework, not a system that fixes a base. Recommended as a background reference on VLA design choices. |
| 3D-VLA: 3D VLA Generative World Model (2403.09631) | 2024 | ICML 2024 ([PMLR v235 zhen24a](https://proceedings.mlr.press/v235/zhen24a.html); 455 citations). Mainly a 3D goal-generation and world model, evaluated offline and on benchmarks, with no real-robot closed-loop system. Relevance is low for a system knowledge base. |
| LLARP: LLMs as Generalizable Policies for Embodied Tasks (2310.17722) | 2023 | ICLR 2024 (138 citations), but it is Habitat mobile rearrangement, simulation only, with no real robot. Out of the robotic-arm system focus. |
| RoboFlamingo: VL Foundation Models as Effective Robot Imitators (2311.01378) | 2023 | ICLR 2024 spotlight (521 citations), but it is evaluated only in simulation (CALVIN). An early open VLA, superseded by OpenVLA. |
| DeeR-VLA: Dynamic Inference of MLLMs for Efficient Robot Execution (2411.02359) | 2024 | NeurIPS 2024 (172 citations), but it is simulation-only (CALVIN) and an efficiency-only contribution. |
| VLA-RL: Scalable RL for VLA (2505.18719) | 2025 | IROS 2026 per S2 (232 citations), but evaluated only in simulation (LIBERO). Borderline: re-include it if the user wants sim-only RL fine-tuning of OpenVLA. |
| SC-VLA: Self-Correcting VLA for Fast and Slow System Manipulation (2405.17418) | 2024 | No venue found (34 citations). Relevant self-correction design (a fast system acts, a slow system reflects on failures), but it fails the venue check. |
| CycleVLA: Proactive Self-Correcting VLA (2601.02295) | 2026 | arXiv-only (23 citations). Highly relevant: a progress-aware VLA plus a VLM failure predictor that triggers subtask backtracking. Re-check later for a venue. |
| Sentinel-VLA: Metacognitive VLA with Active Status Monitoring (2605.01191) | 2026 | arXiv-only (14 citations). Highly relevant (status monitor that triggers reasoning and error recovery). Re-check later. |
| Reflective Self-Adaptation for Self-Improving VLA (2510.12710) | 2025 | arXiv-only (12 citations). |

## (3) Possibly relevant but unverified

These came up during the search. Their venue, citations or content were **not** checked against primary sources in this pass.

- **DREAM-VLA: Dynamic Reflection and Error-Aware Mitigation (π0-based).** A search result linked an icml.cc/virtual/2025 page ([link](https://icml.cc/virtual/2025/50672)), but OpenReview returned only an unrelated "Dream-VLA". This may be a workshop poster. Verify before using.
- **MiniVLA / OpenVLA-Mini** (Stanford follow-up to OpenVLA). Not checked; it may be a blog post or report only.
- **Embodied-CoT follow-ups** (e.g., "Fast ECoT", "Training Strategies for Efficient Embodied Reasoning"). Not checked.
- **π0-based steering papers.** "From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment" ([RSS 2025 p076](https://www.roboticsproceedings.org/rss21/p076.html)) was seen in the RSS 2025 index. It is a VLM-in-the-loop runtime steering paper and likely relevant to the correction loop, but its content and citations were not checked.
- **Mobi-π: Mobilizing Your Robot Learning Policy** (CoRL 2025, [PMLR v305 yang25b](https://proceedings.mlr.press/v305/yang25b.html)). Seen in the index; mobile placement of a manipulation policy. Not checked.
- **Steering Your Diffusion Policy with Latent Space RL (DSRL)** (CoRL 2025, [PMLR v305 wagenmaker25a](https://proceedings.mlr.press/v305/wagenmaker25a.html)). Reportedly adapts π0 via latent-noise RL. Not checked.
- **SAFE / FIPER / failure-prediction-for-VLA papers.** Deliberately not covered (failure-detection-only slice).
- **The "cited by" lists of OpenVLA, RT-2 and π0** (thousands of citing papers) were **not exhaustively traversed**. The candidates came from known lineages, proceedings indexes and targeted searches instead, so a full cited-by sweep may surface further 2026 papers.

---

### Key takeaways (for the report writer)

- **Venue status of the brief's examples:**
  - π0 is at RSS 2025 ([rss21/p010](https://www.roboticsproceedings.org/rss21/p010.html)) and π0.5 is at CoRL 2025 ([PMLR v305 black25a](https://proceedings.mlr.press/v305/black25a.html)), so neither is an arXiv-only tech report.
  - The true influential arXiv-only items in this slice are GR00T N1, Gemini Robotics (1.0 and 1.5), π*0.6, GR-2/GR-3, CogACT and SmolVLA.
- **Strongest fits** for "named base + fixed limitation + correction loop":
  - RT-H (RT-2 → language motions + human corrections)
  - Hi Robot (π0 → hierarchical VLM + user interjections)
  - YAY Robot (verbal corrections improve the high-level policy)
  - ECoT (OpenVLA → reasoning, with editable reasoning for corrections)
  - MolmoAct (π0/OpenVLA → depth + trace reasoning, with user-steerable traces)
  - OneTwoVLA (error detection and recovery)
  - Phoenix (motion-level self-reflection)
  - ConRFT (Octo → real-world RL with human interventions)
  - RoboMonkey and V-GPS (test-time verifiers or critics on base VLAs)
  - CollabVLA (asks the human)
- **Wrist camera:**
  - Wrist cameras are standard in the π0 family, RDT-1B, OpenVLA-OFT (ALOHA), ConRFT/RLDG (HIL-SERL setups), YAY Robot, DexGraspVLA and GR-1.
  - OpenVLA, the RT family, ECoT, TraceVLA, HAMSTER and RoboMonkey use third-person views only.
  - No KEEP paper is validated as **wrist-camera-only**. This is a gap the user's pipeline could target.
- **Simulation → Real:**
  - The closest published VLA examples are GraspVLA (zero-shot sim-to-real from synthetic action data) and SimpleVLA-RL (RL in sim on OpenVLA-OFT; real-world transfer not re-verified).
  - Most VLA papers skip simulation at deployment time.

### Gaps
- Wrist-camera use for papers marked "?" was not re-verified from the full papers. The same applies to real-robot validation for CollabVLA, FailSafe and SimpleVLA-RL.
- Official URLs were not retrieved for Interactive Language (RA-L), DexGraspVLA (AAAI 2026), ChatVLA (EMNLP 2025) and FailSafe (IROS 2026). The venue is confirmed via S2, DBLP or the arXiv comment.
- HybridVLA has two ICLR 2026 OpenReview records; the canonical one is unconfirmed.
- S2 citation counts are for one date (2026-11-26). Google Scholar counts are typically higher.
