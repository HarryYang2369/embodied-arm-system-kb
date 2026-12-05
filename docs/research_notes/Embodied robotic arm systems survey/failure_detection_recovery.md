# Failure detection, explanation, recovery and correction loops for LLM/VLM/VLA-driven robot-arm manipulation (2022–2026)

Slice: the correction / feedback loop in the pipeline Human instruction → LLM/VLM/VLA → Simulation → Real robot. Checked 2026-11-26. 70 candidates screened. Result: 45 KEEP, 2 KEEP-WEAK (workshop only), 16 DISCARD, 7 "relevant but unverified".

Evidence used for each paper:
- Venue: PMLR, RSS and CVF index pages; OpenReview venue fields; arXiv comment fields; IEEE/ACM DOIs from Semantic Scholar.
- Citations: the Semantic Scholar batch API, all read on 2026-11-26.
- Real robot, wrist camera and code: an automated text scan of each paper's arXiv HTML full text, plus the abstracts. "No wrist cam mentioned" means the word "wrist" does not appear in the paper.

## Takeaways

### Takeaway
The field has moved through four stages:
- **2022–2023, LLM correction from human language:** LLM planners take corrections in human language (Correcting Plans, LILAC, KnowNo) or from text-level feedback (Inner Monologue → REFLECT, DoReMi).
- **2024, learned or VLM critics and supervisors:** RACER, AHA, Code-as-Monitor, Sentinel, and human verbal corrections that are learned from (YAY Robot, RT-H, DROC, OLAF).
- **2025–2026, VLA-native loops:** failure detectors on VLA latents (SAFE, Hide-and-Seek), VLM supervisors and verifiers for VLAs (FPC-VLA, RoboMonkey, FailSafe, ViFailback), VLAs with built-in self-monitoring (Sentinel-VLA, FLARE), and proactive recovery (AgentChord, CycleVLA).

Few papers combine a wrist-camera-only setup, sim verification and a real-robot correction loop. The closest are COME-robot (wrist images used as feedback), Hi Robot, FOREWARN and ViFailback (wrist cameras plus another view), and Recova (digital twin → real verification, but arXiv only).

### Shortlist that fits the user's pipeline best (relevance 5 plus strong venue)
- **Automatic critic:** REFLECT, RACER, DoReMi, Code-as-Monitor, Phoenix, FLARE, AgentChord, Sentinel-VLA.
- **Human language correction:** YAY Robot, Hi Robot, DROC, LILAC, RT-H.
- **Base systems these papers improve on:**
  - REFLECT and DoReMi improve on Inner Monologue (its feedback is binary, given only when a step ends, and comes with no explanation).
  - RACER improves on RVT (it has no recovery data).
  - Hi Robot improves on π0 (it cannot take mid-task feedback).
  - KnowNo improves on SayCan (its planner hallucinates with high confidence).
  - Introspective Planning improves on KnowNo.
  - ARMOR improves on AHA.
  - RONAR improves on REFLECT (which stays in simulation).

## (1) KEEP table

Links: OA = open access; login = needs a university login (IEEE Xplore, ACM DL, Elsevier, Springer). An arXiv copy is always free. Citation counts are from Semantic Scholar on 2026-11-26.

| Title | Year | Venue | Official link (+ OA / login) | arXiv | Cites | Rel. | Pipeline stages / loop type | Base system improved / problem solved | Real robot? | Wrist cam? | Justification |
|---|---|---|---|---|---|---|---|---|---|---|---|
| REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction | 2023 | CoRL 2023 | [PMLR v229](https://proceedings.mlr.press/v229/liu23g.html) (OA) | [2306.15724](https://arxiv.org/abs/2306.15724) | 375 | 5 | LLM planner → execution → hierarchical multisensory (vision, audio, contact) summary → LLM failure explanation → LLM correction plan. Automatic LLM critic. | Inner Monologue-style binary success feedback gives no "why". Adds failure explanation that guides re-planning. Introduces the RoboFail dataset. | Yes (UR5e) + AI2-THOR sim | No (none mentioned) | The canonical failure-explanation-then-correction loop, with the strongest citation count in the slice. It is closest to the user's "explain where the failure came from" need (SHRIMP future work). Code released. |
| RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning (seed) | 2024/25 | ICRA 2025 | [IEEE 10.1109/ICRA55743.2025.11127799](https://doi.org/10.1109/ICRA55743.2025.11127799) (login) | [2409.14674](https://arxiv.org/abs/2409.14674) | 77 | 5 | VLM supervisor (LLaVA) checks every step → rich-language instruction → RVT actor. Simulation generates the failure+recovery data. Optional human override. | RVT: imitation policy with no self-recovery. YAY Robot: corrections came only from humans. | Yes (Franka) | Sim: yes (RLBench front, two shoulder and wrist views go to the actor; the VLM sees the front view only). Real: not stated | Already a seed. Kept as the reference automatic critic loop. |
| AHA: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation | 2024/25 | ICLR 2025 | [OpenReview](https://openreview.net/forum?id=JVkdSi7Ekg) (OA) | [2410.00371](https://arxiv.org/abs/2410.00371) | 249 | 4 | Open failure-reasoning VLM plugged into VLM reward generation, TAMP and zero-shot trajectory systems. Training data comes from sim (FailGen perturbs demonstrations). | Replaces GPT-4o / prompt-only failure detectors. Turns binary detection into free-form explanation. | Evaluated on real failure data (RoboFail, UR5). The downstream loops run in sim | No (none mentioned) | The most-cited dedicated failure VLM. Reusable as a drop-in critic in the user's loop, and the data recipe is sim-based. It is a model contribution, not a full system. |
| Yell At Your Robot (YAY Robot): Improving On-the-Fly from Language Corrections | 2024 | RSS 2024 | [RSS rss20/p025](https://www.roboticsproceedings.org/rss20/p025.html) (OA) | [2403.12910](https://arxiv.org/abs/2403.12910) | 190 | 5 | Human verbal corrections during deployment override the high-level language policy. The high-level policy is then fine-tuned on those corrections. | Hierarchical language-conditioned policies fail on long dexterous tasks because errors compound over many stages. | Yes (ALOHA bimanual) | Yes (ALOHA platform wrist cams) | The archetype of learning from human language corrections while deployed. It runs on real hardware with wrist cameras, and code is released. |
| Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections (DROC) | 2023/24 | ICRA 2024 | [IEEE 10.1109/ICRA57147.2024.10610455](https://doi.org/10.1109/ICRA57147.2024.10610455) (login) | [2311.10678](https://arxiv.org/abs/2311.10678) | 100 | 5 | Human language correction → the LLM distils reusable knowledge → retrieves it by textual and visual similarity in new tasks. Corrects both the plan and the skill parameters. | LLM code-writing policies forget corrections, so humans have to repeat them. DROC lowers how often humans must step in. | Yes (Franka Panda) | No (none mentioned) | It turns one-off corrections into memory, which a SHRIMP-like re-prompt and edit loop lacks. Real robot, code released. |
| Correcting Robot Plans with Natural Language Feedback | 2022 | RSS 2022 | [RSS rss18/p065](https://www.roboticsproceedings.org/rss18/p065.html) (OA) | [2204.05186](https://arxiv.org/abs/2204.05186) | 142 | 4 | Human language → learned edits to the cost function or constraints of a motion planner. One or two corrections give 81–93% success where the original planner failed. | Joystick or kinesthetic corrections need real-time teleoperation. | Yes (plus sim) | No (none mentioned) | The foundational pre-LLM work on correcting plans with language. It maps closely to "user edits plan before execution". |
| RT-H: Action Hierarchies Using Language | 2024 | RSS 2024 | [RSS rss20/p049](https://www.roboticsproceedings.org/rss20/p049.html) (OA) | [2403.01823](https://arxiv.org/abs/2403.01823) | 298 | 4 | The VLA predicts intermediate "language motions". Humans correct those motions mid-execution, and the policy learns from the corrections. | RT-2: hard to share data across diverse tasks, and no correction interface. | Yes (Google mobile manipulator) | No (none mentioned) | Shows that a VLA can expose a language layer that people can correct. Highly cited. No code. |
| Robots That Ask For Help: Uncertainty Alignment for LLM Planners (KnowNo) | 2023 | CoRL 2023 (oral) | [PMLR v229](https://proceedings.mlr.press/v229/ren23a.html) (OA) | [2307.01928](https://arxiv.org/abs/2307.01928) | 550 | 4 | Before execution, conformal prediction over the LLM's candidate plans → ask the human when uncertain. | LLM planners (SayCan style) hallucinate with high confidence. Gives a statistical success guarantee while keeping requests for help low. | Yes (several arms, mobile manipulator, bimanual) | No (none mentioned) | The standard "ask for help" mechanism. Fits the human-in-the-loop stage before anything moves. Code released. |
| Unpacking Failure Modes of Generative Policies: Runtime Monitoring of Consistency and Progress (Sentinel) | 2024 | CoRL 2024 | [PMLR v270](https://proceedings.mlr.press/v270/agia25a.html) (OA) | [2410.04640](https://arxiv.org/abs/2410.04640) | 142 | 4 | Runtime monitor: a temporal action-consistency statistic catches erratic failures, and a VLM catches failures to make task progress. Detects only, does not recover. | Diffusion policies fail without warning, and OOD detectors miss progress failures. | Yes | No (none mentioned) | The reference runtime monitor that pairs a cheap statistic with a VLM. Detection only. |
| FailSafe: Reasoning and Recovery from Failures in Vision-Language-Action Models | 2025 | IROS 2026 (accepted per arXiv; Xplore record not yet checked) | [Project page](https://jimntu.github.io/FailSafe) (Xplore pending) | [2510.01642](https://arxiv.org/abs/2510.01642) | 55 | 5 | Sim pipeline generates failures paired with executable recovery actions. FailSafe-VLM watches a VLA and outputs recovery actions. | VLA datasets contain only successful trajectories. Earlier failure datasets give text the VLA cannot act on. | Mainly sim. Claims of real-world collaboration not verified | No (VLA and VLM share one third-person view) | Recovery tied directly to VLA actions, with a sim-generated training pipeline. Real-robot evidence is thin. |
| Code-as-Monitor: Constraint-aware Visual Programming for Reactive and Proactive Robotic Failure Detection | 2024/25 | CVPR 2025 | [CVF](https://openaccess.thecvf.com/content/CVPR2025/html/Zhou_Code-as-Monitor_Constraint-aware_Visual_Programming_for_Reactive_and_Proactive_Robotic_Failure_CVPR_2025_paper.html) (OA) | [2412.04455](https://arxiv.org/abs/2412.04455) | 107 | 5 | The VLM writes code that checks spatio-temporal constraints on tracked geometric "constraint elements". Monitors in real time, both reactively and proactively, and triggers re-planning. | VLM question-answering detectors (DoReMi, REFLECT) are slow and only react after a failure. Reports +28.7% success under disturbances. | Yes (UR5 + Leap Hand) | Mentioned (role not verified) | A fast, inspectable monitor written as code. Suits a primitive/LLM pipeline like SHRIMP. Code released. |
| DoReMi: Grounding Language Model by Detecting and Recovering from Plan-Execution Misalignment | 2023/24 | IROS 2024 | [IEEE 10.1109/IROS58592.2024.10802284](https://doi.org/10.1109/IROS58592.2024.10802284) (login) | [2307.00329](https://arxiv.org/abs/2307.00329) | 128 | 5 | The LLM writes the plan plus constraints for each step. A VLM checks those constraints continuously and triggers recovery straight away. | Inner Monologue and SayCan give feedback only when a step ends (the paper compares against Inner Monologue). | Yes (UR5e + dexterous hand) + sim | No (none mentioned) | Directly fixes Inner Monologue's delayed feedback. A clear "LLM plan → VLM monitor → re-plan" loop. |
| Vision-Language Models as Success Detectors (SuccessVQA) | 2023 | CoLLAs 2023 | [PMLR v232](https://proceedings.mlr.press/v232/du23b.html) (OA) | [2303.07280](https://arxiv.org/abs/2303.07280) | 199 | 3 | Success detection posed as visual question answering with a fine-tuned Flamingo. A component, evaluated offline. | Bespoke reward and success models do not generalise. | Real manipulation videos (offline) | No (none mentioned) | A well-cited building block for the "success detector" box in the loop. It is not a closed-loop system. |
| AutoEval: Autonomous Evaluation of Generalist Robot Manipulation Policies in the Real World | 2025 | CoRL 2025 | [PMLR v305](https://proceedings.mlr.press/v305/zhou25a.html) (OA) | [2503.24278](https://arxiv.org/abs/2503.24278) | 82 | 3 | Learned success classifiers plus reset policies run real-world evaluation around the clock with almost no human help. | Real-world evaluation needs a lot of human time. | Yes (WidowX / Bridge) | No (none mentioned) | Real-world success detection and reset infrastructure. It evaluates policies rather than correcting tasks. |
| "No, to the Right": Online Language Corrections for Robotic Manipulation via Shared Autonomy (LILAC) | 2023 | HRI 2023 | [ACM 10.1145/3568162.3578623](https://doi.org/10.1145/3568162.3578623) (login, ACM DL) | [2301.02555](https://arxiv.org/abs/2301.02555) | 150 | 4 | Language-informed latent actions. The human gives online language corrections ("to the right") during execution, within shared autonomy. | LILA and instruction followers cannot take language corrections mid-execution and need many demonstrations. | Yes (Franka) | No (none mentioned) | A peer-reviewed human–robot interaction paper on correcting with language mid-motion. Code released. |
| CoPAL: Corrective Planning of Robot Actions with Large Language Models | 2023/24 | ICRA 2024 | [IEEE 10.1109/ICRA57147.2024.10610434](https://doi.org/10.1109/ICRA57147.2024.10610434) (login) | [2310.07263](https://arxiv.org/abs/2310.07263) | 85 | 4 | LLM task and motion planning with nested re-planning loops for physical, logical and semantic errors. | Open-loop LLM TAMP plans are not executable or correct. | Yes (blocks world, barman, pizza scenarios) + sim | No (none mentioned) | A clean architecture for feedback-driven re-planning in an LLM-plus-primitives system, similar to SHRIMP. |
| CAPE: Corrective Actions from Precondition Errors using LLMs | 2022/24 | ICRA 2024 | [IEEE 10.1109/ICRA57147.2024.10611376](https://doi.org/10.1109/ICRA57147.2024.10611376) (login) | [2211.09935](https://arxiv.org/abs/2211.09935) | 67 | 3 | Precondition-error messages → the LLM writes corrective actions, with few re-prompts. | SayCan-style planners retry failed actions without fixing the cause. Plan correctness goes from 28.89% to 49.63% in VirtualHome. | Yes (Spot with arm) + VirtualHome | No (none mentioned) | An early symbolic error-feedback loop. Arm manipulation is only part of it. |
| Introspective Planning: Aligning Robots' Uncertainty with Inherent Task Ambiguity | 2024 | NeurIPS 2024 | [OpenReview](https://openreview.net/forum?id=4TlUE0ufiz) (OA) | [2402.06529](https://arxiv.org/abs/2402.06529) | 54 | 3 | Retrieves introspective rationales → better-calibrated conformal "ask for help" for LLM planners. | KnowNo: over-conservative and miscalibrated prediction sets. | No (no real-world experiments found) | n/a | Named improvement on KnowNo. Planning stage only. |
| Learning to Learn Faster from Human Feedback with Language Model Predictive Control (LMPC) | 2024 | RSS 2024 | [RSS rss20/p125](https://www.roboticsproceedings.org/rss20/p125.html) (OA) | [2402.11450](https://arxiv.org/abs/2402.11450) | 52 | 4 | Fine-tunes the code-writing LLM on multi-turn human language-feedback sessions, so it needs fewer corrections. | Language-to-code robot LLMs forget in-context feedback. | Yes (several embodiments) | No (none mentioned) | A teachability loop for LLM code policies. |
| AIC MLLM: Autonomous Interactive Correction MLLM for Robust Robotic Manipulation | 2024 | CoRL 2024 | [PMLR v270](https://proceedings.mlr.press/v270/xiong25a.html) (OA) | [2406.11548](https://arxiv.org/abs/2406.11548) | 35 | 4 | The MLLM corrects SE(3) contact poses using feedback from earlier failed interactions (articulated objects), with test-time adaptation. | Earlier MLLM work (ManipLLM-style) corrected only high-level plans, not the low-level pose. | Yes (Franka) | No (none mentioned) | Correction at the action and pose level, the layer below plan re-prompting. |
| Phoenix: A Motion-Based Self-Reflection Framework for Fine-Grained Robotic Action Correction | 2025 | CVPR 2025 | [CVF](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_Phoenix_A_Motion-based_Self-Reflection_Framework_for_Fine-grained_Robotic_Action_Correction_CVPR_2025_paper.html) (OA) | [2504.14588](https://arxiv.org/abs/2504.14588) | 34 | 5 | MLLM semantic reflection → corrected motion instruction → motion-conditioned diffusion policy for fine-grained correction → lifelong learning from the corrected rollouts. | MLLM reflection (e.g., REFLECT, AHA) says what went wrong but not how to fix the low-level action. | Yes | No (none mentioned) | Bridges "explain" to "act". Code released. |
| Diagnose, Correct, and Learn from Manipulation Failures via Visual Symbols (ViFailback) | 2025/26 | CVPR 2026 | [CVF](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_Diagnose_Correct_and_Learn_from_Manipulation_Failures_via_Visual_Symbols_CVPR_2026_paper.html) (OA) | [2512.02787](https://arxiv.org/abs/2512.02787) | 34 | 5 | A VLM diagnoses failures and gives correction guidance as text and as visual symbols drawn on the image, which a VLA (π0.5) uses. 5,202 real failure trajectories and 58k VQA pairs. | Failure datasets built in sim (AHA, RoboFAC) do not transfer well to the real world. VLAs cannot learn from their failures. | Yes (ALOHA) | Yes (two wrist cams + head cam) | A real-world-first failure loop on a modern VLA with wrist cameras. Pairs well with HAMSTER-style visual prompts. |
| FPC-VLA: A Vision-Language-Action Framework with a Supervisor for Failure Prediction and Correction | 2025/26 | Expert Systems with Applications 2026 (journal) | ESWA (Elsevier, login). DOI not retrieved; [record](https://openreview.net/forum?id=nhiUnXHSRs) | [2509.04018](https://arxiv.org/abs/2509.04018) | 34 | 5 | VLA + a VLM supervisor that predicts whether an action is viable before failure and generates corrective strategies. Dual-stream fusion of actions. | A single end-to-end VLA cannot anticipate or recover from failure. | Yes (several arms, per text scan) | Mentioned once (not verified) | A proactive supervisor for VLAs. The venue is a peer-reviewed journal outside the core robotics venues. |
| Robot Failure Recovery Using Vision-Language Models With Optimized Prompts | 2024/25 | ACC 2025 | [IEEE 10.23919/ACC63710.2025.11107751](https://doi.org/10.23919/ACC63710.2025.11107751) (login) | [2409.03966](https://arxiv.org/abs/2409.03966) | 37 | 3 | VLM recovery loop with optimised prompts and a structured description of the situation. | Hand-enumerated recovery policies, or a human fixing each case. | Not confirmed (likely sim) | No (none mentioned) | A moderate prompt-engineering contribution. |
| Hi Robot: Open-Ended Instruction Following with Hierarchical VLA Models | 2025 | ICML 2025 | [PMLR v267](https://proceedings.mlr.press/v267/shi25d.html) (OA) | [2502.19417](https://arxiv.org/abs/2502.19417) | 366 | 5 | A high-level VLM reasons over the prompt and user interjections or corrections mid-task ("that's not trash") → language commands → π0 low-level policy. | A flat VLA (π0) cannot follow complex prompts or take feedback during a task. | Yes (UR5e, bimanual ARX, mobile ALOHA) | Yes (base + wrist cams) | The strongest recent human-language correction loop on a VLA. It sits next to the π0.5 seed. |
| Reflective Planning: VLMs for Multi-Stage Long-Horizon Robotic Manipulation | 2025 | CoRL 2025 | [PMLR v305](https://proceedings.mlr.press/v305/feng25b.html) (OA) | [2502.16707](https://arxiv.org/abs/2502.16707) | 72 | 4 | The VLM proposes actions, a diffusion dynamics model imagines the outcome, and the VLM reflects and revises. A loop that verifies in imagination at test time. | VLMs lack the physical lookahead needed for long tasks where errors compound. | No real-world section found (sim) | No (none mentioned) | "Verify before acting" through a learned simulator. Relevant to the sim-verification stage. |
| SAFE: Multitask Failure Detection for Vision-Language-Action Models | 2025 | NeurIPS 2025 | [NeurIPS proc.](https://proceedings.neurips.cc/paper_files/paper/2025/hash/392d0d05e2f514063e6ce6f8b370834c-Abstract-Conference.html) (OA) | [2506.09937](https://arxiv.org/abs/2506.09937) | 144 | 4 | A runtime detector on VLA internal features (OpenVLA, π0, π0-FAST), with timing set by conformal prediction. It flags the failure so the robot can stop, back off or ask for help. | Earlier detectors are trained per task and do not generalise to unseen tasks. | Yes (real arms) + LIBERO / SimplerEnv | No (none mentioned) | The main runtime monitor for VLAs. Detection only. |
| From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment (FOREWARN) | 2025 | RSS 2025 | [RSS rss21/p076](https://www.roboticsproceedings.org/rss21/p076.html) (OA) | [2502.01828](https://arxiv.org/abs/2502.01828) | 98 | 4 | A latent world model predicts the outcome of each candidate diffusion-policy plan. A VLM, aligned to that latent, picks the plan that matches the language task or preference. | Off-the-shelf VLMs cannot judge low-level actions, and generative policies fail at deployment. | Yes (Franka) | Yes (wrist + third-person) | A verifier loop that runs before execution with a learned dynamics model. Matches the "simulate then act" stage. |
| I Can Tell What I am Doing: Toward Real-World Natural Language Grounding of Robot Experiences (RONAR) | 2024 | CoRL 2024 | [PMLR v270](https://proceedings.mlr.press/v270/wang25g.html) (OA) | [2411.12960](https://arxiv.org/abs/2411.12960) | 28 | 4 | The LLM narrates multimodal robot experience, supporting behaviour announcement, failure analysis, and recovery with human help. | REFLECT-style summaries were mostly tested on scripted or sim data. RONAR targets real data with mixed sample rates. | Yes (Stretch) | No (none mentioned) | Failure explanation aimed at the user, which relates to SHRIMP's transparency goals. |
| MALMM: Multi-Agent LLMs for Zero-Shot Robotic Manipulation | 2024/25 | IROS 2025 | [IEEE 10.1109/IROS60139.2025.11247340](https://doi.org/10.1109/IROS60139.2025.11247340) (login) | [2411.17636](https://arxiv.org/abs/2411.17636) | 39 | 4 | Planner, coder and supervisor LLM agents. Observations come back after every step, and the supervisor triggers re-planning. | Single-LLM zero-shot manipulators (Code-as-Policies / VoxPoser style) cannot recover and hallucinate on long tasks. | Yes (Franka) + RLBench | No (none mentioned) | A supervisor-agent pattern for LLM-plus-primitives pipelines. |
| Self-Refining VLM for Robotic Failure Detection and Reasoning (ARMOR) | 2026 | ICLR 2026 | [OpenReview](https://openreview.net/forum?id=jr9hGWQioP) (OA) | [2602.12405](https://arxiv.org/abs/2602.12405) | 12 | 4 | A multi-round self-refining VLM for failure detection plus natural-language reasoning, trained from mixed supervision. | Closed-set failure classifiers, and AHA-style models that need many reasoning labels. | Evaluated on real-robot data (not a closed-loop deployment) | Mentioned (dataset views, not verified) | A newer failure critic that can replace AHA. |
| FLARE: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation | 2026 | CVPR 2026 | [CVF](https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_FLARE_A_Failure-Aware_Framework_for_Autonomous_Correction_and_Recovery_in_CVPR_2026_paper.html) (OA) | [2608.26645](https://arxiv.org/abs/2608.26645) | 22 | 5 | "Retry" (demonstrations augmented with perturbation and bridging segments) and "Reset" give a VLA built-in recovery. | VLAs are trained on failure-free, monotonic demonstrations, so they cannot recover from a missed grasp, a dropped object or a collision. | Yes (Piper arm) | Mentioned once (not verified) | Recent, well-received, and builds recovery into the VLA itself. |
| Semantic Anomaly Detection with Large Language Models | 2023 | Autonomous Robots (journal) | [Springer 10.1007/s10514-023-10132-6](https://doi.org/10.1007/s10514-023-10132-6) (access not checked) | [2305.11307](https://arxiv.org/abs/2305.11307) | 134 | 3 | An LLM runtime monitor for system-level "semantic anomalies". Tested on driving and on a manipulation task with an end-to-end visuomotor policy. | Component monitors miss reasoning-level edge cases. | Manipulation experiment appears to be sim | No (none mentioned) | An early LLM-as-runtime-monitor paper. Only partly about manipulation. |
| LLM3: LLM-based Task and Motion Planning with Motion Failure Reasoning | 2024 | IROS 2024 | [IEEE 10.1109/IROS58592.2024.10801328](https://doi.org/10.1109/IROS58592.2024.10801328) (login) | [2403.11552](https://arxiv.org/abs/2403.11552) | 144 | 3 | Motion-planner failure feedback (collisions, unreachable poses) goes into the LLM prompt, which refines the action parameters. | TAMP interfaces are hand-designed. | Yes (Franka) + sim | No (none mentioned) | A useful pattern for a SHRIMP-like system: motion-planner errors become text feedback. Code released. |
| Trajectory Improvement and Reward Learning from Comparative Language Feedback | 2024 | CoRL 2024 | [PMLR v270](https://proceedings.mlr.press/v270/yang25e.html) (OA) | [2410.06401](https://arxiv.org/abs/2410.06401) | 30 | 3 | A shared latent space for trajectories and language. Comparative language feedback ("more careful", "faster") improves trajectories step by step and learns a reward. | Learning preferences from comparisons only carries little information. | Yes (per paper, not verified) | No (none mentioned) | Language corrections at the trajectory level. |
| RoboMonkey: Scaling Test-Time Sampling and Verification for VLAs | 2025 | CoRL 2025 | [PMLR v305](https://proceedings.mlr.press/v305/kwok25a.html) (OA) | [2506.17811](https://arxiv.org/abs/2506.17811) | 96 | 4 | Sample many VLA actions, then a VLM-based action verifier picks the best. Verification at test time. | OpenVLA and other VLAs are not robust out of distribution. | Yes (WidowX) + sim | The verifier prompt mentions a wrist-mounted camera (setup not verified) | A practical VLM verifier on top of an existing VLA. |
| From Reaction to Anticipation: Proactive Failure Recovery through Agentic Task Graph (AgentChord) | 2026 | RSS 2026 | [RSS rss22/p180](https://www.roboticsproceedings.org/rss22/p180.html) (OA) | [2605.11951](https://arxiv.org/abs/2605.11951) | 19 | 5 | Before execution, the task graph is enriched with recovery branches that anticipate failures, so recovery is fast at run time. | Step-by-step "detect, reason, recover" loops are slow (high latency) and only react after the fact. | Yes (AgileX) + sim | Mentioned once | Moves recovery planning ahead of execution, which matches a "preview then run" pipeline. Code released. |
| Interactive Task Planning with Language Models (ITP) | 2023/25 | TMLR 2025 | TMLR via OpenReview (OA; forum link not retrieved) | [2310.10645](https://arxiv.org/abs/2310.10645) | 73 | 3 | GPT-4 function calling for planning and skill execution. User language during execution triggers re-planning. | Fixed modular planners, or heavy prompt engineering. | Yes (per paper; hardware not confirmed) | No (none mentioned) | A simple interactive re-planning system. |
| Closed-Loop Open-Vocabulary Mobile Manipulation with GPT-4V (COME-robot) | 2024/25 | ICRA 2025 | [IEEE 10.1109/ICRA55743.2025.11127975](https://doi.org/10.1109/ICRA55743.2025.11127975) (login) | [2404.10220](https://arxiv.org/abs/2404.10220) | 82 | 4 | GPT-4V plans and calls APIs. Wrist-camera images before and after each action are used to verify it, followed by failure restoration and re-planning. | Open-loop LLM/VLM mobile manipulation. | Yes (mobile manipulator with arm) | **Yes: verification uses wrist images** | The clearest example of a wrist-camera verification loop. Very close to the user's wrist-camera-only preference. |
| Sentinel-VLA: A Metacognitive VLA Model with Active Status Monitoring for Dynamic Reasoning and Error Recovery | 2026 | ICML 2026 | [OpenReview](https://openreview.net/forum?id=nEpwtpRWSD) (OA) | [2605.01191](https://arxiv.org/abs/2605.01191) | 14 | 5 | An internal "sentinel" module monitors status and triggers reasoning or recovery only when needed. | VLAs that always reason (ThinkAct-style) are slow, and VLAs that never reason cannot self-correct. | Yes (Piper) | No (none mentioned) | A VLA with built-in self-monitoring. Contrast it with the ThinkAct seed. |
| Hide-and-Seek in Trajectories: Discovering Failure Signals for VLA Runtime Monitoring | 2026 | NeurIPS 2026 (per arXiv) | [NeurIPS virtual poster](https://neurips.cc/virtual/2026/poster/150396) (OA) | [2605.30834](https://arxiv.org/abs/2605.30834) | 21 | 3 | Finds failure signals at each timestep from VLA trajectories. Reported faster and more accurate than a VLM monitor. | SAFE-style detectors use trajectory-level labels or costly resampling. | Likely (xArm, from text scan) | No (none mentioned) | A fast VLA monitor. Detection only. |
| ReplanVLM: Replanning Robotic Tasks with Visual Language Models | 2024 | RA-L 2024 | [IEEE 10.1109/LRA.2024.3471457](https://doi.org/10.1109/LRA.2024.3471457) (login) | [2407.21762](https://arxiv.org/abs/2407.21762) | 81 | 4 | The VLM planner corrects errors internally before execution (checking its own plan) and externally after execution (visual feedback). | LLM planners cannot see the scene, and VLM plans still fail. | Yes (UR5) | No (none mentioned) | A straightforward VLM re-planning loop on a real arm. |
| A Unified Framework for Real-Time Failure Handling in Robotics Using VLMs, Reactive Planner and Behavior Trees | 2025 | IEEE CASE 2025 | [IEEE 10.1109/CASE58245.2025.11164021](https://doi.org/10.1109/CASE58245.2025.11164021) (login) | [2503.15202](https://arxiv.org/abs/2503.15202) | 13 | 4 | VLM checks before execution, plus reactive behaviour-tree repair during execution (conditions and skills added on the fly). Uses a scene graph. | Predefined recovery strategies, or a human stepping in. | Yes (ABB YuMi) + sim | No (none mentioned) | A BT-based loop that fits a primitive-based executor. |
| From Passive Observer to Active Critic: RL Elicits Process Reasoning for Robotic Manipulation (PRIMO R1) | 2026 | ECCV 2026 (accepted per arXiv; proceedings link not retrieved) | arXiv only so far | [2603.15600](https://arxiv.org/abs/2603.15600) | 10 | 3 | A video MLLM trained with RL to estimate task progress and judge failures over long manipulation tasks. A critic component. | SFT video MLLMs only describe what is happening and do not judge progress towards the goal. | Real data (AgiBot) + sim | No (none mentioned) | A progress critic that could act as a monitor. |
| VeriGraph: Scene Graphs for Execution Verifiable Robot Planning | 2024/26 | ICRA 2026 | [IEEE 10.1109/ICRA57385.2026.11697591](https://doi.org/10.1109/ICRA57385.2026.11697591) (login) | [2411.10446](https://arxiv.org/abs/2411.10446) | 21 | 3 | A scene graph built from the image is used to check and iteratively correct LLM/VLM action sequences before execution. | VLM planners produce infeasible action sequences. | Yes (real-world execution section) | No (none mentioned) | Symbolic pre-execution verification, an alternative to the user's sim preview. |
| **KEEP-WEAK:** Interactive Robot Learning from Verbal Correction (OLAF) | 2023 | Workshop only: LangRob @ CoRL 2023 | [OpenReview](https://openreview.net/forum?id=5UEmvCmj7R) (OA) | [2310.17555](https://arxiv.org/abs/2310.17555) | 50 | 5 | The user says "stop… move closer to the cup". The LLM relabels the trajectory and the visuomotor policy is updated. | LLM systems follow corrections but do not learn from them. | Yes (Franka) + sim | Yes (wrist camera input) | A highly relevant design, but published only at a workshop. Cite with care. |
| **KEEP-WEAK:** Evaluating Uncertainty-based Failure Detection for Closed-Loop LLM Planners (KnowLoop) | 2024 | Workshop only: ICRA 2024 | arXiv | [2406.00430](https://arxiv.org/abs/2406.00430) | 22 | 4 | Token probability or entropy of the MLLM decides when to trust its failure verdicts in a closed-loop LLM planner. | REFLECT-style loops assume the detector is always right. | Yes | No (none mentioned) | Adds confidence to Inner Monologue-style feedback, which Inner Monologue's own future work asked for. Workshop only. |

## (2) DISCARD table

| Title | Year | Reason |
|---|---|---|
| Recover: A Neuro-Symbolic Framework for Failure Detection and Recovery (2404.00756) | 2024 | Tested only in AI2-THOR (no arm, no real robot). IROS 2024, 25 cites. |
| Real-Time Anomaly Detection and Reactive Planning with LLMs (2407.08735) | 2024 | Quadrotor and vehicle domains, not manipulation (RSS 2024). |
| HIL-SERL: Precise and Dexterous Manipulation via Human-in-the-Loop RL (2410.21845) | 2024 | Corrections are SpaceMouse interventions, with no language or VLM. Out of slice (Science Robotics, 310 cites). |
| RePLan: Robotic Replanning with Perception and Language Models (2401.04157) | 2024 | No peer-reviewed venue (ICLR 2024 submission, not accepted). Relevant otherwise. |
| FIPER: Failure Prediction at Runtime for Generative Robot Policies (2510.09459) | 2025 | Runtime monitor for IL diffusion/flow policies with no language or VLM component (NeurIPS 2025). |
| FAIL-Detect: Can We Detect Failures Without Failure Data? (2503.08558) | 2025 | Same as FIPER: IL-only detector (RSS 2025, 115 cites). |
| "Task Success" is not Enough: Video-Language Models as Behavior Critics (2402.04210) | 2024 | An investigation and benchmark, not a robot system (COLM 2024). |
| Inference-Time Policy Steering through Human Interactions (2411.16627) | 2024 | Steering through sketches and points, not language (ICRA 2025). |
| TRANSIC: Sim-to-Real Transfer by Learning from Online Correction (2405.10315) | 2024 | Human corrections carry no language. **Flag to the sim-to-real researcher:** this is a correction loop at the sim→real stage (CoRL 2024, 113 cites). |
| Vocal Sandbox (2411.02599) | 2024 | 9 cites, below the 2024 bar. Otherwise relevant (spoken teaching and correction, CoRL 2024). |
| Task Success Prediction for Open-Vocabulary Manipulation (Contrastive λ-Repformer, 2410.00436) | 2024 | Offline success predictor with 13 cites, below the bar. |
| π*0.6 / RECAP (2511.14759) | 2025 | Tech report only. Interventions are teleoperation, not language. |
| PhyCritic (2602.11124) | 2026 | General physical-AI judge model, not a robot system. |
| Counterfactual VLA (2512.24426) | 2025 | Autonomous driving. |
| MILE: Model-Based Intervention Learning (2502.13519) | 2025 | Intervention learning without language. |
| REX: User-centered Repair and Explanations for Robot Failures (2405.16710) | 2024 | HCI design and user study (DIS 2024), not a system. Worth reading as background for SHRIMP's "show where the failure came from" future work. |

## (3) Possibly relevant but unverified

Screened but not kept. These are relevant, but the venue could not be confirmed:
- RoboFAC: Robotic Failure Analysis and Correction (2505.12224, 55 cites). arXiv only. Real and sim failure data plus a lightweight analysis and correction model, integrated with a VLA. A strong candidate if it gets accepted. Code: github.com/MINT-SJTU/RoboFAC.
- SC-VLA: A Self-Correcting VLA for Fast and Slow System Manipulation (2405.17418, 34 cites). No venue found.
- CycleVLA: Proactive Self-Correcting VLAs via Subtask Backtracking (2601.02295, 23 cites). arXiv only. Uses third-person and wrist views. A VLM predicts failure and triggers backtracking.
- Recova: Agent-Guided Failure Recovery (2610.01178, 5 cites). arXiv only. **The closest match to the user's pipeline:** recovery is developed in a reconstructed digital twin, then verified and refined on the real robot. Uses wrist + overhead cameras.
- REMAC: Self-Reflective Multi-Agent Collaboration (2503.22122, 13 cites). Semantic Scholar lists Pattern Recognition, but this is unconfirmed.
- SwitchVLA: Execution-Aware Task Switching (2506.03574, 21 cites). arXiv only. Handles user instructions that change mid-execution. Two wrist cams + third-person.
- SPR "See, Plan, Rewind" (2603.09292, 10 cites). The arXiv comment says "suggested to CVPR Findings", so its acceptance status is unclear.

Not screened. These titles came up in the citation graphs or search and are worth a check:
- Guardian: Detecting Robotic Planning and Execution Errors with VLMs (2025).
- Failure Detection With Zero-Shot Error Correction in Robotic Manipulation (RA-L).
- Learning Actionable Manipulation Recovery via Counterfactual Failure Synthesis (2603.13528).
- Imagining Recovery: Inference-Time Counterfactual Realignment for VLAs (2608.14822).
- ReCoVLA (2606.09630).
- Failure Prediction and Classification in VLAs via Calibrated Latent Probing (2611.08425).
- FailBench (2609.03611). A benchmark.
- PATCH latent monitoring (2606.16690).
- Fail2Progress (2509.01746).
- Spotter (2609.36808).
- A Human-in-the-Loop Approach to Robot Action Replanning through LLM Common-Sense Reasoning (2507.20870, RA-L 2025).
- Robotic Task Ambiguity Resolution via NL Interaction (2504.17748, IROS 2025).
- Mixed-Initiative Dialog for Human-Robot Collaborative Manipulation (2508.05535).
- Self-Corrective Task Planning by Inverse Prompting (2503.07317, ICRA 2025).
- Self-Recovery Prompting (2309.14425).
- Steerable VLA Policies (2602.13193).
- Learning What to Say to Your VLA (2606.12299).

### Gaps
- Wrist-camera and real-robot fields come from a keyword scan of the arXiv HTML full text. Where it says "not verified", the paper needs a manual read.
- IEEE, ACM, Elsevier and Springer links are DOIs. Open-access status is assumed to need a login and was not checked for each paper.
- FailSafe (IROS 2026), Hide-and-Seek (NeurIPS 2026) and PRIMO R1 (ECCV 2026): acceptance is claimed in the arXiv comments, but no proceedings page was found yet.
- DBLP was throttled (HTTP 202), so it could not be used to cross-check venues.
- Code availability was confirmed only where a GitHub link appears in the arXiv HTML or a project page is known. It was not checked for every paper.

---

# Appendix: Phase 1 list and Phase 2 batch log (as written during the search)
### Phase 1 raw candidate list (70 candidates, judged from title/abstract; metadata from Semantic Scholar batch API, checked 2026-11-26)

Sources for discovery: Semantic Scholar 'cited by' lists of Inner Monologue (2207.05608), REFLECT (2306.15724), RACER (2409.14674), YAY Robot (2403.12910); web search; the slice's example list.

| # | Title | Year | arXiv |
|---|---|---|---|
| 1 | REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction | 2023 | [2306.15724](https://arxiv.org/abs/2306.15724) |
| 2 | RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning | 2024 | [2409.14674](https://arxiv.org/abs/2409.14674) |
| 3 | AHA: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation | 2024 | [2410.00371](https://arxiv.org/abs/2410.00371) |
| 4 | Yell At Your Robot: Improving On-the-Fly from Language Corrections | 2024 | [2403.12910](https://arxiv.org/abs/2403.12910) |
| 5 | Interactive Robot Learning from Verbal Correction | 2023 | [2310.17555](https://arxiv.org/abs/2310.17555) |
| 6 | Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections | 2023 | [2311.10678](https://arxiv.org/abs/2311.10678) |
| 7 | Correcting Robot Plans with Natural Language Feedback | 2022 | [2204.05186](https://arxiv.org/abs/2204.05186) |
| 8 | RT-H: Action Hierarchies Using Language | 2024 | [2403.01823](https://arxiv.org/abs/2403.01823) |
| 9 | Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners | 2023 | [2307.01928](https://arxiv.org/abs/2307.01928) |
| 10 | Unpacking Failure Modes of Generative Policies: Runtime Monitoring of Consistency and Progress | 2024 | [2410.04640](https://arxiv.org/abs/2410.04640) |
| 11 | FailSafe: Reasoning and Recovery from Failures in Vision-Language-Action Models | 2025 | [2510.01642](https://arxiv.org/abs/2510.01642) |
| 12 | RoboFAC: A Comprehensive Framework for Robotic Failure Analysis and Correction | 2025 | [2505.12224](https://arxiv.org/abs/2505.12224) |
| 13 | Code-as-Monitor: Constraint-aware Visual Programming for Reactive and Proactive Robotic Failure Detection | 2024 | [2412.04455](https://arxiv.org/abs/2412.04455) |
| 14 | DoReMi: Grounding Language Model by Detecting and Recovering from Plan-Execution Misalignment | 2023 | [2307.00329](https://arxiv.org/abs/2307.00329) |
| 15 | Recover: A Neuro-Symbolic Framework for Failure Detection and Recovery | 2024 | [2404.00756](https://arxiv.org/abs/2404.00756) |
| 16 | Vision-Language Models as Success Detectors | 2023 | [2303.07280](https://arxiv.org/abs/2303.07280) |
| 17 | AutoEval: Autonomous Evaluation of Generalist Robot Manipulation Policies in the Real World | 2025 | [2503.24278](https://arxiv.org/abs/2503.24278) |
| 18 | Real-Time Anomaly Detection and Reactive Planning with Large Language Models | 2024 | [2407.08735](https://arxiv.org/abs/2407.08735) |
| 19 | Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning | 2024 | [2410.21845](https://arxiv.org/abs/2410.21845) |
| 20 | No, to the Right: Online Language Corrections for Robotic Manipulation via Shared Autonomy | 2023 | [2301.02555](https://arxiv.org/abs/2301.02555) |
| 21 | CoPAL: Corrective Planning of Robot Actions with Large Language Models | 2023 | [2310.07263](https://arxiv.org/abs/2310.07263) |
| 22 | CAPE: Corrective Actions from Precondition Errors using Large Language Models | 2022 | [2211.09935](https://arxiv.org/abs/2211.09935) |
| 23 | RePLan: Robotic Replanning with Perception and Language Models | 2024 | [2401.04157](https://arxiv.org/abs/2401.04157) |
| 24 | Introspective Planning: Aligning Robots' Uncertainty with Inherent Task Ambiguity | 2024 | [2402.06529](https://arxiv.org/abs/2402.06529) |
| 25 | Learning to Learn Faster from Human Feedback with Language Model Predictive Control | 2024 | [2402.11450](https://arxiv.org/abs/2402.11450) |
| 26 | AIC MLLM: Autonomous Interactive Correction MLLM for Robust Robotic Manipulation | 2024 | [2406.11548](https://arxiv.org/abs/2406.11548) |
| 27 | A Self-Correcting Vision-Language-Action Model for Fast and Slow System Manipulation | 2024 | [2405.17418](https://arxiv.org/abs/2405.17418) |
| 28 | Phoenix: A Motion-Based Self-Reflection Framework for Fine-Grained Robotic Action Correction | 2025 | [2504.14588](https://arxiv.org/abs/2504.14588) |
| 29 | Diagnose, Correct, and Learn from Manipulation Failures via Visual Symbols | 2025 | [2512.02787](https://arxiv.org/abs/2512.02787) |
| 30 | FPC-VLA: A Vision-Language-Action Framework with a Supervisor for Failure Prediction and Correction | 2025 | [2509.04018](https://arxiv.org/abs/2509.04018) |
| 31 | Robot Failure Recovery Using Vision-Language Models With Optimized Prompts | 2024 | [2409.03966](https://arxiv.org/abs/2409.03966) |
| 32 | Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models | 2025 | [2502.19417](https://arxiv.org/abs/2502.19417) |
| 33 | Reflective Planning: Vision-Language Models for Multi-Stage Long-Horizon Robotic Manipulation | 2025 | [2502.16707](https://arxiv.org/abs/2502.16707) |
| 34 | SAFE: Multitask Failure Detection for Vision-Language-Action Models | 2025 | [2506.09937](https://arxiv.org/abs/2506.09937) |
| 35 | Failure Prediction at Runtime for Generative Robot Policies | 2025 | [2510.09459](https://arxiv.org/abs/2510.09459) |
| 36 | Can We Detect Failures Without Failure Data? Uncertainty-Aware Runtime Failure Detection for Imitation Learning Policies | 2025 | [2503.08558](https://arxiv.org/abs/2503.08558) |
| 37 | From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment | 2025 | [2502.01828](https://arxiv.org/abs/2502.01828) |
| 38 | "Task Success" is not Enough: Investigating the Use of Video-Language Models as Behavior Critics for Catching Undesirable Agent Behaviors | 2024 | [2402.04210](https://arxiv.org/abs/2402.04210) |
| 39 | I Can Tell What I am Doing: Toward Real-World Natural Language Grounding of Robot Experiences | 2024 | [2411.12960](https://arxiv.org/abs/2411.12960) |
| 40 | MALMM: Multi-Agent Large Language Models for Zero-Shot Robotic Manipulation | 2024 | [2411.17636](https://arxiv.org/abs/2411.17636) |
| 41 | Self-Refining Vision Language Model for Robotic Failure Detection and Reasoning | 2026 | [2602.12405](https://arxiv.org/abs/2602.12405) |
| 42 | CycleVLA: Proactive Self-Correcting Vision-Language-Action Models via Subtask Backtracking and Minimum Bayes Risk Decoding | 2026 | [2601.02295](https://arxiv.org/abs/2601.02295) |
| 43 | FLARE: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation | 2026 | [2608.26645](https://arxiv.org/abs/2608.26645) |
| 44 | Semantic anomaly detection with large language models | 2023 | [2305.11307](https://arxiv.org/abs/2305.11307) |
| 45 | LLM3: Large Language Model-based Task and Motion Planning with Motion Failure Reasoning | 2024 | [2403.11552](https://arxiv.org/abs/2403.11552) |
| 46 | Trajectory Improvement and Reward Learning from Comparative Language Feedback | 2024 | [2410.06401](https://arxiv.org/abs/2410.06401) |
| 47 | Inference-Time Policy Steering Through Human Interactions | 2024 | [2411.16627](https://arxiv.org/abs/2411.16627) |
| 48 | TRANSIC: Sim-to-Real Policy Transfer by Learning from Online Correction | 2024 | [2405.10315](https://arxiv.org/abs/2405.10315) |
| 49 | RoboMonkey: Scaling Test-Time Sampling and Verification for Vision-Language-Action Models | 2025 | [2506.17811](https://arxiv.org/abs/2506.17811) |
| 50 | Vocal Sandbox: Continual Learning and Adaptation for Situated Human-Robot Collaboration | 2024 | [2411.02599](https://arxiv.org/abs/2411.02599) |
| 51 | Recova: Agent-Guided Failure Recovery for Autonomous Robotic Manipulation | 2026 | [2610.01178](https://arxiv.org/abs/2610.01178) |
| 52 | From Reaction to Anticipation: Proactive Failure Recovery through Agentic Task Graph for Robotic Manipulation | 2026 | [2605.11951](https://arxiv.org/abs/2605.11951) |
| 53 | Task Success Prediction for Open-Vocabulary Manipulation Based on Multi-Level Aligned Representations | 2024 | [2410.00436](https://arxiv.org/abs/2410.00436) |
| 54 | Interactive Task Planning with Language Models | 2023 | [2310.10645](https://arxiv.org/abs/2310.10645) |
| 55 | Closed-Loop Open-Vocabulary Mobile Manipulation with GPT-4V | 2024 | [2404.10220](https://arxiv.org/abs/2404.10220) |
| 56 | Sentinel-VLA: A Metacognitive VLA Model with Active Status Monitoring for Dynamic Reasoning and Error Recovery | 2026 | [2605.01191](https://arxiv.org/abs/2605.01191) |
| 57 | π*0.6: a VLA That Learns From Experience | 2025 | [2511.14759](https://arxiv.org/abs/2511.14759) |
| 58 | Hide-and-Seek in Trajectories: Discovering Failure Signals for VLA Runtime Monitoring | 2026 | [2605.30834](https://arxiv.org/abs/2605.30834) |
| 59 | ReplanVLM: Replanning Robotic Tasks With Visual Language Models | 2024 | [2407.21762](https://arxiv.org/abs/2407.21762) |
| 60 | A Unified Framework for Real-Time Failure Handling in Robotics Using Vision-Language Models, Reactive Planner and Behavior Trees | 2025 | [2503.15202](https://arxiv.org/abs/2503.15202) |
| 61 | PhyCritic: Multimodal Critic Models for Physical AI | 2026 | [2602.11124](https://arxiv.org/abs/2602.11124) |
| 62 | From Passive Observer to Active Critic: Reinforcement Learning Elicits Process Reasoning for Robotic Manipulation | 2026 | [2603.15600](https://arxiv.org/abs/2603.15600) |
| 63 | Counterfactual VLA: Self-Reflective Vision-Language-Action Model with Adaptive Reasoning | 2025 | [2512.24426](https://arxiv.org/abs/2512.24426) |
| 64 | REMAC: Self-Reflective and Self-Evolving Multi-Agent Collaboration for Long-Horizon Robot Manipulation | 2025 | [2503.22122](https://arxiv.org/abs/2503.22122) |
| 65 | SwitchVLA: Execution-Aware Task Switching for Vision-Language-Action Models | 2025 | [2506.03574](https://arxiv.org/abs/2506.03574) |
| 66 | MILE: Model-Based Intervention Learning | 2025 | [2502.13519](https://arxiv.org/abs/2502.13519) |
| 67 | Evaluating Uncertainty-based Failure Detection for Closed-Loop LLM Planners | 2024 | [2406.00430](https://arxiv.org/abs/2406.00430) |
| 68 | VeriGraph: Scene Graphs for Execution Verifiable Robot Planning | 2024 | [2411.10446](https://arxiv.org/abs/2411.10446) |
| 69 | REX: Designing User-centered Repair and Explanations to Address Robot Failures | 2024 | [2405.16710](https://arxiv.org/abs/2405.16710) |
| 70 | See, Plan, Rewind: Progress-Aware Vision-Language-Action Models for Robust Robotic Manipulation | 2026 | [2603.09292](https://arxiv.org/abs/2603.09292) |

### Phase 2 verdict log (written batch by batch; citation counts = Semantic Scholar, checked 2026-11-26)

Venue evidence: PMLR / RSS / CVF index pages, OpenReview venue field, arXiv "comments" field, IEEE DOIs from Semantic Scholar. "OA" = open access; "login" = IEEE Xplore / ACM DL paywall (arXiv copy is always free).

### Batch 1 (1–18)
- REFLECT (2306.15724) — CoRL 2023, PMLR OA, 375 cites. KEEP. LLM failure explanation from hierarchical multisensory summary → correction plan. Real UR5e + sim.
- RACER (2409.14674) — ICRA 2025 (IEEE, login), 77 cites. KEEP (seed). VLM supervisor + RVT actor, rich-language recovery.
- AHA (2410.00371) — ICLR 2025 OpenReview OA, 249 cites. KEEP. Open failure-reasoning VLM, plug-in for VLM/LLM robot systems.
- YAY Robot (2403.12910) — RSS 2024 OA, 190 cites. KEEP. Human verbal corrections during deployment fine-tune the high-level policy; ALOHA (wrist cams).
- OLAF (2310.17555) — workshop only (LangRob @ CoRL 2023, OpenReview), 50 cites. KEEP-WEAK (workshop). Verbal correction → relabel → update visuomotor policy.
- DROC (2311.10678) — ICRA 2024 (IEEE, login), 100 cites. KEEP. LLM distils + retrieves knowledge from language corrections.
- Correcting Robot Plans with NL Feedback (2204.05186) — RSS 2022 OA, 142 cites. KEEP. Language → cost-function transforms for a motion planner.
- RT-H (2403.01823) — RSS 2024 OA, 298 cites. KEEP. Language-motion layer lets humans correct mid-execution; learns from those corrections.
- KnowNo (2307.01928) — CoRL 2023 oral, PMLR OA, 550 cites. KEEP. Conformal "ask for help" for LLM planners.
- Sentinel (2410.04640) — CoRL 2024, PMLR OA, 142 cites. KEEP. Runtime monitor: action-consistency stats + VLM progress checks.
- FailSafe (2510.01642) — IROS 2026 (accepted per arXiv comment; Xplore record not yet confirmed), 55 cites. KEEP. Failure + executable-recovery data generation, FailSafe-VLM for VLAs.
- RoboFAC (2505.12224) — arXiv only (no venue found on S2/OpenReview), 55 cites. UNVERIFIED (venue). Highly relevant.
- Code-as-Monitor (2412.04455) — CVPR 2025, CVF OA, 107 cites. KEEP. VLM writes constraint-checking code, reactive + proactive monitoring.
- DoReMi (2307.00329) — IROS 2024 (IEEE, login), 128 cites. KEEP. LLM produces constraints, VLM checks them continuously, triggers re-plan.
- Recover (2404.00756) — IROS 2024, 25 cites. DISCARD. AI2-THOR simulated kitchen only, no arm or real robot.
- VLMs as Success Detectors (2303.07280) — CoLLAs 2023, PMLR v232 OA, 199 cites. KEEP (component). SuccessVQA (Flamingo); offline success detection incl. real manipulation.
- AutoEval (2503.24278) — CoRL 2025, PMLR OA, 82 cites. KEEP (relevance 3). Automatic success detection + reset for real-world policy evaluation.
- Real-Time Anomaly Detection & Reactive Planning (2407.08735) — RSS 2024 OA, 125 cites. DISCARD. Quadrotor/vehicle domains, not arm manipulation.

### Batch 2 (19–45)
- HIL-SERL (2410.21845) — Science Robotics 2025 (per OpenReview record), 310 cites. DISCARD. Human corrections are SpaceMouse interventions; no language or VLM in the loop (out of slice per brief).
- LILAC "No, to the Right" (2301.02555) — HRI 2023 (ACM DL), 150 cites. KEEP. Online language corrections in shared autonomy.
- CoPAL (2310.07263) — ICRA 2024 (IEEE), 85 cites. KEEP. LLM TAMP with multi-level re-planning on physical/logical/semantic errors.
- CAPE (2211.09935) — ICRA 2024 (IEEE), 67 cites. KEEP (relevance 3). Precondition-error feedback → corrective actions; VirtualHome + real Spot.
- RePLan (2401.04157) — ICLR 2024 submission, not accepted (OpenReview); arXiv only, 67 cites. DISCARD (no peer-reviewed venue).
- Introspective Planning (2402.06529) — NeurIPS 2024, 54 cites. KEEP (relevance 3). Improves KnowNo's calibration through retrieved introspective rationales.
- LMPC "Learning to Learn Faster from Human Feedback" (2402.11450) — RSS 2024 OA, 52 cites. KEEP. Fine-tunes a code-writing LLM so it remembers language corrections.
- AIC MLLM (2406.11548) — CoRL 2024, PMLR OA, 35 cites. KEEP. MLLM corrects SE(3) contact poses from failed interactions (articulated objects).
- SC-VLA (2405.17418) — no venue found, 34 cites. UNVERIFIED (venue).
- Phoenix (2504.14588) — CVPR 2025, CVF OA, 34 cites. KEEP. MLLM reflection → motion instruction → diffusion-policy correction; lifelong learning from corrections.
- ViFailback (2512.02787) — CVPR 2026, CVF OA, 34 cites. KEEP. Real-world failure VQA data + VLM giving textual and visual-symbol correction guidance to a VLA.
- FPC-VLA (2509.04018) — Expert Systems with Applications 2026 (Elsevier journal), 34 cites. KEEP (venue outside the core robotics list). VLA + VLM supervisor that predicts failure and corrects.
- VLM failure recovery with optimized prompts (2409.03966) — ACC 2025 (IEEE), 37 cites. KEEP (relevance 3).
- Hi Robot (2502.19417) — ICML 2025, PMLR OA, 366 cites. KEEP. A hierarchical VLA handles user interjections and corrections mid-task, on top of π0.
- Reflective Planning (2502.16707) — CoRL 2025, PMLR OA, 72 cites. KEEP. VLM plus a learned dynamics model; imagines outcomes, reflects and revises.
- SAFE (2506.09937) — NeurIPS 2025, OpenReview OA, 144 cites. KEEP. Multitask failure detector on VLA internal features (OpenVLA, π0, π0-FAST).
- FIPER (2510.09459) — NeurIPS 2025, 67 cites. DISCARD. Runtime failure prediction for diffusion/flow IL policies; no language/VLM component.
- FAIL-Detect (2503.08558) — RSS 2025 OA, 115 cites. DISCARD. Same reason as FIPER (IL-only runtime detector, no language/VLM).
- FOREWARN (2502.01828) — RSS 2025 OA, 98 cites. KEEP. VLM verifies world-model-predicted outcomes and steers a diffusion policy.
- "Task Success is not Enough" (2402.04210) — COLM 2024, 33 cites. DISCARD. Mainly an investigation/benchmark of video-LM critics, not a robot system.
- RONAR "I Can Tell What I am Doing" (2411.12960) — CoRL 2024, PMLR OA, 28 cites. KEEP. LLM narrates real robot experience for failure analysis and human-assisted recovery.
- MALMM (2411.17636) — IROS 2025 (IEEE), 39 cites. KEEP. Planner/coder/supervisor LLM agents with per-step observation feedback.
- ARMOR "Self-Refining VLM for Failure Detection & Reasoning" (2602.12405) — ICLR 2026, OpenReview OA, 12 cites. KEEP (component). Iterative self-refinement failure reasoner; compares against AHA.
- CycleVLA (2601.02295) — arXiv only, 23 cites. UNVERIFIED (venue).
- FLARE (2608.26645) — CVPR 2026, CVF OA, 22 cites. KEEP. Retry/Reset data plus a failure-aware loop for VLAs.
- Semantic anomaly detection with LLMs (2305.11307) — Autonomous Robots 2023 (Springer), 134 cites. Resolved: KEEP (relevance 3). Manipulation experiment uses an end-to-end visuomotor policy (sim) alongside driving.
- LLM3 (2403.11552) — IROS 2024 (IEEE), 144 cites. KEEP (relevance 3). Motion-planning failure feedback is fed back to the LLM in a TAMP loop.

### Batch 3 (46–70)
- Comparative Language Feedback (2410.06401) — CoRL 2024, PMLR OA, 30 cites. KEEP (relevance 3). Language feedback iteratively improves trajectories and learns a reward.
- ITPS Inference-Time Policy Steering (2411.16627) — ICRA 2025, 75 cites. DISCARD. Human steering by sketches/points, not language.
- TRANSIC (2405.10315) — CoRL 2024, PMLR OA, 113 cites. DISCARD for this slice: human corrections close the sim-to-real gap but carry no language. Flag it to the sim-to-real researcher.
- RoboMonkey (2506.17811) — CoRL 2025, PMLR OA, 96 cites. KEEP. VLM-based action verifier ranks sampled VLA actions at test time.
- Vocal Sandbox (2411.02599) — CoRL 2024, PMLR OA, 9 cites. DISCARD (recognition below the ≥15 bar for 2024), although relevance is high (spoken teaching and correction).
- Recova (2610.01178) — 2026, arXiv only, 5 cites. UNVERIFIED (venue). Very close to the user's pipeline (digital twin → real-world verification).
- AgentChord "From Reaction to Anticipation" (2605.11951) — RSS 2026 OA, 19 cites. KEEP. Pre-computed anticipatory recovery branches in an agentic task graph.
- Contrastive λ-Repformer (2410.00436) — CoRL 2024, 13 cites. DISCARD. Offline success predictor, below the citation bar.
- ITP Interactive Task Planning (2310.10645) — TMLR 2025 (OpenReview OA), 73 cites. KEEP (relevance 3). User language mid-execution triggers replanning via GPT-4 function calls.
- COME-robot (2404.10220) — ICRA 2025 (IEEE), 82 cites. KEEP. GPT-4V closed-loop feedback and failure restoration for real mobile manipulation.
- Sentinel-VLA (2605.01191) — ICML 2026 (OpenReview), 14 cites. KEEP. A VLA with an internal status-monitor token that triggers reasoning/recovery only on error.
- π*0.6 / RECAP (2511.14759) — tech report (arXiv), 451 cites. DISCARD. Interventions are teleoperation, not language, and there is no peer-reviewed venue.
- Hide-and-Seek (2605.30834) — NeurIPS 2026 (arXiv comment), 21 cites. KEEP (relevance 3). Detects VLA failures from per-timestep trajectory signals.
- ReplanVLM (2407.21762) — RA-L 2024 (IEEE), 81 cites. KEEP. VLM planner with internal (pre-exec) + external (post-exec) error correction.
- Unified VLM + reactive planner + BT failure handling (2503.15202) — IEEE CASE 2025, 13 cites. KEEP (relevance 4).
- PhyCritic (2602.11124) — CVPR 2026, 17 cites. DISCARD. General physical-AI critic/judge model, not a robot system.
- PRIMO R1 "Passive Observer to Active Critic" (2603.15600) — ECCV 2026, 10 cites. KEEP (component, relevance 3). RL-trained video MLLM progress/failure monitor for manipulation.
- Counterfactual VLA (2512.24426) — autonomous driving. DISCARD (not manipulation).
- REMAC (2503.22122) — venue listed by S2 as Pattern Recognition but unconfirmed, 13 cites. UNVERIFIED.
- SwitchVLA (2506.03574) — arXiv only, 21 cites. UNVERIFIED (venue). Mid-execution instruction change for VLAs.
- MILE (2502.13519) — ICRA 2025. DISCARD. Intervention learning, no language.
- KnowLoop (2406.00430) — ICRA 2024 workshop only, 22 cites. KEEP-WEAK (workshop). Uncertainty-based failure detection for a closed-loop LLM planner.
- VeriGraph (2411.10446) — ICRA 2026 (IEEE), 21 cites. KEEP (relevance 3). Scene-graph verification and iterative correction of VLM/LLM plans before execution.
- REX (2405.16710) — ACM DIS 2024, 20 cites. DISCARD (an HCI design study, not a robot system). Useful background for SHRIMP's "explain where failure came from" future work.
- SPR "See, Plan, Rewind" (2603.09292) — "CVPR Findings" (per arXiv comment), 10 cites. UNVERIFIED (Findings track status).
