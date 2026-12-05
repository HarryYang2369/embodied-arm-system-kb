# Closed loops now define embodied arm systems

## 1. Scope, method and counts

**Bottom line.** 168 peer-reviewed, recognised papers from 2022–2026 pass all three of your hard filters (this includes 9 of your 11 seeds, though no notes file verified the venues of SayCan, PaLM-E and CLIPort; the other two seeds, Plan-Seq-Learn and ThinkAct, are sim-only) and present (or directly enable) arm systems on the Human → LLM/VLM/VLA → Simulation → Real robot + correction-loop pipeline. A further 18 pass but were validated only in simulation, and 19 wrist-camera building blocks pass as components. **Only a handful cover all four stages with a correction loop:** SIMPACT (CVPR 2026), Prompting with the Future (RSS 2025), PRoC3S (CoRL 2024), LLM3 (IROS 2024), Language to Rewards (CoRL 2023) and ManipGen (ICRA 2025), the last being the strongest wrist-camera match. None of the automatic twin-preview systems lets a human edit the plan; on that axis SHRIMP's nearest peer-reviewed neighbours are Alchemist (HRI 2024) and the not-yet-cited PerceptTwin (ICRA 2026). Correction loops are the most crowded area (human language corrections, VLM critics, VLA self-monitoring), while **no peer-reviewed, verified wrist-camera-only VLA with simulation and correction exists**, and multi-turn instruction degradation has been measured in only one embodied benchmark (REI-Bench, simulation only). Those two gaps, plus "remembering corrections", are the clearest openings for a SHRIMP follow-up.

**Scope.** Robotic-arm (including mobile- and bimanual-arm) systems from 2022–2026 in which a human instruction drives an LLM, VLM or VLA, optionally through a simulator or digital twin, onto a real robot with feedback or correction. Papers qualify either by solving a real-world problem the authors identify or by improving a named base system and fixing its stated limitation.

**Method.** Six researchers each covered one overlapping slice: LLM/VLM closed-loop planners, VLA models, failure detection and recovery, sim-in-the-loop, wrist-camera systems, and human-in-the-loop. Each ran two phases:
- **Phase 1 (raw list):** candidates were judged on title and abstract only. Sources were Semantic Scholar "cited by" lists of seed and anchor papers (for example ReKep, Inner Monologue, REFLECT, RACER, YAY Robot, Scaling Up, GenSim, RoboGen, Eureka), proceedings index scans (PMLR CoRL 2022–2025 and ICML 2024–2025, RSS 2023–2026, CVPR 2025–2026, NeurIPS 2023–2024) and web searches.
- **Phase 2 (quality filter):** each candidate's abstract, introduction and method were read (often through a keyword scan of the arXiv full text) and checked against the filters below. Venues came from official proceedings pages, OpenReview, arXiv comment fields and Semantic Scholar DOIs; citations from the Semantic Scholar API on 2026-11-26.

I then merged the six notes files, de-duplicated papers that appeared in several slices (combining their evidence), and reconciled conflicting verdicts under the rules in section 2.

**Counts.**

| Stage | Count |
|---|---|
| Raw candidates screened (slice-level, overlapping: ~115 + 77 + 70 + 76 + ~85 + 50+) | ≈ 473 |
| Unique papers after de-duplication | ≈ 390 |
| **Kept, main list (sections 3a–3f)** | **168** (44 marked ⭐) |
| Kept, passed hard filters but sim-only (3g) | 18 |
| Kept as wrist-camera components (table in 3e) | 19 |
| Flagged for your decision (section 6: arXiv-only, workshop-only, near-miss) | ≈ 84 |
| Discarded (section 7) | 98 |

## 2. Quality filters applied

**Your three filters (hard filters):**
1. **Venue:** a peer-reviewed conference or journal, not arXiv-only.
2. **Recognition:** citations reasonable for the paper's age.
3. **Relevance:** the paper fits the pipeline topic: an arm system with a language or VLM/VLA stage, a simulation stage, a correction loop, or a wrist-camera design that serves one of these.

> **⚠ Additions made by the research coordinator (not part of your original brief):**
> - **Citation thresholds normalised for age:** ≥50 for 2022–23, ≥15 for 2024, ≥5 for 2025, any uptake for 2026. **HRI/CHI/UIST venues relaxed by half** (≥25, ≥8, ≥3, any), because citation norms there are lower.
> - **Real-robot validation:** a soft signal. Papers that pass the hard filters but have no real robot go to section 3(g), "Passed hard filters, sim-only", not to the bin.
> - **System contribution vs benchmark/dataset:** pure benchmarks, datasets, surveys and design studies are discarded or listed as background.
> - **Named base system + limitation fixed:** a soft signal, shown in each entry's flags.
> - **Code availability:** a soft signal, shown as a flag.
> - **Camera setup:** a soft signal, shown as a flag (wrist-only / wrist+other / none / ?).
> - **Workshop-only = weak venue:** such papers are listed in section 6.2, not in the main list.
> - **Influential arXiv-only tech reports are flagged, not silently dropped** (section 6.1).
> - **Reconciliation rule:** a paper discarded by one slice only because it was "out of my slice" or had "no human role" is kept if another slice kept it on the merits (for example Prompting with the Future, TidyBot, FLARE, TRANSIC, HIL-SERL, Sentinel-VLA). Each entry notes where verdicts conflicted.

**Context-saving method.** Each researcher wrote every paper's verdict to their notes file as soon as it was made, in batches, and carried forward only compact records (title, venue, link, citations, flags, one-line justification) rather than full paper text. This report was built from those six notes files plus your seed notes; nothing was re-fetched, so where the notes did not verify something, the entry says so rather than guessing.

**How to read the flags.** "✓" = confirmed in the notes; "?" = not verified; "✗" = confirmed absent. "Login needed" = IEEE Xplore, ACM DL, Springer, Elsevier or Science paywall (the arXiv preprint is free). Where two slices disagreed on a fact, both readings are given.

## 3. Main list, grouped by pipeline role

Each paper appears once, in its primary group. "→ see also (x)" marks a cross-reference. ⭐ = top relevance (5) from at least one slice. Citations are Semantic Scholar counts checked 2026-11-26; where slices disagreed, the highest count is used. "(volume page)" means the notes gave only the proceedings volume, not the paper page. Seed papers are marked "(seed, already in your notes)".

## 3(a) LLM/VLM planners with closed-loop feedback

### VoxPoser: Composable 3D Value Maps for Robotic Manipulation with Language Models (2023) ⭐

**Venue:** CoRL 2023 · **Link:** [official](https://proceedings.mlr.press/v229/huang23b.html) (open access) · **arXiv:** [2307.05973](https://arxiv.org/abs/2307.05973) · **Citations:** 1419

**Flags:** real robot ✓, wrist cam none (external RGB-D), code ? (project page voxposer.github.io), base system improved: Code as Policies / primitive-library LLM planners

The LLM writes code that composes 3D affordance and avoidance value maps, so the planner no longer depends on a fixed motion-primitive library. A motion planner re-plans in closed loop under disturbances on a real Franka (Human → LLM → Real, with an MPC-style correction loop). It is the base system for ReKep and Code-as-Monitor, and one of the most-cited papers in the set.

### CoPAL: Corrective Planning of Robot Actions with Large Language Models (2023) ⭐

**Venue:** ICRA 2024 · **Link:** [official](https://doi.org/10.1109/ICRA57147.2024.10610434) (login needed) · **arXiv:** [2310.07263](https://arxiv.org/abs/2310.07263) · **Citations:** 85

**Flags:** real robot ✓ (plus simulation), wrist cam none, code ? (project page hri-eu.github.io/Loom), base system improved: SayCan, Inner Monologue

CoPAL names its base systems directly: SayCan and Inner Monologue feedback does not cover geometric or motion-planner failures. It feeds physical, logical and semantic errors back to the LLM through nested re-planning loops, in simulation and on a real robot. Three slices kept it (planners, failure, human-in-the-loop).

### ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation (2024) ⭐

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/huang25g.html) (open access) · **arXiv:** [2409.01652](https://arxiv.org/abs/2409.01652) · **Citations:** 582

**Flags:** real robot ✓ (wheeled single-arm and bimanual Franka), wrist cam none (calibrated external RGB-D), code ? (project page rekep-robot.github.io), base system improved: VoxPoser

ReKep fixes VoxPoser's coarse value maps and hand-specified task structure. A VLM writes keypoint-constraint functions, and an optimiser re-solves them at about 10 Hz, backtracking to an earlier stage on failure. It is the most-cited VLM-to-constraint planner with explicit replanning.

### Closed-Loop Open-Vocabulary Mobile Manipulation with GPT-4V (COME-robot) (2024) ⭐

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11127975) (login needed) · **arXiv:** [2404.10220](https://arxiv.org/abs/2404.10220) · **Citations:** 82

**Flags:** real robot ✓ (Kinova arm on mobile base), wrist cam wrist+other (wrist images verify each action), code ? (project page come-robot.github.io), base system improved: open-loop open-vocabulary mobile manipulation (OK-Robot style)

GPT-4V writes API calls, then compares wrist-camera images taken before and after each action to verify it, restore failures and replan. This is the clearest peer-reviewed example of a wrist-camera verification loop, which is close to your wrist-camera preference. → see also (e).

### ReplanVLM: Replanning Robotic Tasks With Visual Language Models (2024) ⭐

**Venue:** IEEE RA-L 2024 · **Link:** [official](https://doi.org/10.1109/LRA.2024.3471457) (login needed) · **arXiv:** [2407.21762](https://arxiv.org/abs/2407.21762) · **Citations:** 81

**Flags:** real robot ✓ (UR5), wrist cam none, code ?, base system improved: text-only LLM planners (Inner Monologue / Code as Policies style)

A GPT-4V planner runs two correction loops: it checks its own code before execution, and it replans from images after execution. It solves the problem that text-only planners miss execution errors. A journal-published, plain "VLM planner + replanning" system on a real arm.

### MALMM: Multi-Agent Large Language Models for Zero-Shot Robotic Manipulation (2024) ⭐

**Venue:** IROS 2025 · **Link:** [official](https://doi.org/10.1109/IROS60139.2025.11247340) (login needed) · **arXiv:** [2411.17636](https://arxiv.org/abs/2411.17636) · **Citations:** 39

**Flags:** real robot ✓ (Franka; plus RLBench simulation), wrist cam none, code ? (project page malmm1.github.io), base system improved: Code as Policies, VoxPoser

A single LLM hallucinates over long horizons and gets no intermediate feedback. MALMM splits the work between planner, coder and supervisor agents, returns observations after every step, and lets the supervisor trigger replanning. Kept by both the planner and failure slices. → see also (c).

### OmniManip: Towards General Robotic Manipulation via Object-Centric Interaction Primitives as Spatial Constraints (2025) ⭐

**Venue:** CVPR 2025 · **Link:** [official](https://openaccess.thecvf.com/content/CVPR2025/html/Pan_OmniManip_Towards_General_Robotic_Manipulation_via_Object-Centric_Interaction_Primitives_as_CVPR_2025_paper.html) (open access) · **arXiv:** [2501.03841](https://arxiv.org/abs/2501.03841) · **Citations:** 123

**Flags:** real robot ✓ (Franka), wrist cam none, code ? (project page omnimanip.github.io), base system improved: ReKep, CoPa, MOKA

ReKep, CoPa and MOKA are open-loop at the planning level and imprecise in 3D. OmniManip adds two loops: VLM self-correction by rendering and resampling, and closed-loop 6D pose tracking during execution. A clear "named base + two correction loops" paper.

### Embodied Large Language Models Enable Robots to Complete Complex Tasks in Unpredictable Environments (ELLMER) (2025) ⭐

**Venue:** Nature Machine Intelligence 2025 · **Link:** [official](https://www.nature.com/articles/s42256-025-01005-x) (open access, hybrid) · **arXiv:** [2406.11231](https://arxiv.org/abs/2406.11231) · **Citations:** 245 (journal record)

**Flags:** real robot ✓ (Kinova 7-DoF + ATI force/torque sensor), wrist cam none (external depth camera; force sensor at the wrist), code ✓ (github.com/ruaridhmon/ELLMER, per a secondary source), base system improved: —

ELLMER targets a real-world problem the authors define: abstract kitchen requests such as "make me a hot beverage" in unpredictable settings. GPT-4 with retrieval writes code from a curated skill base, and force plus vision feedback handles disturbances during execution. A high-impact journal system paper that closes the loop with force as well as vision.

### Towards Reliable Code-as-Policies: A Neuro-Symbolic Framework for Embodied Task Planning (NeSyRo) (2025) ⭐

**Venue:** NeurIPS 2025 (spotlight) · **Link:** [official](https://openreview.net/forum?id=VaC4sa96EI) (open access) · **arXiv:** [2510.21302](https://arxiv.org/abs/2510.21302) · **Citations:** 19

**Flags:** real robot ✓ (Franka Research 3; plus RLBench), wrist cam none, code ?, base system improved: Code as Policies

NeSyRo fixes CaP's weak grounding in dynamic or partially observable scenes, which produces wrong or incomplete code. It adds symbolic verification and exploratory "interactive validation" code that gathers missing observations before committing. Explicitly names the base system and the limitation fixed.

### Inner Monologue: Embodied Reasoning through Planning with Language Models (2022) (seed, already in your notes)

**Venue:** CoRL 2022 (PMLR v205; paper page not given in notes) · **Link:** official link not resolved (PMLR v205, open access) · **arXiv:** [2207.05608](https://arxiv.org/abs/2207.05608) · **Citations:** 1895

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: SayCan (planner), with CLIPort skills

Inner Monologue closes SayCan's open loop by feeding success detection, scene description and human answers back into the LLM prompt. It is the reference base system that DoReMi, REFLECT, CoPAL and KnowNo improve on. Venue and citations were re-confirmed by the human-in-the-loop slice.

### Do As I Can, Not As I Say: Grounding Language in Robotic Affordances (SayCan) (2022) (seed, already in your notes)

**Venue:** CoRL 2022 per your brief; **not verified by any notes file** · **Link:** not given in the notes · **arXiv:** 2204.01691 (ID from my own knowledge, not in the notes; verify) · **Citations:** not checked

**Flags:** real robot ✓ (mock and real office kitchen, per your seed notes), wrist cam ?, code ?, base system improved: —

SayCan multiplies LLM usefulness scores by learned affordance values to pick skills, but it never checks whether a skill worked (open loop). It is the most frequently named base system in this survey: Code as Policies, Text2Motion, KnowNo, CoPAL, DoReMi and ProgPrompt all position against it. No slice re-checked its venue or citation count.

### Code as Policies: Language Model Programs for Embodied Control (2022)

**Venue:** ICRA 2023 · **Link:** [official](https://doi.org/10.1109/ICRA48891.2023.10160591) (login needed) · **arXiv:** [2209.07753](https://arxiv.org/abs/2209.07753) · **Citations:** 2402

**Flags:** real robot ✓ (UR5e tabletop; mobile manipulator), wrist cam none, code ? (project page code-as-policies.github.io), base system improved: SayCan

An LLM that only selects from a fixed skill list cannot do spatial or numeric reasoning. CaP has the LLM write Python that calls perception APIs and control primitives; feedback exists only as control loops inside the generated code. It is the base for MALMM, NeSyRo, Statler, PRoC3S, Code-as-Symbolic-Planner and Code-as-Monitor.

### ProgPrompt: Generating Situated Robot Task Plans using Large Language Models (2022)

**Venue:** ICRA 2023 · **Link:** [official](https://doi.org/10.1109/ICRA48891.2023.10161317) (login needed) · **arXiv:** [2209.11302](https://arxiv.org/abs/2209.11302) · **Citations:** 1249

**Flags:** real robot ✓ (Franka Panda), wrist cam none, code ?, base system improved: SayCan and zero-shot LLM planners

Earlier planners produced plans that ignored which objects and actions were available. ProgPrompt writes programmatic plans with precondition assertions and recovery branches, an early form of closed-loop plan checking. Real tabletop demonstration plus VirtualHome evaluation.

### PaLM-E: An Embodied Multimodal Language Model (2023) (seed, already in your notes)

**Venue:** ICML 2023 per your brief; **not verified by any notes file** · **Link:** not given in the notes · **arXiv:** 2303.03378 (ID from my own knowledge, not in the notes; verify) · **Citations:** not checked

**Flags:** real robot ✓ (demonstrations without numbers, per your seed notes), wrist cam ?, code ✗ (closed model), base system improved: SayCan (text-only LLM)

PaLM-E puts images into the language model, so the planner sees the scene and replans from each new image over RT-1 and Interactive Language executors. The VLA slice notes that its successors moved into VLAs (RT-2 onward) rather than closed-loop planners. Venue and citation count were not re-checked.

### Statler: State-Maintaining Language Models for Embodied Reasoning (2023)

**Venue:** ICRA 2024 · **Link:** [official](https://doi.org/10.1109/ICRA57147.2024.10610634) (login needed) · **arXiv:** [2306.17840](https://arxiv.org/abs/2306.17840) · **Citations:** 80

**Flags:** real robot ✓ (UR5), wrist cam none, code ?, base system improved: Code as Policies

CaP keeps no persistent world state, so long-horizon reasoning drifts. Statler adds an LLM-maintained state that is read and rewritten after each action. It addresses the "no memory" limitation you noted for π0.5 and SHRIMP.

### Interactive Planning Using Large Language Models for Partially Observable Robotics Tasks (2023)

**Venue:** ICRA 2024 · **Link:** [official](https://doi.org/10.1109/ICRA57147.2024.10610981) (login needed) · **arXiv:** [2312.06876](https://arxiv.org/abs/2312.06876) · **Citations:** 70

**Flags:** real robot ✓ (Franka), wrist cam none (wrist force/torque sensor only), code ?, base system improved: open-loop LLM planners that assume full observability

The LLM reasons about unknown properties such as mass, plans information-gathering actions (including force/torque probing), interprets the results and replans. The loop is driven by physical feedback, not only vision.

### PIVOT: Iterative Visual Prompting Elicits Actionable Knowledge for VLMs (2024)

**Venue:** ICML 2024 · **Link:** [official](https://proceedings.mlr.press/v235/nasiriany24a.html) (open access) · **arXiv:** [2402.07872](https://arxiv.org/abs/2402.07872) · **Citations:** 290

**Flags:** real robot ✓ (Franka, mobile manipulator, RT-X setups), wrist cam wrist+other (one setup is a Franka with a wrist camera), code ?, base system improved: —

VLMs cannot output continuous coordinates. PIVOT draws candidate actions on the image, lets the VLM choose, and refines the candidates over several rounds. It shows VLM action selection from a wrist view, though its loop is iterative refinement rather than failure recovery. → see also (e).

### Manipulate-Anything: Automating Real-World Robots using Vision-Language Models (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/duan25a.html) (open access) · **arXiv:** [2406.18915](https://arxiv.org/abs/2406.18915) · **Citations:** 142

**Flags:** real robot ✓ (Franka; 7 real + 14 sim tasks), wrist cam wrist+other (wrist among 4 views in simulation), code ✓ (code and prompts on project page), base system improved: VoxPoser, Code as Policies, Scaling Up and Distilling Down

A VLM decomposes the task, generates actions and verifies each subtask, retrying on failure, without privileged state. It beats the named base systems as a demonstration generator, and BC policies trained on its data beat those trained on human demos. → see also (d).

### AutoGPT+P: Affordance-based Task Planning using Large Language Models (2024)

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/p112.html) (open access) · **arXiv:** [2402.10778](https://arxiv.org/abs/2402.10778) · **Citations:** 48

**Flags:** real robot ✓ (ARMAR-6, ARMAR-DE), wrist cam none, code ?, base system improved: —

A real-world problem: plans fail when objects are missing, so the robot must find substitutes ("use a cup instead of a glass"). An affordance scene model, a PDDL planner and a self-correction loop validate and repair plans.

### VeriGraph: Scene Graphs for Execution Verifiable Robot Planning (2024)

**Venue:** ICRA 2026 · **Link:** [official](https://doi.org/10.1109/ICRA57385.2026.11697591) (login needed) · **arXiv:** [2411.10446](https://arxiv.org/abs/2411.10446) · **Citations:** 21

**Flags:** real robot ✓, wrist cam none, code ? (project page verigraph-agent.github.io), base system improved: — (infeasible LLM/VLM plans)

A scene graph built from the image acts as a symbolic checker: each planned action is verified against it and violations go back to the planner before execution. It is a symbolic alternative to your simulation preview stage. → see also (d).

### RoboDexVLM: Visual Language Model-Enabled Task Planning and Motion Control for Dexterous Robot Manipulation (2025)

**Venue:** IROS 2025 · **Link:** [official](https://doi.org/10.1109/IROS60139.2025.11247714) (login needed) · **arXiv:** [2503.01616](https://arxiv.org/abs/2503.01616) · **Citations:** 33

**Flags:** real robot ✓ (UR5 + dexterous hand), wrist cam none, code ? (project page), base system improved: VLM planners limited to parallel grippers

Adds language-guided dexterous grasping and a task-level recovery loop to VLM planning. Relevant because SHRIMP also uses dexterous (Tesollo) hands.

### ExploreVLM: Closed-Loop Robot Exploration Task Planning with Vision-Language Models (2025)

**Venue:** ROBIO 2025 (lower-tier IEEE conference) · **Link:** [official](https://doi.org/10.1109/ROBIO66223.2025.11377225) (login needed) · **arXiv:** [2508.11918](https://arxiv.org/abs/2508.11918) · **Citations:** 12

**Flags:** real robot ✓ (UR5), wrist cam none, code ?, base system improved: — (VLM planners that cannot explore or adapt)

A dual-stage VLM planner with self-reflection, an object-centric spatial graph, a step validator and replanning. Passes the 2025 citation bar; the venue is weaker than the rest of this group.

### A Closed-Loop Multi-Agent Framework for Robust Multi-Robot Manipulation (2026)

**Venue:** RSS 2026 · **Link:** [official](https://www.roboticsproceedings.org/rss22/p036.html) (open access) · **arXiv:** [2607.06990](https://arxiv.org/abs/2607.06990) · **Citations:** 5

**Flags:** real robot ✓ (6 real multi-arm tasks), wrist cam none, code ?, base system improved: — (multi-robot LLM planners that treat manipulation as an idealised primitive)

Planning, execution and monitoring agents ground plans in contact-rich execution and replan hierarchically on failure. A 2026 multi-arm extension of the closed-loop planner pattern.

### Code-as-Symbolic-Planner: Foundation Model-Based Robot Planning via Symbolic Code Generation (2025)

**Venue:** IROS 2025 · **Link:** [official](https://doi.org/10.1109/IROS60139.2025.11247174) (login needed) · **arXiv:** [2503.01700](https://arxiv.org/abs/2503.01700) · **Citations:** 17

**Flags:** real robot ✓ (two arms), wrist cam none, code ?, base system improved: Code as Policies

The LLM writes symbolic search and solver code, then self-checks and refines it over several rounds (PyBullet + real arms). Tasks are mostly block and box rearrangement.

### BUMBLE: Unifying Reasoning and Acting with Vision-Language Models for Building-wide Mobile Manipulation (2024)

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11128444) (login needed) · **arXiv:** [2410.06237](https://arxiv.org/abs/2410.06237) · **Citations:** 46

**Flags:** real robot ✓ (TIAGo), wrist cam none (wrist force/torque only), code ?, base system improved: —

A VLM with short- and long-term failure memory picks skills and parameters for building-scale tasks and recovers from failures. Navigation-heavy; arm manipulation is only part of each task.

### Wonderful Team: Zero-Shot Physical Task Planning with Visual LLMs (2024)

**Venue:** TMLR 2025 · **Link:** [official](https://openreview.net/forum?id=b2MIBuQnak) (open access) · **arXiv:** [2407.19094](https://arxiv.org/abs/2407.19094) · **Citations:** 16

**Flags:** real robot ✓ (7 real tasks + VIMABench), wrist cam none, code ?, base system improved: —

Supervisor, grounding and verification VLLM agents check and revise each other. It just meets the 2024 bar, and its verification is inside the planner rather than coming from execution.

### Uni-Skill: Self-Evolving Skill Repository (2026)

**Venue:** ICRA 2026 · **Link:** [official](https://doi.org/10.1109/ICRA57385.2026.11697397) (login needed) · **arXiv:** [2603.02623](https://arxiv.org/abs/2603.02623) · **Citations:** 13

**Flags:** real robot ✓ (Franka), wrist cam ?, code ?, base system improved: —

The planner adds missing skills to its repository during planning. It passes the 2026 bar, but its loop grows the skill set rather than correcting execution, so relevance is moderate.

## 3(b) VLA models and hierarchical / enhanced VLAs

### π0.5: a Vision-Language-Action Model with Open-World Generalization (2025) ⭐ (seed, already in your notes)

**Venue:** CoRL 2025 · **Link:** [official](https://proceedings.mlr.press/v305/black25a.html) (open access) · **arXiv:** [2504.16054](https://arxiv.org/abs/2504.16054) · **Citations:** 3045

**Flags:** real robot ✓ (mobile manipulators in unseen homes), wrist cam wrist+other (4 cameras), code ?, base system improved: π0

Venue verified: π0.5 is **published at CoRL 2025**, not an arXiv-only tech report. One model predicts the next subtask in text and then the action chunk, re-predicting the subtask from fresh images each step (Human → VLA → Real, with an implicit replanning loop). It is the reference "hierarchical inside one model" VLA and the base for ViFailback, YUBI and Ctrl-World.

### RT-H: Action Hierarchies Using Language (2024) ⭐

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/p049.html) (open access) · **arXiv:** [2403.01823](https://arxiv.org/abs/2403.01823) · **Citations:** 298

**Flags:** real robot ✓ (Google mobile manipulator), wrist cam none, code ✗ (none released), base system improved: RT-2

RT-H fixes RT-2's lack of data sharing across tasks and lack of a correction interface. The VLA first predicts a "language motion" ("move arm forward"); people correct the robot by editing that motion mid-execution, and the policy trains on the corrections. Kept by three slices (VLA, failure, human-in-the-loop). → see also (f).

### Hi Robot: Open-Ended Instruction Following with Hierarchical Vision-Language-Action Models (2025) ⭐

**Venue:** ICML 2025 · **Link:** [official](https://proceedings.mlr.press/v267/shi25d.html) (open access) · **arXiv:** [2502.19417](https://arxiv.org/abs/2502.19417) · **Citations:** 366

**Flags:** real robot ✓ (UR5e, bimanual ARX, mobile ALOHA), wrist cam wrist+other (base + wrist cameras), code ? (no public code, per the wrist slice's recollection), base system improved: π0

A flat π0 cannot follow complex prompts or take feedback mid-task. A high-level VLM turns prompts and live interjections ("that's not trash") into atomic language commands for π0. Four slices kept it; it is the direct precursor of π0.5's high-level inference. → see also (e), (f).

### Robotic Control via Embodied Chain-of-Thought Reasoning (ECoT) (2024) ⭐

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/zawalski25a.html) (open access) · **arXiv:** [2407.08693](https://arxiv.org/abs/2407.08693) · **Citations:** 487

**Flags:** real robot ✓ (WidowX/Bridge), wrist cam none, code ✓, base system improved: OpenVLA

ECoT trains OpenVLA to emit a plan, sub-task, motion, gripper position and bounding boxes before acting (+28% absolute success). People can correct failures by editing the reasoning text, giving an interpretable correction interface on a named base VLA.

### OneTwoVLA: A Unified Vision-Language-Action Model with Adaptive Reasoning (2025) ⭐

**Venue:** ICLR 2026 · **Link:** [official](https://openreview.net/forum?id=tWMfhoP3as) (open access) · **arXiv:** [2505.11917](https://arxiv.org/abs/2505.11917) · **Citations:** 143

**Flags:** real robot ✓ (long-horizon dexterous tasks), wrist cam ? (π0-based; likely wrist, not verified), code ?, base system improved: dual-system VLAs and flat VLAs

One model switches between explicit reasoning at critical moments and acting. It explicitly evaluates error detection and recovery and natural human interaction, so it covers the feedback-loop stage inside a VLA.

### MolmoAct: Action Reasoning Models that can Reason in Space (2025) ⭐

**Venue:** ICRA 2026 · **Link:** [official](https://doi.org/10.1109/ICRA57385.2026.11696546) (login needed) · **arXiv:** [2508.07917](https://arxiv.org/abs/2508.07917) · **Citations:** 259

**Flags:** real robot ✓ (Franka single-arm and bimanual), wrist cam ?, code ✓ (weights, code and data open), base system improved: π0 / OpenVLA (compared against π0-FAST)

MolmoAct reasons in three stages (perceive depth, plan a 2D trace, act) and lets users steer the robot by editing or drawing the trace. That human-editable plan is conceptually close to SHRIMP's edit step, on the VLA side.

### CollabVLA: Self-Reflective Vision-Language-Action Model Dreaming Together with Human (2025) ⭐

**Venue:** ICRA 2026 · **Link:** [official](https://openreview.net/forum?id=vjf6lpAjMW) (OpenReview record, open access; IEEE Xplore version needs login) · **arXiv:** [2509.14889](https://arxiv.org/abs/2509.14889) · **Citations:** 7

**Flags:** real robot ?, wrist cam ?, code ?, base system improved: prior VLAs (domain overfitting, opaque reasoning) and slow "dreaming" agents

A mixture-of-experts VLA that self-reflects and asks a human for guidance when uncertain or after repeated failure. One of the few peer-reviewed VLAs whose loop names the human as the correction channel; passes the 2025 bar (≥5).

### RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control (2023)

**Venue:** CoRL 2023 · **Link:** [official](https://proceedings.mlr.press/v229/zitkovich23a.html) (open access) · **arXiv:** [2307.15818](https://arxiv.org/abs/2307.15818) · **Citations:** 5419

**Flags:** real robot ✓, wrist cam none, code ✗ (closed weights), base system improved: RT-1

Co-fine-tuning a web-scale VLM with actions as text tokens gives the semantic generalisation RT-1 lacked; the paper coined "VLA". Its stated limits (closed, 1–3 Hz, no correction loop) are what RT-H, OpenVLA and ECoT fix.

### OpenVLA: An Open-Source Vision-Language-Action Model (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/kim25c.html) (open access) · **arXiv:** [2406.09246](https://arxiv.org/abs/2406.09246) · **Citations:** 4735

**Flags:** real robot ✓ (WidowX, Franka), wrist cam none (single third-person image), code ✓, base system improved: RT-2

An open 7B VLA that beats the closed RT-2-X by 16.5% absolute with 7× fewer parameters. It is the most-extended open base VLA (OFT, ECoT, TraceVLA, RoboMonkey, SimpleVLA-RL, iRe-VLA, HAMSTER).

### π0: A Vision-Language-Action Flow Model for General Robot Control (2024)

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p010.html) (open access) · **arXiv:** [2410.24164](https://arxiv.org/abs/2410.24164) · **Citations:** 3883

**Flags:** real robot ✓ (7 platforms incl. bimanual), wrist cam wrist+other (base + wrist), code ✓ (openpi), base system improved: RT-2 / OpenVLA (autoregressive VLAs)

Venue verified: **published at RSS 2025**, not arXiv-only. A flow-matching action expert on PaliGemma outputs 50 Hz action chunks for dexterous tasks. It is the base for Hi Robot, π0.5, Knowledge Insulation, RTC, FAST and many wrist-camera follow-ups.

### HAMSTER: Hierarchical Action Models for Open-World Robot Manipulation (2025) (seed, already in your notes)

**Venue:** ICLR 2025 · **Link:** [official](https://openreview.net/forum?id=h7aQxzKbq6) (open access) · **arXiv:** [2502.05485](https://arxiv.org/abs/2502.05485) · **Citations:** 189

**Flags:** real robot ✓, wrist cam none (third-person RGB-D), code ?, base system improved: OpenVLA-style monolithic VLAs

A VLM draws a 2D gripper path once per episode and a 3D policy follows it. It improves viewpoint robustness over OpenVLA but never replans.

### Interactive Language: Talking to Robots in Real Time (2022)

**Venue:** IEEE RA-L 2023 (per Semantic Scholar) · **Link:** official link not resolved (IEEE Xplore, login needed; DOI not retrieved) · **arXiv:** [2210.06407](https://arxiv.org/abs/2210.06407) · **Citations:** 376

**Flags:** real robot ✓ (tabletop arm; UR5 per the VLA slice, not re-verified by the HITL slice), wrist cam none, code ? (Language-Table dataset released), base system improved: —

A language-conditioned visuomotor policy trained on about 600k annotated trajectories accepts continuous corrective speech during execution. PaLM-E (seed) used it as a low-level executor; it established the "language correction → policy" interface before VLMs. → see also (f).

### CoT-VLA: Visual Chain-of-Thought Reasoning for Vision-Language-Action Models (2025)

**Venue:** CVPR 2025 · **Link:** [official](https://openaccess.thecvf.com/content/CVPR2025/html/Zhao_CoT-VLA_Visual_Chain-of-Thought_Reasoning_for_Vision-Language-Action_Models_CVPR_2025_paper.html) (open access) · **arXiv:** [2503.22020](https://arxiv.org/abs/2503.22020) · **Citations:** 707

**Flags:** real robot ✓ (Franka), wrist cam ?, code ?, base system improved: OpenVLA-style direct VLAs

Predicts a future subgoal image before the action chunk (+17% on real tasks). A natural comparison point for "VLM plans, VLA acts", but without a correction loop.

### Steering Your Generalists: Improving Robotic Foundation Models via Value Guidance (V-GPS) (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/nakamoto25a.html) (open access) · **arXiv:** [2410.13816](https://arxiv.org/abs/2410.13816) · **Citations:** 186

**Flags:** real robot ✓ (WidowX, 12 tasks), wrist cam none, code ?, base system improved: Octo, OpenVLA, RT-1-X

An offline-RL value function re-ranks sampled actions at deployment, with no fine-tuning of the generalist. The ancestor of RoboMonkey-style test-time steering.

### HiRT: Enhancing Robotic Control with Hierarchical Robot Transformers (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/zhang25b.html) (open access) · **arXiv:** [2410.05273](https://arxiv.org/abs/2410.05273) · **Citations:** 109

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: RT-2 / OpenVLA (slow control)

A slow VLM produces latent conditioning at a low rate and a fast policy runs at a high rate. An early dual-system VLA that helps frame where the LLM/VLM and VLA split in your pipeline.

### RT-Trajectory: Robotic Task Generalization via Hindsight Trajectory Sketches (2023)

**Venue:** ICLR 2024 (spotlight) · **Link:** [official](https://openreview.net/forum?id=F1TKzG8LJO) (open access) · **arXiv:** [2311.01977](https://arxiv.org/abs/2311.01977) · **Citations:** 199

**Flags:** real robot ✓, wrist cam none, code ?, base system improved: RT-1 / RT-2

Conditions the policy on coarse 2D trajectory sketches that humans or VLMs can draw. The ancestor of HAMSTER and MolmoAct trace conditioning, and a natural human correction interface.

### TraceVLA: Visual Trace Prompting Enhances Spatial-Temporal Awareness for Generalist Robotic Policies (2024)

**Venue:** ICLR 2025 · **Link:** [official](https://openreview.net/forum?id=b1CVu9l5GO) (open access) · **arXiv:** [2412.10345](https://arxiv.org/abs/2412.10345) · **Citations:** 384

**Flags:** real robot ✓ (WidowX), wrist cam none, code ?, base system improved: OpenVLA

Overlays point-tracking traces of motion history on the input image: +10% on SimplerEnv and 3.5× on real tasks over OpenVLA.

### DexGraspVLA: A Vision-Language-Action Framework Towards General Dexterous Grasping (2025)

**Venue:** AAAI 2026 · **Link:** [official](https://ojs.aaai.org/index.php/AAAI/article/view/38953) (open access) · **arXiv:** [2502.20900](https://arxiv.org/abs/2502.20900) · **Citations:** 152

**Flags:** real robot ✓ (RealMan arm + PsiBot hand), wrist cam wrist+other (wrist D405C + head D435), code ✓, base system improved: — (dexterous grasping in clutter)

A pre-trained VLM planner decomposes the prompt, monitors execution and resets with a new grasp instruction on failure; a diffusion controller acts on domain-invariant features. Over 90% success in thousands of unseen cluttered scenes. → see also (e).

### Long-VLA: Unleashing Long-Horizon Capability of Vision Language Action Model (2025)

**Venue:** CoRL 2025 · **Link:** [official](https://proceedings.mlr.press/v305/fan25a.html) (open access) · **arXiv:** [2508.19958](https://arxiv.org/abs/2508.19958) · **Citations:** 81

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: — (skill-chaining failures in VLAs)

Phase-aware input masking lets an end-to-end VLA handle long-horizon tasks without an external planner; introduces L-CALVIN. The "VLA-only" alternative to a hierarchical planner.

### OpenVLA-OFT: Fine-Tuning Vision-Language-Action Models: Optimizing Speed and Success (2025)

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p017.html) (open access) · **arXiv:** [2502.19645](https://arxiv.org/abs/2502.19645) · **Citations:** 1306

**Flags:** real robot ✓ (ALOHA bimanual), wrist cam wrist+other (adds wrist cameras), code ✓, base system improved: OpenVLA

Parallel decoding, action chunking and continuous actions make OpenVLA 25–50× faster and lift LIBERO to 97.1%. The canonical "fix the named base's stated limits" VLA paper, and the base of SimpleVLA-RL.

### DexVLA: Vision-Language Model with Plug-In Diffusion Expert for General Robot Control (2025)

**Venue:** CoRL 2025 · **Link:** [official](https://proceedings.mlr.press/v305/wen25b.html) (open access) · **arXiv:** [2502.05855](https://arxiv.org/abs/2502.05855) · **Citations:** 281

**Flags:** real robot ✓ (multiple embodiments incl. dexterous), wrist cam wrist (other views not recorded), code ✓, base system improved: π0, OpenVLA, Octo

A 1B diffusion action expert with an embodiment curriculum and sub-step reasoning handles long-horizon laundry folding. Directly compared against π0.

### ConRFT: A Reinforced Fine-tuning Method for VLA Models via Consistency Policy (2025)

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p019.html) (open access) · **arXiv:** [2502.05450](https://arxiv.org/abs/2502.05450) · **Citations:** 215

**Flags:** real robot ✓ (Franka), wrist cam wrist+other (wrist + side), code ✓, base system improved: Octo

Offline then online RL with human interventions reaches 96.3% on 8 real contact-rich tasks in 45–90 minutes. Real-world fine-tuning of a named base VLA with a human correction loop.

### RLDG: Robotic Generalist Policy Distillation via Reinforcement Learning (2024)

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p028.html) (open access) · **arXiv:** [2412.09858](https://arxiv.org/abs/2412.09858) · **Citations:** 69

**Flags:** real robot ✓ (connector insertion, assembly), wrist cam wrist, code ?, base system improved: OpenVLA, Octo

RL specialists generate the fine-tuning data for generalist VLAs, giving up to 40% higher success than human teleoperation data.

### Improving Vision-Language-Action Model with Online Reinforcement Learning (iRe-VLA) (2025)

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11127299) (login needed) · **arXiv:** [2501.16664](https://arxiv.org/abs/2501.16664) · **Citations:** 154

**Flags:** real robot ✓ (plus simulation), wrist cam ?, code ?, base system improved: — (unstable online RL on large VLAs)

Alternates RL on a lightweight action head with supervised fine-tuning to keep the VLM stable. An early stable recipe for online improvement of a VLA.

### RT-1: Robotics Transformer for Real-World Control at Scale (2022)

**Venue:** RSS 2023 · **Link:** [official](https://www.roboticsproceedings.org/rss19/p025.html) (open access) · **arXiv:** [2212.06817](https://arxiv.org/abs/2212.06817) · **Citations:** 3341

**Flags:** real robot ✓ (Everyday Robots mobile manipulator), wrist cam none, code ?, base system improved: —

The executor under SayCan and PaLM-E (seeds) and the root of the RT lineage. No language reasoning and no correction loop, which RT-2 and RT-H add.

### Octo: An Open-Source Generalist Robot Policy (2024)

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/p090.html) (open access) · **arXiv:** [2405.12213](https://arxiv.org/abs/2405.12213) · **Citations:** 2388

**Flags:** real robot ✓ (9 platforms), wrist cam wrist+other (optional wrist input), code ✓, base system improved: — (closed, inflexible generalist policies)

An open transformer diffusion policy trained on 800k Open X-Embodiment episodes; the base later improved by ConRFT, RLDG and V-GPS.

### FAST: Efficient Action Tokenization for Vision-Language-Action Models (π0-FAST) (2025)

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p012.html) (open access) · **arXiv:** [2501.09747](https://arxiv.org/abs/2501.09747) · **Citations:** 922

**Flags:** real robot ✓, wrist cam wrist, code ?, base system improved: autoregressive VLAs (per-dimension binning)

DCT-based tokenisation lets an autoregressive π0-FAST match diffusion π0 with 5× less training time. An action-head choice, with no correction loop.

### RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation (2024)

**Venue:** ICLR 2025 · **Link:** [official](https://openreview.net/forum?id=yAzN4tz7oI) (open access) · **arXiv:** [2410.07864](https://arxiv.org/abs/2410.07864) · **Citations:** 1120

**Flags:** real robot ✓ (ALOHA dual-arm), wrist cam wrist+other (2 wrist + 1 exterior), code ✓ (open), base system improved: — (bimanual data scarcity)

A 1.2B diffusion transformer with a unified action space; the leading open bimanual VLA, with wrist cameras central to its observations.

### TinyVLA: Towards Fast, Data-Efficient Vision-Language-Action Models (2024)

**Venue:** IEEE RA-L 2025 · **Link:** [official](https://doi.org/10.1109/LRA.2025.3544909) (login needed) · **arXiv:** [2409.12514](https://arxiv.org/abs/2409.12514) · **Citations:** 515

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: OpenVLA

A compact VLM plus diffusion decoder, with no robot-data pretraining. An efficiency fix useful if your VLA must run on-board.

### Diffusion-VLA: Scaling Robot Foundation Models via Unified Diffusion and Autoregression (2024)

**Venue:** ICML 2025 · **Link:** [official](https://proceedings.mlr.press/v267/wen25g.html) (open access) · **arXiv:** [2412.03293](https://arxiv.org/abs/2412.03293) · **Citations:** 58

**Flags:** real robot ✓ (Franka, bimanual), wrist cam ?, code ?, base system improved: — (AR VLAs poor at continuous actions)

Injects autoregressive reasoning into a diffusion action head. Interpretable reasoning text, no correction loop; the arXiv title differs from the ICML title.

### HybridVLA: Collaborative Diffusion and Autoregression in a Unified Vision-Language-Action Model (2025)

**Venue:** ICLR 2026 · **Link:** [official](https://openreview.net/forum?id=H1KDMNOKQn) (open access; a second record [PklMD8PwUy](https://openreview.net/forum?id=PklMD8PwUy) also exists, canonical one unconfirmed) · **arXiv:** [2503.10631](https://arxiv.org/abs/2503.10631) · **Citations:** 237

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: diffusion-head VLAs (CogACT / π0 style)

Combines diffusion and autoregression in one LLM: +14% in simulation and +19% on the real robot.

### Dita: Scaling Diffusion Transformer for Generalist Vision-Language-Action Policy (2025)

**Venue:** ICCV 2025 · **Link:** [official](https://openaccess.thecvf.com/content/ICCV2025/html/Hou_Dita_Scaling_Diffusion_Transformer_for_Generalist_Vision-Language-Action_Policy_ICCV_2025_paper.html) (open access) · **arXiv:** [2503.19757](https://arxiv.org/abs/2503.19757) · **Citations:** 108

**Flags:** real robot ✓ (Franka), wrist cam ?, code ✓ (open), base system improved: Octo / OpenVLA shallow action heads

A causal transformer denoises action chunks directly over raw visual tokens, with 10-shot real-world adaptation.

### FLOWER: Democratizing Generalist Robot Policies with Efficient Vision-Language-Flow Models (2025)

**Venue:** CoRL 2025 · **Link:** [official](https://proceedings.mlr.press/v305/reuss25a.html) (open access) · **arXiv:** [2509.04996](https://arxiv.org/abs/2509.04996) · **Citations:** 84

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: π0 / OpenVLA (costly to pretrain and run)

A ~950M VLA pretrained in about 200 H100 hours; suited to labs with limited compute.

### SpatialVLA: Exploring Spatial Representations for Visual-Language-Action Model (2025)

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p011.html) (open access) · **arXiv:** [2501.15830](https://arxiv.org/abs/2501.15830) · **Citations:** 704

**Flags:** real robot ✓ (WidowX, Franka), wrist cam none, code ✓ (open weights), base system improved: OpenVLA / RT-2 (2D-only)

Ego3D position encoding and adaptive action grids for cross-embodiment spatial reasoning.

### PointVLA: Injecting the 3D World into Vision-Language-Action Models (2025)

**Venue:** IEEE RA-L 2026 (per an OpenReview record; confirm on IEEE Xplore) · **Link:** [official](https://openreview.net/forum?id=2EbNuK525w) (OpenReview record, open access; IEEE version needs login) · **arXiv:** [2503.07511](https://arxiv.org/abs/2503.07511) · **Citations:** 141

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: DexVLA / π0-style 2D VLAs

Adds point clouds to a pretrained VLA through a lightweight injector, without retraining the backbone.

### Knowledge Insulating Vision-Language-Action Models: Train Fast, Run Fast, Generalize Better (2025)

**Venue:** NeurIPS 2025 (spotlight) · **Link:** [official](https://openreview.net/forum?id=cb0xbZ3APM) (open access) · **arXiv:** [2505.23705](https://arxiv.org/abs/2505.23705) · **Citations:** 207

**Flags:** real robot ✓, wrist cam wrist, code ?, base system improved: π0

Stops action-expert gradients from degrading the VLM and co-trains with FAST tokens; the recipe behind π0.5-KI.

### Real-Time Execution of Action Chunking Flow Policies (RTC) (2025)

**Venue:** NeurIPS 2025 · **Link:** [official](https://openreview.net/forum?id=UkR2zO5uww) (open access) · **arXiv:** [2506.07339](https://arxiv.org/abs/2506.07339) · **Citations:** 451

**Flags:** real robot ✓, wrist cam wrist, code ?, base system improved: π0 / π0.5 deployment

Freezes executing actions and inpaints the next chunk so latency no longer causes pauses or jerks. A deployment fix that matters for any real-robot VLA.

### UniVLA: Learning to Act Anywhere with Task-centric Latent Actions (2025)

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p014.html) (open access) · **arXiv:** [2505.06111](https://arxiv.org/abs/2505.06111) · **Citations:** 614

**Flags:** real robot ✓, wrist cam none?, code ✓, base system improved: OpenVLA-style VLAs (need action-labelled data)

Learns task-centric latent actions from videos for cross-embodiment planning with less compute.

### Latent Action Pretraining from Videos (LAPA) (2024)

**Venue:** ICLR 2025 · **Link:** [official](https://openreview.net/forum?id=VYOe2eBQeh) (open access) · **arXiv:** [2410.11758](https://arxiv.org/abs/2410.11758) · **Citations:** 467

**Flags:** real robot ✓, wrist cam none, code ?, base system improved: OpenVLA (beats it cross-embodiment)

Pretrains a VLA on latent actions from action-free (including human) videos, addressing HAMSTER's "train on human video" future-work item.

### GR-1: Unleashing Large-Scale Video Generative Pre-training for Visual Robot Manipulation (2023)

**Venue:** ICLR 2024 · **Link:** [official](https://openreview.net/forum?id=NxoFmGgWC9) (open access) · **arXiv:** [2312.13139](https://arxiv.org/abs/2312.13139) · **Citations:** 602

**Flags:** real robot ✓, wrist cam wrist+other (static + gripper camera), code ?, base system improved: — (robot data scarcity)

Video-prediction pretraining (Ego4D) then joint action and future-frame prediction; CALVIN 88.9% → 94.9%. Its successors GR-2/GR-3 are arXiv-only (section 6).

### Video Prediction Policy: A Generalist Robot Policy with Predictive Visual Representations (VPP) (2024)

**Venue:** ICML 2025 (spotlight) · **Link:** [official](https://proceedings.mlr.press/v267/hu25g.html) (open access) · **arXiv:** [2412.14803](https://arxiv.org/abs/2412.14803) · **Citations:** 480

**Flags:** real robot ✓ (incl. dexterous hand), wrist cam wrist? (not verified), code ?, base system improved: policies with static vision encoders

Uses predictive representations from a fine-tuned video diffusion model as the policy's visual input.

### Seer: Predictive Inverse Dynamics Models are Scalable Learners for Robotic Manipulation (2024)

**Venue:** ICLR 2025 (oral) · **Link:** [official](https://openreview.net/forum?id=meRCKuUpmc) (open access) · **arXiv:** [2412.15109](https://arxiv.org/abs/2412.15109) · **Citations:** 248

**Flags:** real robot ✓, wrist cam wrist, code ?, base system improved: — (vision and action learned separately)

End-to-end foresight plus inverse dynamics. A strong language-conditioned policy, borderline for the "VLA" label.

### UP-VLA: A Unified Understanding and Prediction Model for Embodied Agent (2025)

**Venue:** ICML 2025 · **Link:** [official](https://proceedings.mlr.press/v267/zhang25w.html) (open access) · **arXiv:** [2501.18867](https://arxiv.org/abs/2501.18867) · **Citations:** 124

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: VLM-based VLAs (weak on low-level spatial/dynamics information)

Joint understanding and future prediction inside the VLA.

### LLaRA: Supercharging Robot Learning Data for Vision-Language Policy (2024)

**Venue:** ICLR 2025 · **Link:** [official](https://openreview.net/forum?id=iVxxgZlXh6) (open access) · **arXiv:** [2406.20095](https://arxiv.org/abs/2406.20095) · **Citations:** 73

**Flags:** real robot ✓, wrist cam none, code ✓, base system improved: — (VLMs are not natively policies)

Reformulates behaviour-cloning data as conversation-style instruction tuning with auxiliary self-supervised data.

### Magma: A Foundation Model for Multimodal AI Agents (2025)

**Venue:** CVPR 2025 · **Link:** [official](https://openaccess.thecvf.com/content/CVPR2025/html/Yang_Magma_A_Foundation_Model_for_Multimodal_AI_Agents_CVPR_2025_paper.html) (open access) · **arXiv:** [2502.13130](https://arxiv.org/abs/2502.13130) · **Citations:** 199

**Flags:** real robot ✓ (WidowX), wrist cam none, code ?, base system improved: OpenVLA (outperforms on manipulation)

Set-of-Mark and Trace-of-Mark pretraining for both UI agents and robots.

### InstructVLA: Vision-Language-Action Instruction Tuning from Understanding to Manipulation (2025)

**Venue:** ICLR 2026 · **Link:** [official](https://openreview.net/forum?id=tsxwloasw5) (open access) · **arXiv:** [2507.17520](https://arxiv.org/abs/2507.17520) · **Citations:** 87

**Flags:** real robot ✓ (per abstract), wrist cam ?, code ?, base system improved: SpatialVLA, OpenVLA (fine-tuning destroys reasoning)

Mixture-of-experts adaptation keeps the VLM's reasoning while it learns to act (+33% over SpatialVLA on SimplerEnv-Instruct). Relevant to the instruction-parsing stage.

### ChatVLA: Unified Multimodal Understanding and Robot Control with Vision-Language-Action Model (2025)

**Venue:** EMNLP 2025 · **Link:** official link not resolved (ACL Anthology, EMNLP 2025 pp. 5377–5395, open access) · **arXiv:** [2502.14420](https://arxiv.org/abs/2502.14420) · **Citations:** 157

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: OpenVLA / ECoT (forgetting and task interference)

Phased alignment plus mixture-of-experts to keep visual question answering and control from interfering.

### CLIPort: What and Where Pathways for Robotic Manipulation (seed, already in your notes)

**Venue:** **not verified by any notes file.** Your brief lists it as CoRL 2022; to my knowledge it is CoRL 2021, which would place it before the 2022–2026 window (verify) · **Link:** not given in the notes · **arXiv:** 2109.12098 (ID from my own knowledge, not in the notes; verify) · **Citations:** not checked

**Flags:** real robot ?, wrist cam none (top-down RGB-D, per your seed notes), code ?, base system improved: Transporter Networks (adds CLIP semantics)

A language-conditioned pick-and-place policy that fuses frozen CLIP semantics with a Transporter spatial stream. It is the skill layer under Inner Monologue and the base system for GenSim. No slice re-checked its venue.

### RoboMamba: Efficient Vision-Language-Action Model for Robotic Reasoning and Manipulation (2024)

**Venue:** NeurIPS 2024 · **Link:** [official](https://openreview.net/forum?id=JxOQeg1NkH) (open access) · **arXiv:** [2406.04339](https://arxiv.org/abs/2406.04339) · **Citations:** 178

**Flags:** real robot ✓ (limited demos), wrist cam ?, code ?, base system improved: transformer MLLM VLAs (high inference cost)

A Mamba backbone gives about 3× faster inference, but it predicts end-effector poses rather than continuous control (relevance 2).

## 3(c) Failure detection, recovery and correction loops

### REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction (2023) ⭐

**Venue:** CoRL 2023 · **Link:** [official](https://proceedings.mlr.press/v229/liu23g.html) (open access) · **arXiv:** [2306.15724](https://arxiv.org/abs/2306.15724) · **Citations:** 375

**Flags:** real robot ✓ (UR5e; plus AI2-THOR), wrist cam none, code ✓, base system improved: Inner Monologue

Inner Monologue's binary success detectors do not say *why* a step failed. REFLECT builds a hierarchical vision, audio and contact summary; the LLM explains the failure and writes a corrected plan, and the paper introduces the RoboFail dataset. Kept by three slices; it answers SHRIMP's future-work item on showing users where a failure came from.

### DoReMi: Grounding Language Model by Detecting and Recovering from Plan-Execution Misalignment (2023) ⭐

**Venue:** IROS 2024 · **Link:** [official](https://doi.org/10.1109/IROS58592.2024.10802284) (login needed) · **arXiv:** [2307.00329](https://arxiv.org/abs/2307.00329) · **Citations:** 128

**Flags:** real robot ✓ (UR5e + dexterous hand; humanoid in simulation), wrist cam none, code ? (project page), base system improved: Inner Monologue, SayCan

Inner Monologue and SayCan give feedback only when a skill ends. DoReMi's LLM writes constraints for each step and a VLM checks them continuously, so recovery starts immediately. A direct fix of a named seed's stated limitation.

### RACER: Rich Language-Guided Failure Recovery Policies for Imitation Learning (2024) ⭐ (seed, already in your notes)

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11127799) (login needed) · **arXiv:** [2409.14674](https://arxiv.org/abs/2409.14674) · **Citations:** 77

**Flags:** real robot ✓ (Franka), wrist cam wrist+other in simulation (actor sees front, shoulder and wrist views; supervisor sees front only); real-robot cameras not stated, code ?, base system improved: RVT (no recovery), YAY Robot (human-only corrections)

Venue verified as ICRA 2025. Simulation generates failure-and-recovery data; a LLaVA supervisor writes rich-language corrections for an RVT actor after every step, with optional human override. The reference automatic-critic loop.

### Code-as-Monitor: Constraint-aware Visual Programming for Reactive and Proactive Robotic Failure Detection (2024) ⭐

**Venue:** CVPR 2025 · **Link:** [official](https://openaccess.thecvf.com/content/CVPR2025/html/Zhou_Code-as-Monitor_Constraint-aware_Visual_Programming_for_Reactive_and_Proactive_Robotic_Failure_CVPR_2025_paper.html) (open access) · **arXiv:** [2412.04455](https://arxiv.org/abs/2412.04455) · **Citations:** 107

**Flags:** real robot ✓ (UR5 + Leap Hand), wrist cam ? (mentioned, role not verified), code ✓, base system improved: DoReMi / REFLECT (slow, reactive VLM question-answering detectors)

The VLM writes code that checks spatio-temporal constraints on tracked geometric elements in real time, both reactively and proactively, and triggers replanning (+28.7% success under disturbances). A fast, inspectable monitor that suits a primitive-based pipeline like SHRIMP.

### Phoenix: A Motion-based Self-Reflection Framework for Fine-grained Robotic Action Correction (2025) ⭐

**Venue:** CVPR 2025 · **Link:** [official](https://openaccess.thecvf.com/content/CVPR2025/html/Xia_Phoenix_A_Motion-based_Self-Reflection_Framework_for_Fine-grained_Robotic_Action_Correction_CVPR_2025_paper.html) (open access) · **arXiv:** [2504.14588](https://arxiv.org/abs/2504.14588) · **Citations:** 34

**Flags:** real robot ✓, wrist cam ?, code ✓, base system improved: MLLM reflection (REFLECT, AHA); Inner Monologue's "low-level policies can't read feedback"

MLLM reflection says what went wrong but not how to fix the motion. Phoenix turns reflection into a corrected motion instruction that a diffusion policy executes, and learns continually from the corrected rollouts.

### FailSafe: Reasoning and Recovery from Failures in Vision-Language-Action Models (2025) ⭐

**Venue:** IROS 2026 (accepted per the arXiv comment; IEEE Xplore record not yet found) · **Link:** official link not available yet; [project page](https://jimntu.github.io/FailSafe) · **arXiv:** [2510.01642](https://arxiv.org/abs/2510.01642) · **Citations:** 55

**Flags:** real robot ? (mainly simulation; real-world claims not verified), wrist cam none (single third-person view), code ?, base system improved: π0-FAST, OpenVLA, OpenVLA-OFT

VLA datasets contain only successes, and earlier failure datasets give text a VLA cannot act on. FailSafe generates failures with executable recovery actions in simulation and trains a VLM that watches a VLA and outputs recovery actions. Kept by two slices; real-robot evidence is thin.

### Diagnose, Correct, and Learn from Manipulation Failures via Visual Symbols (ViFailback) (2025) ⭐

**Venue:** CVPR 2026 · **Link:** [official](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_Diagnose_Correct_and_Learn_from_Manipulation_Failures_via_Visual_Symbols_CVPR_2026_paper.html) (open access) · **arXiv:** [2512.02787](https://arxiv.org/abs/2512.02787) · **Citations:** 34

**Flags:** real robot ✓ (ALOHA), wrist cam wrist+other (two wrist + head), code ?, base system improved: π0.5 (cannot learn from failures); AHA / RoboFAC (sim-built failure data does not transfer)

A VLM diagnoses failures and gives correction guidance as text and as symbols drawn on the image, which π0.5 uses; built on 5,202 real failure trajectories. A real-world-first failure loop on a modern VLA with wrist cameras.

### FPC-VLA: A Vision-Language-Action Framework with a Supervisor for Failure Prediction and Correction (2025) ⭐

**Venue:** Expert Systems with Applications 2026 (Elsevier journal) · **Link:** official link not resolved (Elsevier, login needed; DOI not retrieved); [OpenReview record](https://openreview.net/forum?id=nhiUnXHSRs) · **arXiv:** [2509.04018](https://arxiv.org/abs/2509.04018) · **Citations:** 34

**Flags:** real robot ✓ (several arms, per text scan), wrist cam ? (mentioned once), code ?, base system improved: — (end-to-end VLAs cannot anticipate failure)

A VLM supervisor predicts whether an action is viable before it fails and generates corrective strategies. Peer-reviewed, but outside the core robotics venues.

### From Reaction to Anticipation: Proactive Failure Recovery through Agentic Task Graph for Robotic Manipulation (AgentChord) (2026) ⭐

**Venue:** RSS 2026 · **Link:** [official](https://www.roboticsproceedings.org/rss22/p180.html) (open access) · **arXiv:** [2605.11951](https://arxiv.org/abs/2605.11951) · **Citations:** 19

**Flags:** real robot ✓ (dual-arm AgileX platform), wrist cam none (binocular RGB-D; "wrist" appears once in the text), code ✓ (github.com/DexForce/EmbodiChain), base system improved: stepwise detect–reason–recover loops (DoReMi, REFLECT, Code-as-Monitor)

Recovery branches are attached to the task graph before execution, so recovery is immediate instead of slow and reactive. It moves recovery planning ahead of execution, which matches a "preview, then run" pipeline. Strong uptake for 2026.

### FLARE: A Failure-Aware Framework for Autonomous Correction and Recovery in Visual-Language Robotic Manipulation (2026) ⭐

**Venue:** CVPR 2026 · **Link:** [official](https://openaccess.thecvf.com/content/CVPR2026/html/Zhao_FLARE_A_Failure-Aware_Framework_for_Autonomous_Correction_and_Recovery_in_CVPR_2026_paper.html) (open access) · **arXiv:** [2608.26645](https://arxiv.org/abs/2608.26645) · **Citations:** 22

**Flags:** real robot ✓ (Piper arm), wrist cam ? (mentioned once), code ?, base system improved: VLAs trained on failure-free demonstrations

"Retry" data (perturbation and bridging segments) and "Reset" give the VLA built-in recovery from missed grasps, drops and collisions. The planner slice set it aside as "VLA training, out of slice"; the failure slice kept it on the merits.

### Sentinel-VLA: A Metacognitive VLA Model with Active Status Monitoring for Dynamic Reasoning and Error Recovery (2026) ⭐

**Venue:** ICML 2026 · **Link:** [official](https://openreview.net/forum?id=nEpwtpRWSD) (open access) · **arXiv:** [2605.01191](https://arxiv.org/abs/2605.01191) · **Citations:** 14

**Flags:** real robot ✓ (Piper), wrist cam none, code ?, base system improved: always-reasoning VLAs (ThinkAct style) and never-reasoning VLAs

An internal sentinel triggers reasoning or recovery only when needed. Reconciled verdict: the VLA slice found no venue and discarded it, but the failure slice found the ICML 2026 OpenReview record, so it passes.

### AHA: A Vision-Language-Model for Detecting and Reasoning Over Failures in Robotic Manipulation (2024)

**Venue:** ICLR 2025 · **Link:** [official](https://openreview.net/forum?id=JVkdSi7Ekg) (open access) · **arXiv:** [2410.00371](https://arxiv.org/abs/2410.00371) · **Citations:** 249

**Flags:** real robot ? (evaluated on real failure data; downstream loops run in simulation), wrist cam none, code ?, base system improved: GPT-4o / prompt-only failure detectors

An open failure-reasoning VLM trained on simulation-perturbed demos (FailGen) that plugs into reward generation, TAMP and trajectory systems. The most-cited dedicated failure VLM; a component, not a full system.

### Unpacking Failure Modes of Generative Policies: Runtime Monitoring of Consistency and Progress (Sentinel) (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/agia25a.html) (open access) · **arXiv:** [2410.04640](https://arxiv.org/abs/2410.04640) · **Citations:** 142

**Flags:** real robot ✓, wrist cam none, code ?, base system improved: OOD detectors that miss progress failures

A temporal action-consistency statistic catches erratic failures, and a VLM catches lack of progress. Detection only, no recovery.

### AIC MLLM: Autonomous Interactive Correction MLLM for Robust Robotic Manipulation (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/xiong25a.html) (open access) · **arXiv:** [2406.11548](https://arxiv.org/abs/2406.11548) · **Citations:** 35

**Flags:** real robot ✓ (Franka), wrist cam none, code ?, base system improved: ManipLLM-style MLLMs that only correct high-level plans

The MLLM corrects SE(3) contact poses on articulated objects from earlier failed interactions. Correction at the pose level, below plan re-prompting.

### I Can Tell What I am Doing: Toward Real-World Natural Language Grounding of Robot Experiences (RONAR) (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/wang25g.html) (open access) · **arXiv:** [2411.12960](https://arxiv.org/abs/2411.12960) · **Citations:** 28

**Flags:** real robot ✓ (Stretch), wrist cam none, code ?, base system improved: REFLECT (tested on scripted or simulated data)

An LLM narrates real multimodal robot experience for behaviour announcement, failure analysis and human-assisted recovery. User-facing failure explanation that relates to SHRIMP's transparency goals.

### SAFE: Multitask Failure Detection for Vision-Language-Action Models (2025)

**Venue:** NeurIPS 2025 · **Link:** [official](https://proceedings.neurips.cc/paper_files/paper/2025/hash/392d0d05e2f514063e6ce6f8b370834c-Abstract-Conference.html) (open access) · **arXiv:** [2506.09937](https://arxiv.org/abs/2506.09937) · **Citations:** 144

**Flags:** real robot ✓ (plus LIBERO / SimplerEnv), wrist cam none, code ?, base system improved: per-task failure detectors (applied to OpenVLA, π0, π0-FAST)

A detector on VLA internal features, timed by conformal prediction, flags failures so the robot can stop, back off or ask for help. The main runtime monitor for VLAs; detection only.

### RoboMonkey: Scaling Test-Time Sampling and Verification for Vision-Language-Action Models (2025)

**Venue:** CoRL 2025 · **Link:** [official](https://proceedings.mlr.press/v305/kwok25a.html) (open access) · **arXiv:** [2506.17811](https://arxiv.org/abs/2506.17811) · **Citations:** 96

**Flags:** real robot ✓ (WidowX; plus simulation), wrist cam ? (verifier prompt mentions a wrist camera; setup not verified), code ?, base system improved: OpenVLA

Samples many actions and lets a VLM verifier pick the best each step (+25% absolute out of distribution), without retraining the base VLA.

### A Unified Framework for Real-Time Failure Handling in Robotics Using Vision-Language Models, Reactive Planner and Behavior Trees (2025)

**Venue:** IEEE CASE 2025 · **Link:** [official](https://doi.org/10.1109/CASE58245.2025.11164021) (login needed) · **arXiv:** [2503.15202](https://arxiv.org/abs/2503.15202) · **Citations:** 13

**Flags:** real robot ✓ (ABB YuMi; plus simulation), wrist cam none, code ?, base system improved: predefined recovery strategies

VLM checks before execution plus behaviour-tree repair during execution, using a scene graph. A loop that fits a primitive-based executor.

### Self-Refining Vision Language Model for Robotic Failure Detection and Reasoning (ARMOR) (2026)

**Venue:** ICLR 2026 · **Link:** [official](https://openreview.net/forum?id=jr9hGWQioP) (open access) · **arXiv:** [2602.12405](https://arxiv.org/abs/2602.12405) · **Citations:** 12

**Flags:** real robot ? (real-robot data, not a closed-loop deployment), wrist cam ?, code ?, base system improved: AHA

A multi-round self-refining failure reasoner trained from mixed supervision; a newer drop-in critic.

### CAPE: Corrective Actions from Precondition Errors using Large Language Models (2022)

**Venue:** ICRA 2024 · **Link:** [official](https://doi.org/10.1109/ICRA57147.2024.10611376) (login needed) · **arXiv:** [2211.09935](https://arxiv.org/abs/2211.09935) · **Citations:** 67

**Flags:** real robot ✓ (Spot with arm; plus VirtualHome), wrist cam none, code ?, base system improved: SayCan (retries without fixing the cause)

Precondition-error messages make the LLM write corrective actions; plan correctness rises from 28.89% to 49.63% in VirtualHome.

### Vision-Language Models as Success Detectors (2023)

**Venue:** CoLLAs 2023 · **Link:** [official](https://proceedings.mlr.press/v232/du23b.html) (open access) · **arXiv:** [2303.07280](https://arxiv.org/abs/2303.07280) · **Citations:** 199

**Flags:** real robot ? (offline on real manipulation videos), wrist cam none, code ?, base system improved: bespoke success/reward models

Success detection as visual question answering with a fine-tuned Flamingo. A building block for the "success detector" box, not a closed loop.

### Semantic Anomaly Detection with Large Language Models (2023)

**Venue:** Autonomous Robots 2023 · **Link:** [official](https://doi.org/10.1007/s10514-023-10132-6) (login needed; access not checked) · **arXiv:** [2305.11307](https://arxiv.org/abs/2305.11307) · **Citations:** 134

**Flags:** real robot ? (manipulation experiment appears to be simulated), wrist cam none, code ?, base system improved: component-level monitors

An early LLM runtime monitor for reasoning-level anomalies, tested on driving and on one manipulation task.

### Robot Failure Recovery Using Vision-Language Models With Optimized Prompts (2024)

**Venue:** ACC 2025 · **Link:** [official](https://doi.org/10.23919/ACC63710.2025.11107751) (login needed) · **arXiv:** [2409.03966](https://arxiv.org/abs/2409.03966) · **Citations:** 37

**Flags:** real robot ? (likely simulation), wrist cam none, code ?, base system improved: hand-enumerated recovery policies

A VLM recovery loop driven by optimised prompts and a structured situation description. Moderate contribution.

### AutoEval: Autonomous Evaluation of Generalist Robot Manipulation Policies in the Real World (2025)

**Venue:** CoRL 2025 · **Link:** [official](https://proceedings.mlr.press/v305/zhou25a.html) (open access) · **arXiv:** [2503.24278](https://arxiv.org/abs/2503.24278) · **Citations:** 82

**Flags:** real robot ✓ (WidowX / Bridge), wrist cam none, code ?, base system improved: — (real-world evaluation needs human time)

Learned success classifiers and reset policies run real-world evaluation around the clock. Infrastructure for evaluating, not correcting, a policy.

### Hide-and-Seek in Trajectories: Discovering Failure Signals for VLA Runtime Monitoring (2026)

**Venue:** NeurIPS 2026 (per arXiv comment) · **Link:** [official](https://neurips.cc/virtual/2026/poster/150396) (virtual poster page, open access) · **arXiv:** [2605.30834](https://arxiv.org/abs/2605.30834) · **Citations:** 21

**Flags:** real robot ? (likely xArm, from text scan), wrist cam none, code ?, base system improved: SAFE-style detectors (trajectory-level labels)

Finds per-timestep failure signals in VLA trajectories, reported faster and more accurate than a VLM monitor. Detection only.

### From Passive Observer to Active Critic: Reinforcement Learning Elicits Process Reasoning for Robotic Manipulation (PRIMO R1) (2026)

**Venue:** ECCV 2026 (accepted per arXiv comment; proceedings link not available) · **Link:** official link not available yet · **arXiv:** [2603.15600](https://arxiv.org/abs/2603.15600) · **Citations:** 10

**Flags:** real robot ? (real AgiBot data + simulation), wrist cam none, code ?, base system improved: SFT video MLLMs that only describe

An RL-trained video MLLM estimates task progress and judges failures, usable as a progress monitor.

## 3(d) Simulation-in-the-loop, digital twins, world models and sim-to-real

### SIMPACT: Simulation-Enabled Action Planning using Vision-Language Models (2025) ⭐

**Venue:** CVPR 2026 · **Link:** [official](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_SIMPACT_Simulation-Enabled_Action_Planning_using_Vision-Language_Models_CVPR_2026_paper.html) (open access) · **arXiv:** [2512.05955](https://arxiv.org/abs/2512.05955) · **Citations:** 18

**Flags:** real robot ✓ (Franka FR3, 7 tasks), wrist cam none (single calibrated D435i), code ? (project page simpact-bot.github.io), base system improved: Prompting with the Future (extends it); names π0.5, VoxPoser and MOKA as lacking physical dynamics

**The closest peer-reviewed match to your full pipeline.** Gemini 2.5 Pro proposes a primitive plan, a MuJoCo/MPM twin built from one RGB-D image rolls it out, the VLM refines it (up to 3 rounds), and the accepted plan runs on a real Franka: 40–90% success vs 0–20% for baselines, with 89% sim/real outcome agreement. Its stated limits (single-view reconstruction, VLM-guessed physics, open-loop execution after preview) are SHRIMP's open issues too. No human editor in the loop.

### Prompting with the Future: Open-World Model Predictive Control with Interactive Digital Twins (2025) ⭐

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p145.html) (open access) · **arXiv:** [2506.13761](https://arxiv.org/abs/2506.13761) · **Citations:** 18

**Flags:** real robot ✓ (Franka, AgileX Piper; 8 tasks), wrist cam none (scene scanned with a phone; a wrist RealSense is used only for the MOKA baseline), code ? (project page), base system improved: — (VLM controllers cannot foresee action outcomes)

A twin reconstructed from a handheld scan simulates candidate motions, and the VLM picks the best rendered future in a receding-horizon loop. The canonical related work for SHRIMP's preview stage and the base SIMPACT extends. Reconciled: the human-in-the-loop slice discarded it for "no human role", but two slices kept it on the merits.

### Trust the PRoC3S: Solving Long-Horizon Robotics Problems with LLMs and Constraint Satisfaction (2024) ⭐

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/curtis25a.html) (open access) · **arXiv:** [2406.05572](https://arxiv.org/abs/2406.05572) · **Citations:** 50

**Flags:** real robot ✓, wrist cam none, code ✓ (github.com/Learning-and-Intelligent-Systems/proc3s), base system improved: Code as Policies, VoxPoser

Generated plans can violate kinematic and collision constraints the LLM cannot see. The LLM writes parameterised programs, each is validated by constraint-checked sampling in simulation, and failure reasons go back to the LLM before the real robot runs. The clearest "LLM → sim check → real" loop in the planner slice.

### LLM3: Large Language Model-based Task and Motion Planning with Motion Failure Reasoning (2024) ⭐

**Venue:** IROS 2024 · **Link:** [official](https://doi.org/10.1109/IROS58592.2024.10801328) (login needed) · **arXiv:** [2403.11552](https://arxiv.org/abs/2403.11552) · **Citations:** 144

**Flags:** real robot ✓ (Franka; the sim slice notes only qualitative physical experiments), wrist cam none, code ✓ (github.com/AssassinWS/LLM-TAMP), base system improved: prior LLM-TAMP methods (no motion-failure feedback)

The LLM proposes symbolic actions and continuous parameters, a motion planner checks feasibility in simulation, and collision or reachability failures return as text so the LLM can repair the plan. Kept by three slices; it complements SHRIMP's rule-based repair step.

### Local Policies Enable Zero-shot Long-horizon Manipulation (ManipGen) (2024) ⭐

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11128407) (login needed) · **arXiv:** [2410.22332](https://arxiv.org/abs/2410.22332) · **Citations:** 44

**Flags:** real robot ✓ (Franka; 50 real tasks up to 8 stages), wrist cam wrist+other (wrist D405 depth for the local policies; external images for the VLM, pose estimation and motion planning), code ? (released per the wrist slice's recollection), base system improved: Plan-Seq-Learn (seed)

**The best wrist-camera match.** It takes Plan-Seq-Learn (same author group) from per-task, simulation-only RL to zero-shot real deployment: GPT-4o decomposes the task, sim-trained wrist-depth local policies are distilled, and they transfer to the real robot. It beats SayCan, OpenVLA, LLMTrajGen and VoxPoser by 36/76/62/60% over 50 real tasks. → see also (e).

### Language to Rewards for Robotic Skill Synthesis (2023)

**Venue:** CoRL 2023 · **Link:** [official](https://proceedings.mlr.press/v229/yu23a.html) (open access) · **arXiv:** [2306.08647](https://arxiv.org/abs/2306.08647) · **Citations:** 493

**Flags:** real robot ✓ (real arm per the planner and sim slices; **the HITL slice reports the arm results as simulation-only and the real robot as a quadruped — verify**), wrist cam none, code ? (project page), base system improved: SayCan / Code as Policies primitive libraries

The LLM writes reward parameters for MuJoCo MPC, which synthesises the motion, and the user corrects the result in language over several turns. A human-corrected "LLM → sim optimiser → real" loop that mirrors your pipeline. → see also (f).

### Scaling Up and Distilling Down: Language-Guided Robot Skill Acquisition (2023) (seed, already in your notes)

**Venue:** CoRL 2023 · **Link:** [official](https://proceedings.mlr.press/v229/) (open access, volume page) · **arXiv:** [2307.14535](https://arxiv.org/abs/2307.14535) · **Citations:** 278

**Flags:** real robot ✓ (1 real task, 76% zero-shot), wrist cam none, code ?, base system improved: —

Venue verified as CoRL 2023. An LLM plans and writes success checks in simulation with verify-and-retry, and a distilled diffusion policy runs on the real robot. Base system for Manipulate-Anything and GenSim2-style data engines.

### Text2Motion: From Natural Language Instructions to Feasible Plans (2023)

**Venue:** Autonomous Robots 2023 · **Link:** [official](https://doi.org/10.1007/s10514-023-10131-7) (open access per the HITL slice; the planner slice marks it login needed) · **arXiv:** [2303.12153](https://arxiv.org/abs/2303.12153) · **Citations:** 451

**Flags:** real robot ✓ (limited: a Franka demonstration in the appendix; main results in simulation), wrist cam none (Kinect V2), code ?, base system improved: SayCan

SayCan's greedy scoring ignores geometric dependencies across steps. Text2Motion checks the whole plan with learned dynamics and Q-functions before execution, falling back to greedy search. The earliest "verify the plan in a model before the real robot" paper.

### Vision-Language Model Predictive Control for Robotic Manipulation (VLMPC) (2024)

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/p106.html) (open access) · **arXiv:** [2407.09829](https://arxiv.org/abs/2407.09829) · **Citations:** 65

**Flags:** real robot ✓, wrist cam none, code ✓ (github.com/PPjmchen/VLMPC), base system improved: — (VLM planners act without foresight)

A video-prediction model "imagines" futures for candidate action sequences and the VLM scores them in a receding-horizon loop. A learned-model analogue of your simulation stage.

### From Foresight to Forethought: VLM-In-the-Loop Policy Steering via Latent Alignment (FOREWARN) (2025)

**Venue:** RSS 2025 · **Link:** [official](https://www.roboticsproceedings.org/rss21/p076.html) (open access) · **arXiv:** [2502.01828](https://arxiv.org/abs/2502.01828) · **Citations:** 98

**Flags:** real robot ✓ (Franka), wrist cam wrist+other (wrist + third-person RGB), code ? (project page), base system improved: — (VLMs cannot judge low-level actions; generative policies fail at deployment)

A latent world model predicts each candidate plan's outcome and a VLM aligned to that latent space picks the one matching the instruction. Verification before execution, with a wrist camera. → see also (c), (e).

### GenSim2: Scaling Robot Data Generation with Multi-modal and Reasoning LLMs (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/) (open access, volume page) · **arXiv:** [2410.03645](https://arxiv.org/abs/2410.03645) · **Citations:** 88

**Flags:** real robot ✓ (zero-shot sim-to-real; co-training +20%), wrist cam ?, code ?, base system improved: GenSim

Multimodal and reasoning LLMs generate complex and articulated simulation tasks and planners, then policies transfer to the real robot. An explicit LLM → Sim → Real chain that names its predecessor.

### Automated Creation of Digital Cousins for Robust Policy Learning (ACDC) (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/) (open access, volume page) · **arXiv:** [2410.07408](https://arxiv.org/abs/2410.07408) · **Citations:** 164

**Flags:** real robot ✓ (zero-shot sim-to-real), wrist cam ?, code ?, base system improved: — (exact digital twins are costly and policies overfit to them)

Foundation models match assets to a real image to build "digital cousins" that keep affordances without exact replication. Directly relevant to building SHRIMP's twin from perception, and evidence that a twin need not be exact.

### Blox-Net: Generative Design-for-Robot-Assembly using VLM Supervision, Physics Simulation, and a Robot with Reset (2024)

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11127489) (login needed) · **arXiv:** [2409.17126](https://arxiv.org/abs/2409.17126) · **Citations:** 24

**Flags:** real robot ✓ (10 consecutive real assemblies, near-perfect), wrist cam none, code ?, base system improved: — (new problem: language → physically assemblable design)

A VLM designs and judges, a physics simulator checks stability and triggers perturbation-based redesign, and the robot assembles the result with no human intervention. Its redesign step mirrors SHRIMP's rule-based repair.

### GraspVLA: a Grasping Foundation Model Pre-trained on Billion-scale Synthetic Action Data (2025)

**Venue:** CoRL 2025 (confirmed by the VLA slice on PMLR; the sim slice could not confirm it) · **Link:** [official](https://proceedings.mlr.press/v305/deng25a.html) (open access) · **arXiv:** [2505.03233](https://arxiv.org/abs/2505.03233) · **Citations:** 170

**Flags:** real robot ✓ (zero-shot), wrist cam ?, code ?, base system improved: — (real-robot data is costly)

A VLA pretrained only on synthetic simulation action data, co-trained with internet grounding, grasps zero-shot in the real world. The clearest published VLA instance of Simulation → Real. → see also (b).

### SimpleVLA-RL: Scaling VLA Training via Reinforcement Learning (2025)

**Venue:** ICLR 2026 (per Semantic Scholar) · **Link:** [official](https://openreview.net/forum?id=TQhSodCM4r) (open access) · **arXiv:** [2509.09674](https://arxiv.org/abs/2509.09674) · **Citations:** 226

**Flags:** real robot ✓ ("surpasses SFT in real-world tasks" per the sim slice; the VLA slice did not re-verify), wrist cam ?, code ✓ (GitHub), base system improved: OpenVLA-OFT

Outcome-reward RL in LIBERO and RoboTwin fixes SFT data scarcity and beats π0 on RoboTwin. The leading VLA → Sim (RL) → Real example. → see also (b).

### CoRAL: Contact-Rich Adaptive LLM-based Control for Robotic Manipulation (2026)

**Venue:** RSS 2026 · **Link:** [official](https://www.roboticsproceedings.org/rss22/p054.html) (open access) · **arXiv:** [2605.02600](https://arxiv.org/abs/2605.02600) · **Citations:** 5

**Flags:** real robot ✓ (Franka Panda), wrist cam none, code ? (project page), base system improved: Language to Rewards lineage (LLM as direct controller lacks physical grounding)

The LLM designs cost functions for an MPPI sampling planner and adapts them from feedback, rather than controlling directly. A 2026 contact-rich extension of the "LLM writes the objective" pattern.

### GenSim: Generating Robotic Simulation Tasks via Large Language Models (2023)

**Venue:** ICLR 2024 · **Link:** official link not resolved (ICLR 2024, OpenReview, open access) · **arXiv:** [2310.01361](https://arxiv.org/abs/2310.01361) · **Citations:** 204

**Flags:** real robot ✓ (minimal sim-to-real adaptation), wrist cam none (top-down), code ?, base system improved: CLIPort / Ravens (seed)

GPT-4 writes simulation tasks that generate CLIPort-style multitask data; real-world transfer to unseen long-horizon tasks improves 25%. The foundational "LLM writes sim tasks" paper, built on seed CLIPort.

### Video Language Planning (2023)

**Venue:** ICLR 2024 · **Link:** official link not resolved (ICLR 2024, OpenReview, open access) · **arXiv:** [2310.10625](https://arxiv.org/abs/2310.10625) · **Citations:** 232

**Flags:** real robot ✓ (3 platforms), wrist cam ?, code ?, base system improved: —

A text-to-video world model previews VLM-proposed plans in a tree search before a goal-conditioned policy executes them. The canonical "simulate before act" with a learned simulator.

### UniSim: Learning Interactive Real-World Simulators (2023)

**Venue:** ICLR 2024 · **Link:** official link not resolved (ICLR 2024, OpenReview, open access) · **arXiv:** [2310.06114](https://arxiv.org/abs/2310.06114) · **Citations:** 652

**Flags:** real robot ? (zero-shot real deployment claimed, not re-verified), wrist cam none, code ?, base system improved: —

A learned universal simulator of real interaction used to train policies "purely in simulation". Context for any world-model preview stage.

### Text2Reward: Reward Shaping with Language Models for Reinforcement Learning (2023)

**Venue:** ICLR 2024 · **Link:** official link not resolved (ICLR 2024, OpenReview, open access) · **arXiv:** [2309.11489](https://arxiv.org/abs/2309.11489) · **Citations:** 256

**Flags:** real robot ✓ (sim-trained policies deployed), wrist cam none, code ?, base system improved: expert-written reward code

The LLM writes dense reward code, RL trains in simulation, policies deploy on the real robot, and human feedback refines the reward.

### DrEureka: Language Model Guided Sim-To-Real Transfer (2024)

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/) (open access, volume page) · **arXiv:** [2406.01967](https://arxiv.org/abs/2406.01967) · **Citations:** 159

**Flags:** real robot ✓ (quadruped + dexterous in-hand cube; not an arm gripper), wrist cam none, code ✓, base system improved: Eureka

Fixes Eureka's simulation-only scope by having the LLM write both the reward and domain-randomisation parameters. The mixed embodiment lowers its fit for arm systems.

### Reconciling Reality through Simulation: A Real-to-Sim-to-Real Approach for Robust Manipulation (RialTo) (2024)

**Venue:** RSS 2024 (per Semantic Scholar) · **Link:** [official](https://www.roboticsproceedings.org/rss20/) (open access, volume page) · **arXiv:** [2403.03949](https://arxiv.org/abs/2403.03949) · **Citations:** 272

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: — (brittle imitation policies; unsafe real RL)

A digital twin built from a real scan is used for RL fine-tuning of an imitation policy. No language stage, but the reference design for "twin from real scene → train/verify → real".

### TRANSIC: Sim-to-Real Policy Transfer by Learning from Online Correction (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/) (open access, volume page) · **arXiv:** [2405.10315](https://arxiv.org/abs/2405.10315) · **Citations:** 113

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: — (sim-to-real gap in contact-rich assembly)

Humans intervene online on a sim-trained policy and a residual policy learns from the corrections. The strongest human correction loop layered on sim-to-real; the failure slice set it aside only because the corrections carry no language.

### Articulate-Anything: Automatic Modeling of Articulated Objects via a Vision-Language Foundation Model (2024)

**Venue:** ICLR 2025 · **Link:** official link not resolved (ICLR 2025, OpenReview, open access) · **arXiv:** [2410.13882](https://arxiv.org/abs/2410.13882) · **Citations:** 147

**Flags:** real robot ✓ (policies transferred to a real robot), wrist cam ?, code ✓, base system improved: — (manual articulated-asset creation)

A VLM actor-critic builds articulated assets for simulation, filling a gap in perception-to-twin pipelines (SHRIMP twins only rigid YOLO-detected objects).

### RoboPoint: A Vision-Language Model for Spatial Affordance Prediction for Robotics (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/yuan25c.html) (open access) · **arXiv:** [2406.10721](https://arxiv.org/abs/2406.10721) · **Citations:** 374

**Flags:** real robot ?, wrist cam ?, code ?, base system improved: —

A VLM trained on procedurally generated simulation data to point at spatial affordances. Passes venue and citations; the sim slice held it back only because simulation is a training-data stage, not a run-time stage.

### ReBot: Scaling Robot Learning with Real-to-Sim-to-Real Robotic Video Synthesis (2025)

**Venue:** IROS 2025 · **Link:** [official](https://doi.org/10.1109/IROS60139.2025.11246305) (login needed) · **arXiv:** [2503.14526](https://arxiv.org/abs/2503.14526) · **Citations:** 42

**Flags:** real robot ✓ (Franka), wrist cam ?, code ?, base system improved: Octo (+17%), OpenVLA (+20%)

Replays real robot videos in simulation and composites them to create VLA fine-tuning data, with measured real-robot gains on named base VLAs.

### Real-is-Sim: Bridging the Sim-to-Real Gap with a Dynamic Digital Twin (2025)

**Venue:** ICRA 2026 (per Semantic Scholar DOI) · **Link:** [official](https://doi.org/10.1109/ICRA57385.2026.11697400) (login needed) · **arXiv:** [2504.03597](https://arxiv.org/abs/2504.03597) · **Citations:** 22

**Flags:** real robot ✓ (PushT), wrist cam wrist+other (compares rendered static and robot-mounted views), code ?, base system improved: — (real-only BC cannot be safely tested before deployment)

A twin synchronised to the real robot at 60 Hz mediates every action, so preview equals execution. An architectural analogue of SHRIMP, without an LLM.

### Inference-Time Enhancement of Generative Robot Policies via Predictive World Modeling (GPC) (2025)

**Venue:** IEEE RA-L 2026 · **Link:** [official](https://doi.org/10.1109/LRA.2026.3673995) (login needed) · **arXiv:** [2502.00622](https://arxiv.org/abs/2502.00622) · **Citations:** 47

**Flags:** real robot ✓ (plus simulation), wrist cam ?, code ?, base system improved: frozen diffusion policies with no lookahead

An action-conditioned world model previews the policy's candidate actions and the best one is executed. The same verify-then-execute structure as SHRIMP, at the action level.

### Ctrl-World: A Controllable Generative World Model for Robot Manipulation (2025)

**Venue:** ICLR 2026 (per Semantic Scholar) · **Link:** official link not resolved (ICLR 2026, OpenReview, open access) · **arXiv:** [2510.10125](https://arxiv.org/abs/2510.10125) · **Citations:** 249

**Flags:** real robot ? (implied by abstract, not re-verified), wrist cam ? (DROID setups include a wrist camera), code ?, base system improved: π0.5 (evaluated and improved)

A world model "imagines" π0.5 rollouts for evaluation, and fine-tuning on imagined successes raises success by 44.7%. The leading 2025 example of a world model serving as a VLA's simulator.

## 3(e) Wrist-camera systems

Two of the strongest wrist-camera matches sit in other groups: **ManipGen** (d) and **COME-robot** (a). Hi Robot (b), DexGraspVLA (b), FOREWARN (d), ViFailback (c), YAY Robot (f) and PIVOT (a) also use wrist cameras alongside other views.

### Robot Utility Models: General Policies for Zero-Shot Deployment in New Environments (RUM) (2024) ⭐

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11127857) (login needed) · **arXiv:** [2409.05865](https://arxiv.org/abs/2409.05865) · **Citations:** 68

**Flags:** real robot ✓ (Hello Stretch, xArm, Franka), wrist cam wrist-only for the policy (iPhone or D405 on the wrist; the GPT-4o verifier may use the head camera on some tasks), code ✓ (robotutilitymodels.com), base system improved: Dobb-E (On Bringing Robots Home)

Dobb-E needed fine-tuning in each home; RUM deploys zero-shot. A wrist-only policy is wrapped in a GPT-4o verifier that judges success from frames and triggers automatic reset and retry, a concrete correction loop. No simulation and no LLM planning.

### Contact-Anchored Policies: Contact Conditioning Creates Strong Robot Utility Models (CAP) (2026) ⭐

**Venue:** RSS 2026 · **Link:** [official](https://www.roboticsproceedings.org/rss22/p141.html) (open access; page number inferred from the index, check) · **arXiv:** [2602.09017](https://arxiv.org/abs/2602.09017) · **Citations:** 10

**Flags:** real robot ✓ (multiple embodiments), wrist cam wrist (RUM/"Stick" lineage; exact configuration not verified), code ?, base system improved: RUM; language-conditioned VLAs ("language is often too abstract")

A VLM generates contact-point anchors in place of language conditioning, EgoGym real-to-sim iteration finds failure modes before deployment, and a GPT-4o verifier retries on failure. It covers all four pipeline stages plus a correction loop around a wrist-camera skill library, and beats large VLAs zero-shot by 56% with 23 h of data.

### RDT2: Exploring the Scaling Limit of UMI Data Towards Zero-Shot Cross-Embodiment Generalization (2026)

**Venue:** ICML 2026 (poster) · **Link:** [official](https://icml.cc/virtual/2026/poster/65782) (virtual poster page, open access; PMLR page not resolved) · **arXiv:** [2602.03310](https://arxiv.org/abs/2602.03310) · **Citations:** 57

**Flags:** real robot ✓ (bimanual UR5e, Franka FR3), wrist cam wrist-only training data (UMI-style); deployment camera placement not verified, code ✓ (thu-ml/RDT2), base system improved: UMI (did not scale to a language-conditioned foundation model)

A 7B Qwen2.5-VL VLA trained on more than 10k hours of handheld UMI data deploys zero-shot on unseen embodiments. The most direct wrist-camera-data VLA at a top venue, but it has no simulation or correction stage.

### YUBI: Yielding Universal Bidigital Interface for Bimanual Dexterous Manipulation at Scale (2026)

**Venue:** CoRL 2026 (accepted per arXiv comment; proceedings not yet published) · **Link:** official link not available yet · **arXiv:** [2606.10244](https://arxiv.org/abs/2606.10244) · **Citations:** 21

**Flags:** real robot ✓, wrist cam wrist-only (per a search snippet: "takes wrist RGB images and a language instruction"; verify in the full text), code ?, base system improved: UMI (bulky pistol grip); uses π0.5 (seed) as the policy

A finger-aligned handheld gripper and an 8,434-hour dataset train a wrist-RGB π0.5 policy that transfers across bimanual robots. Possibly the first wrist-only language VLA at a main venue; both the venue and the wrist-only claim need confirmation.

### Language Embedded Radiance Fields for Zero-Shot Task-Oriented Grasping (LERF-TOGO) (2023)

**Venue:** CoRL 2023 · **Link:** [official](https://proceedings.mlr.press/v229/rashid23a.html) (open access) · **arXiv:** [2309.07970](https://arxiv.org/abs/2309.07970) · **Citations:** 162

**Flags:** real robot ✓ (UR5), wrist cam wrist-only (wrist camera scans on a hemispherical path), code ?, base system improved: LERF (no objectness)

A language field built from wrist-camera scans grasps the object part named in a natural-language query. Wrist-only and language-driven, but the wrist camera is a scanner and the grasp is open-loop.

### Distilled Feature Fields Enable Few-Shot Language-Guided Manipulation (F3RM) (2023)

**Venue:** CoRL 2023 · **Link:** [official](https://proceedings.mlr.press/v229/shen23a.html) (open access) · **arXiv:** [2308.07931](https://arxiv.org/abs/2308.07931) · **Citations:** 193

**Flags:** real robot ✓, wrist cam ? (scans with "an RGB camera mounted on a selfie stick"; robot mounting not confirmed), code ?, base system improved: — (2D foundation features vs 3D geometry gap)

CLIP feature fields support few-shot 6-DoF grasping of language-designated novel objects. Downgrade it if the camera turns out not to be robot-mounted.

### GraspSplats: Efficient Manipulation with 3D Feature Splatting (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/ji25a.html) (open access) · **arXiv:** [2409.02084](https://arxiv.org/abs/2409.02084) · **Citations:** 69

**Flags:** real robot ✓ (Franka), wrist cam wrist+other (in-wrist RGB-D scan + calibrated third-person camera), code ?, base system improved: F3RM, LERF-TOGO (slow NeRFs, static scenes)

Builds a language-queryable 3D Gaussian representation in under 60 s and tracks dynamic and articulated objects. A direct successor that fixes named limits of two papers above.

### ActiveVLA: Injecting Active Perception into Vision-Language-Action Models for Precise 3D Robotic Manipulation (2026)

**Venue:** CVPR 2026 · **Link:** official link not resolved (CVF Open Access, CVPR 2026) · **arXiv:** [2601.08325](https://arxiv.org/abs/2601.08325) · **Citations:** 42

**Flags:** real robot ✓, wrist cam wrist+other (eye-in-hand RGB-D + 2 static cameras on Franka; eye-to-hand on Kinova), code ?, base system improved: VLAs that "rely on static, wrist-mounted cameras"

Adds coarse-to-fine active viewpoint and zoom selection. An important counterpoint: it names the fixed wrist camera itself as a VLA limitation.

### Diffusion Meets DAgger: Supercharging Eye-in-hand Imitation Learning (2024)

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/p048.html) (open access) · **arXiv:** [2402.17768](https://arxiv.org/abs/2402.17768) · **Citations:** 54

**Flags:** real robot ✓ (Franka FR3 + wrist GoPro), wrist cam wrist-only, code ?, base system improved: eye-in-hand behaviour cloning (compounding errors)

Diffusion-synthesised off-distribution wrist views give DAgger-style recovery data without extra human effort (pushing 80% vs 20% with 8 demos). A cheap alternative to RACER-style recovery data, but no language stage.

### What's the Move? Hybrid Imitation Learning via Salient Points (SPHINX) (2024)

**Venue:** ICLR 2025 · **Link:** [official](https://iclr.cc/virtual/2025/poster/28225) (virtual poster page, open access) · **arXiv:** [2412.05426](https://arxiv.org/abs/2412.05426) · **Citations:** 17

**Flags:** real robot ✓ (440 real trials), wrist cam wrist+other (point cloud for waypoints, wrist images for dense control), code ?, base system improved: HYDRA

A learned version of the PSL/ManipGen "global reach, then local wrist policy" split (86.7% success, +41.1% over the next baseline). No language stage.

### Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots (UMI) (2024)

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/p045.html) (open access) · **arXiv:** [2402.10329](https://arxiv.org/abs/2402.10329) · **Citations:** 902

**Flags:** real robot ✓, wrist cam wrist-only (fisheye GoPro with side mirrors), code ✓, base system improved: — (teleoperation data is costly and robot-locked)

The reference wrist-only data interface. It anchors the UMI family (FastUMI, DexUMI, MV-UMI, UMI-on-Legs, UMI-on-Air, RDT2, YUBI). No language stage.

### Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning (HIL-SERL) (2024)

**Venue:** Science Robotics 2025 · **Link:** [official](https://doi.org/10.1126/scirobotics.ads5033) (login needed) · **arXiv:** [2410.21845](https://arxiv.org/abs/2410.21845) · **Citations:** 310 (arXiv record; the journal record shows 80)

**Flags:** real robot ✓, wrist cam wrist+other, code ✓ (hil-serl.github.io), base system improved: SERL

Human corrections during real-world RL give 2× success and near-perfect results after 1–2.5 h of training. Reconciled: the failure slice set it aside for having no language, the wrist slice kept it; it can serve as the learned-skill layer under an LLM planner.

### Wrist-camera building blocks (components, no language stage)

These passed the venue and citation filters and were kept by the wrist-camera slice as components. They have no LLM/VLM stage, so they are listed compactly rather than as main entries. "(mem)" marks details the slice took from memory without re-reading.

| Title | Year | Venue · official link | arXiv | Cites | Camera | Why kept / base improved |
|---|---|---|---|---|---|---|
| UMI-on-Legs | 2024 | CoRL 2024 · [PMLR](https://proceedings.mlr.press/v270/ha25a.html) (OA) | [2407.10353](https://arxiv.org/abs/2407.10353) | 173 | wrist-only (mem) | UMI → mobile; sim-trained whole-body controller under a wrist policy |
| DexUMI | 2025 | CoRL 2025 · [PMLR](https://proceedings.mlr.press/v305/xu25b.html) (OA) | [2505.21864](https://arxiv.org/abs/2505.21864) | 201 | wrist-only (mem) | UMI → dexterous hands |
| FastUMI | 2024 | CoRL 2025 · [PMLR](https://proceedings.mlr.press/v305/zhaxizhuoma25a.html) (OA) | [2409.19499](https://arxiv.org/abs/2409.19499) | 103 | wrist-only (mem) | Fixes UMI's fragile SLAM and hardware coupling |
| MV-UMI | 2025 | IEEE Access 2026 · [IEEE](https://doi.org/10.1109/ACCESS.2026.3709982) (gold OA) | [2509.18757](https://arxiv.org/abs/2509.18757) | 20 | wrist+third-person | Names wrist-only lack of scene context as UMI's limit |
| Data Scaling Laws in Imitation Learning | 2024 | ICLR 2025 · OpenReview (link not resolved) | [2410.18647](https://arxiv.org/abs/2410.18647) | 260 | wrist-only (UMI, mem) | How much wrist-only data zero-shot generalisation needs (study) |
| Adaptive Compliance Policy | 2024 | ICRA 2025 · [IEEE](https://doi.org/10.1109/ICRA55743.2025.11128452) (login) | [2410.09309](https://arxiv.org/abs/2410.09309) | 133 | wrist cam + wrist F/T (mem) | Adds compliance to vision-only UMI policies |
| ManiWAV | 2024 | CoRL 2024 · [PMLR](https://proceedings.mlr.press/v270/liu25c.html) (OA) | [2406.19464](https://arxiv.org/abs/2406.19464) | 86 | wrist-only + contact mic (mem) | Adds audio to the UMI wrist view |
| UMI-on-Air | 2025 | ICRA 2026 · IEEE (DOI not resolved, login) | [2510.02614](https://arxiv.org/abs/2510.02614) | 34 | wrist-only | Controller-feasibility guidance fixes UMI policies on constrained embodiments |
| HYDRA | 2023 | CoRL 2023 · [PMLR](https://proceedings.mlr.press/v229/belkhale23a.html) (OA) | [2306.17237](https://arxiv.org/abs/2306.17237) | 109 | wrist+third-person (mem) | Predecessor of SPHINX |
| Look Closer | 2022 | RA-L 2022 · [IEEE](https://doi.org/10.1109/LRA.2022.3144512) (login) | [2201.07779](https://arxiv.org/abs/2201.07779) | 111 | wrist+third-person | Evidence for fusing ego and third-person views, with sim-to-real (mem) |
| Vision-Based Manipulators Need to Also See from Their Hands | 2022 | ICLR 2022 · OpenReview (link not resolved) | [2203.12677](https://arxiv.org/abs/2203.12677) | 82 | wrist vs third-person | Canonical study that hand-centric views generalise better (mostly sim, mem) |
| ALOHA / ACT | 2023 | RSS 2023 · [RSS](https://www.roboticsproceedings.org/rss19/p016.html) (OA) | [2304.13705](https://arxiv.org/abs/2304.13705) | 3122 | wrist+other (mem) | Wrist-heavy low-level policy used by later VLAs |
| Mobile ALOHA | 2024 | CoRL 2024 · [PMLR](https://proceedings.mlr.press/v270/fu25b.html) (OA) | [2401.02117](https://arxiv.org/abs/2401.02117) | 852 | wrist+front (mem) | ALOHA → mobile whole-body teleoperation |
| Diffusion Policy | 2023 | RSS 2023 · [RSS](https://www.roboticsproceedings.org/rss19/p026.html) (OA); IJRR 2024 [SAGE](https://doi.org/10.1177/02783649241273668) | [2303.04137](https://arxiv.org/abs/2303.04137) | 5449 | wrist+other (mem) | Low-level policy under UMI and Scaling Up (seed) |
| SERL | 2024 | ICRA 2024 · [IEEE](https://doi.org/10.1109/ICRA57147.2024.10610040) (login) | [2401.16013](https://arxiv.org/abs/2401.16013) | 221 | wrist (+side, mem) | Real-world RL counterpart of PSL's sim RL |
| EgoMimic | 2024 | ICRA 2025 · [IEEE](https://doi.org/10.1109/ICRA55743.2025.11127989) (login) | [2410.24221](https://arxiv.org/abs/2410.24221) | 375 | wrist + head (mem) | Egocentric human video as co-training data |
| DexWild | 2025 | RSS 2025 · [RSS](https://www.roboticsproceedings.org/rss21/p074.html) (OA) | [2505.07813](https://arxiv.org/abs/2505.07813) | 91 | palm cameras (mem) | Wearable human-hand data for dexterous policies |
| LEGATO | 2024 | RA-L 2025 · [IEEE](https://doi.org/10.1109/LRA.2025.3535182) (login) | [2411.03682](https://arxiv.org/abs/2411.03682) | 50 | tool-mounted camera (mem) | Handheld-tool demos retargeted to several robots |
| ActiveUMI | 2026 | ICRA 2026 (per S2) · IEEE (DOI not resolved) | not resolved | 38 | wrist + active head (mem) | Adds active head view to UMI; details unverified |

## 3(f) Human-in-the-loop and interactive planning

### SHRIMP: Iterative Refinement of Robot Task Plans (2026) ⭐ (seed, already in your notes)

**Venue:** UIST 2026 · **Link:** [official](https://doi.org/10.1145/3830398.3830644) (open access per Semantic Scholar) · **arXiv:** [2608.08884](https://arxiv.org/abs/2608.08884) · **Citations:** 0 (new)

**Flags:** real robot ✓ (2× Franka + Tesollo hands), wrist cam ? (single camera with YOLO11; mount not stated in notes), code ✓ (wischci.github.io/SHRIMP), base system improved: ChatGPT for Robotics / Alchemist lineage (VLAs as black boxes)

Venue verified: **peer-reviewed at UIST 2026**. GPT-5.1 writes a primitive plan, rules repair it, the user previews and edits it in an Isaac Sim twin, and the approved plan runs on real arms (35-person study). It is your baseline and passes on venue alone; the citation filter does not apply yet.

### Alchemist: LLM-Aided End-User Development of Robot Applications (2024) ⭐

**Venue:** HRI 2024 · **Link:** [official](https://doi.org/10.1145/3610977.3634969) (open access) · **arXiv:** — (no preprint ID in notes) · **Citations:** 57

**Flags:** real robot ✓ (supports UR5 / Franka / TIAGo, physical and simulated), wrist cam ?, code ✓ (open source), base system improved: ChatGPT for Robotics (no integrated editor or visualisation)

GPT-4 writes code from dialogue, the user previews it in RViz/Gazebo and edits it, then it runs on a real robot. **The closest prior system to SHRIMP**, and it explicitly names ChatGPT for Robotics' missing editor and visualisation as the limitation fixed. Passes the HRI-relaxed bar (≥8 for 2024) easily; its study is small (N=10).

### RoboCritics: Enabling Reliable End-to-End LLM Robot Programming through Expert-Informed Critics (2026) ⭐

**Venue:** HRI 2026 · **Link:** [official](https://doi.org/10.1145/3757279.3785550) (open access) · **arXiv:** [2603.06842](https://arxiv.org/abs/2603.06842) · **Citations:** 5

**Flags:** real robot ✓ (UR3e), wrist cam ?, code ?, base system improved: plain LLM programming interface

Same lab as SHRIMP. Expert-informed critics check LLM-generated programs for safety and quality between the LLM and execution, and users approve fixes; this reduced safety violations in an 18-person study. Directly comparable to SHRIMP's rule-based repair.

### Robots That Ask For Help: Uncertainty Alignment for Large Language Model Planners (KnowNo) (2023) ⭐

**Venue:** CoRL 2023 (oral) · **Link:** [official](https://proceedings.mlr.press/v229/ren23a.html) (open access) · **arXiv:** [2307.01928](https://arxiv.org/abs/2307.01928) · **Citations:** 550

**Flags:** real robot ✓ (tabletop, bimanual, mobile manipulator), wrist cam none, code ✓, base system improved: SayCan (confident hallucination under ambiguity)

Conformal prediction over the LLM's candidate next steps asks the human for help when the set is not a singleton, with a statistical success guarantee. The canonical pre-execution "ask for help" mechanism; base system for Introspective Planning.

### Distilling and Retrieving Generalizable Knowledge for Robot Manipulation via Language Corrections (DROC) (2023) ⭐

**Venue:** ICRA 2024 · **Link:** [official](https://doi.org/10.1109/ICRA57147.2024.10610455) (login needed) · **arXiv:** [2311.10678](https://arxiv.org/abs/2311.10678) · **Citations:** 100

**Flags:** real robot ✓ (Franka Panda), wrist cam none, code ✓, base system improved: Inner Monologue-style and OLAF correction systems (corrections are forgotten)

Human language corrections at plan and skill level are distilled into a knowledge base and retrieved for new tasks, so people repeat themselves less. This "remember the user's corrections" mechanism is exactly what SHRIMP lacks. Kept by three slices.

### Yell At Your Robot: Improving On-the-Fly from Language Corrections (YAY Robot) (2024) ⭐

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/p025.html) (open access) · **arXiv:** [2403.12910](https://arxiv.org/abs/2403.12910) · **Citations:** 190

**Flags:** real robot ✓ (ALOHA bimanual), wrist cam wrist+other (ALOHA wrist cameras), code ✓, base system improved: — (flat/hierarchical policies compounding errors on long dexterous tasks)

Real-time verbal corrections override a high-level language policy and are then used to fine-tune it. Caveat: the high level is a learned language policy, not a pretrained LLM. Kept by all four slices that saw it.

### Interactive Task Planning with Language Models (ITP) (2023) ⭐

**Venue:** TMLR 2025 · **Link:** [official](https://openreview.net/forum?id=VmfWywWuYQ) (open access) · **arXiv:** [2310.10645](https://arxiv.org/abs/2310.10645) · **Citations:** 73

**Flags:** real robot ✓ (drink-making arm with overhead camera; the failure slice could not confirm hardware), wrist cam none, code ?, base system improved: SayCan / Code as Policies fixed plans

A GPT-4 planner over a skill library replans when the user adds requests or feedback during execution. The runtime counterpart of SHRIMP's pre-execution editing.

### ChatGPT Empowered Long-Step Robot Control in Various Environments: A Case Application (2023) ⭐

**Venue:** IEEE Access 2023 · **Link:** [official](https://doi.org/10.1109/ACCESS.2023.3310935) (open access) · **arXiv:** [2304.03893](https://arxiv.org/abs/2304.03893) · **Citations:** 129

**Flags:** real robot ? (multi-robot demos reported; hardware not confirmed from the abstract), wrist cam ?, code ✓ (github.com/microsoft/ChatGPT-Robot-Manipulation-Prompts), base system improved: —

ChatGPT outputs a multi-step JSON plan that users check and adjust in natural language before execution. An early ancestor of SHRIMP's re-prompting step.

### A Human-in-the-Loop Approach to Robot Action Replanning through LLM Common-Sense Reasoning (2025) ⭐

**Venue:** IEEE RA-L 2025 · **Link:** [official](https://doi.org/10.1109/LRA.2025.3604702) (open access per Semantic Scholar) · **arXiv:** [2507.20870](https://arxiv.org/abs/2507.20870) · **Citations:** 10

**Flags:** real robot ? (not stated in abstract; check PDF), wrist cam ?, code ?, base system improved: the authors' own one-shot video-to-plan pipeline

The user states goals and critical aspects in language, and the LLM folds them into a plan derived from a human demonstration video, fixing hallucinations in the base pipeline. Very close to SHRIMP's "user edits the plan" stage, from a different input modality.

### Correcting Robot Plans with Natural Language Feedback (2022)

**Venue:** RSS 2022 · **Link:** [official](https://www.roboticsproceedings.org/rss18/p065.html) (open access) · **arXiv:** [2204.05186](https://arxiv.org/abs/2204.05186) · **Citations:** 142

**Flags:** real robot ✓ (Franka; plus simulation), wrist cam none, code ?, base system improved: joystick or kinesthetic corrections

Language corrections become edits to a motion planner's costs and constraints; one or two corrections give 81–93% success where the planner had failed. The foundational pre-LLM "correct the plan in language" work.

### CLARA: Classifying and Disambiguating User Commands for Reliable Interactive Robotic Agents (2023)

**Venue:** IEEE RA-L (2024 issue) · **Link:** [official](https://doi.org/10.1109/LRA.2023.3338514) (open access per Semantic Scholar) · **arXiv:** [2306.10376](https://arxiv.org/abs/2306.10376) · **Citations:** 63

**Flags:** real robot ✓ (human–robot handover; tabletop in simulation), wrist cam ?, code ? (project page), base system improved: —

LLM uncertainty separates certain, ambiguous and infeasible commands and triggers a clarifying question when needed. A complement to KnowNo.

### TidyBot: Personalized Robot Assistance with Large Language Models (2023)

**Venue:** Autonomous Robots 2023 (also presented at IROS 2023) · **Link:** [official](https://doi.org/10.1007/s10514-023-10139-z) (open access) · **arXiv:** [2305.05658](https://arxiv.org/abs/2305.05658) · **Citations:** 494

**Flags:** real robot ✓ (mobile manipulator in real homes), wrist cam ?, code ✓, base system improved: — (real-world problem: personalisation)

A few user examples are summarised by an LLM into tidying rules that generalise. Reconciled: the planner slice discarded it for lacking a replanning loop, the HITL slice kept it on the merits as the personalisation example.

### ChatGPT for Robotics: Design Principles and Model Abilities (2023)

**Venue:** IEEE Access 2024 · **Link:** [official](https://doi.org/10.1109/ACCESS.2024.3387941) (open access) · **arXiv:** [2306.17582](https://arxiv.org/abs/2306.17582) · **Citations:** 785

**Flags:** real robot ✓ (drone and arm demos), wrist cam ?, code ?, base system improved: —

The founding "user inspects LLM code, often in simulation, then deploys" workflow that Alchemist and SHRIMP formalise. Reconciled: the planner slice discarded it as a design-principles paper, not a system; the HITL slice kept it, so it is listed with that caveat.

### "No, to the Right": Online Language Corrections for Robotic Manipulation via Shared Autonomy (LILAC) (2023)

**Venue:** HRI 2023 · **Link:** [official](https://doi.org/10.1145/3568162.3578623) (open access per the HITL slice; login per the failure slice) · **arXiv:** [2301.02555](https://arxiv.org/abs/2301.02555) · **Citations:** 150

**Flags:** real robot ✓ (Franka), wrist cam none, code ✓, base system improved: LILA (no online corrections)

Language-informed latent actions let the user correct the arm mid-motion ("to the right") within shared autonomy. Foundational, though it uses a language encoder rather than a modern LLM.

### Learning to Learn Faster from Human Feedback with Language Model Predictive Control (LMPC) (2024)

**Venue:** RSS 2024 · **Link:** [official](https://www.roboticsproceedings.org/rss20/p125.html) (open access) · **arXiv:** [2402.11450](https://arxiv.org/abs/2402.11450) · **Citations:** 52

**Flags:** real robot ✓ (several embodiments incl. mobile manipulators and bimanual), wrist cam none, code ? (project page), base system improved: Language to Rewards (needs many corrections; forgets between sessions)

Fine-tunes the code-writing LLM on multi-turn human-feedback chats so it learns from fewer corrections. It treats teaching as multi-turn dialogue but does not measure degradation across turns.

### VoicePilot: Harnessing LLMs as Speech Interfaces for Physically Assistive Robots (2024)

**Venue:** UIST 2024 · **Link:** [official](https://doi.org/10.1145/3654777.3676401) (open access) · **arXiv:** [2404.04066](https://arxiv.org/abs/2404.04066) · **Citations:** 66

**Flags:** real robot ✓ (Obi 6-DoF feeding arm), wrist cam ?, code ?, base system improved: — (speech interfaces for assistive arms)

GPT is restricted to predefined safe robot functions; design guidelines come from a study with 11 older adults. Same venue as SHRIMP.

### ImageInThat: Manipulating Images to Convey User Instructions to Robots (2025)

**Venue:** HRI 2025 · **Link:** [official](https://doi.org/10.1109/HRI61500.2025.10974179) (open access per Semantic Scholar) · **arXiv:** [2503.15500](https://arxiv.org/abs/2503.15500) · **Citations:** 7

**Flags:** real robot ? (simulation study + early real-arm demo), wrist cam ?, code ?, base system improved: language instructions (ambiguous)

Users edit scene images on a timeline instead of typing, and auto-captions confirm understanding (64.8% less time than language). An alternative way to preview the goal state; passes the HRI-relaxed bar (≥3 for 2025).

### Bidirectional Human-Robot Communication for Physical Human-Robot Interaction (BRIDGE) (2026)

**Venue:** HRI 2026 · **Link:** [official](https://doi.org/10.1145/3757279.3785634) (open access) · **arXiv:** [2601.10796](https://arxiv.org/abs/2601.10796) · **Citations:** 2

**Flags:** real robot ✓ (assistive arm), wrist cam ?, code ?, base system improved: one-way language correction (no transparency)

Speech-driven LLM trajectory modification plus spoken robot replies raised perceived interactivity and transparency for 18 older adults. Transparency through speech rather than visual preview, a useful contrast to SHRIMP.

### LATTE: LAnguage Trajectory TransformEr (2022)

**Venue:** ICRA 2023 · **Link:** [official](https://doi.org/10.1109/ICRA48891.2023.10161068) (login needed) · **arXiv:** [2208.02918](https://arxiv.org/abs/2208.02918) · **Citations:** 96

**Flags:** real robot ✓ (arm + drone), wrist cam ?, code ?, base system improved: —

Users reshape trajectories in language ("go closer to the cup") through a BERT/CLIP transformer. Trajectory-level editing, closer to "edit the plan" than to task planning.

### GPT-4V(ision) for Robotics: Multimodal Task Planning From Human Demonstration (2023)

**Venue:** IEEE RA-L 2024 · **Link:** [official](https://doi.org/10.1109/LRA.2024.3477090) (open access, hybrid) · **arXiv:** [2311.12015](https://arxiv.org/abs/2311.12015) · **Citations:** 148

**Flags:** real robot ✓ (several real arms), wrist cam none, code ✓ (prompts on GitHub), base system improved: — (teaching by demonstration)

GPT-4V turns a human video into a symbolic plan that the user reviews and fixes before execution; the authors say hallucinations make human supervision necessary.

### Trajectory Improvement and Reward Learning from Comparative Language Feedback (2024)

**Venue:** CoRL 2024 · **Link:** [official](https://proceedings.mlr.press/v270/yang25e.html) (open access) · **arXiv:** [2410.06401](https://arxiv.org/abs/2410.06401) · **Citations:** 30

**Flags:** real robot ✓ (per paper, not verified), wrist cam none, code ?, base system improved: comparison-only preference learning

Comparative feedback ("more careful", "faster") improves trajectories step by step and learns a reward in a shared language–trajectory space.

### Polaris: Open-ended Interactive Robotic Manipulation via Syn2Real Visual Grounding and Large Language Models (2024)

**Venue:** IROS 2024 · **Link:** [official](https://doi.org/10.1109/IROS58592.2024.10801446) (open access per Semantic Scholar) · **arXiv:** [2408.07975](https://arxiv.org/abs/2408.07975) · **Citations:** 15

**Flags:** real robot ✓, wrist cam ?, code ?, base system improved: —

Interactive GPT-4 tabletop manipulation with sim-trained pose estimation (Syn2Real). Just meets the 2024 bar; multi-turn interaction is not evaluated.

### ROS-LLM: A ROS Framework for Embodied AI with Task Feedback and Structured Reasoning (2024)

**Venue:** Nature Machine Intelligence 2026 · **Link:** [official](https://doi.org/10.1038/s42256-026-01186-z) (open access per Semantic Scholar) · **arXiv:** [2406.19741](https://arxiv.org/abs/2406.19741) · **Citations:** 64

**Flags:** real robot ? (tabletop rearrangement; arm details not in abstract), wrist cam ?, code ✓ (huawei-noah/HEBO, ROSLLM), base system improved: — (non-experts cannot program ROS robots)

A chat interface produces sequences, behaviour trees or state machines, with human feedback and imitation to add actions. Open-source infrastructure.

### Robi Butler: Multimodal Remote Interaction with a Household Robot Assistant (2024)

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11128329) (open access per Semantic Scholar) · **arXiv:** [2409.20548](https://arxiv.org/abs/2409.20548) · **Citations:** 13

**Flags:** real robot ✓ (household mobile manipulator), wrist cam ?, code ?, base system improved: —

Remote voice or text plus pointing gestures disambiguate instructions for an LLM/VLM planner. Relevant to the UI of the Human stage.

### InteLiPlan: An Interactive Lightweight LLM-Based Planner for Domestic Robot Autonomy (2024)

**Venue:** IEEE RA-L 2026 · **Link:** [official](https://doi.org/10.1109/LRA.2026.3662577) (open access per Semantic Scholar) · **arXiv:** [2409.14506](https://arxiv.org/abs/2409.14506) · **Citations:** 14

**Flags:** real robot ✓ (Toyota HSR; ANYmal D + Unitree Z1 arm), wrist cam ?, code ?, base system improved: heavy cloud LLM planners

A small on-device LLM replans interactively and recovers from failures with human input. Arm relevance is moderate.

## 3(g) Passed hard filters, sim-only

These pass venue, citation and topical relevance, but no slice found real-robot validation. They are kept here rather than dropped.

### Plan-Seq-Learn: Language Model Guided RL for Solving Long Horizon Robotics Tasks (2024) ⭐ (seed, already in your notes)

**Venue:** ICLR 2024 · **Link:** official link not resolved (ICLR 2024, OpenReview, open access) · **arXiv:** [2405.01534](https://arxiv.org/abs/2405.01534) · **Citations:** 116

**Flags:** real robot ✗, wrist cam wrist+other (wrist-only for the RL policy; global camera for pose estimation), code ?, base system improved: SayCan-style planners that need a skill library

Venue verified as ICLR 2024. GPT-4 plans once, a motion planner reaches, and a wrist-camera RL policy does the contact-rich part. Its simulation-only scope and fixed plan are exactly what ManipGen fixes.

### ThinkAct: Vision-Language-Action Reasoning via Reinforced Visual Latent Planning (2025) (seed, already in your notes)

**Venue:** NeurIPS 2025 · **Link:** [official](https://openreview.net/forum?id=72UR53jN7T) (open access) · **arXiv:** [2507.16815](https://arxiv.org/abs/2507.16815) · **Citations:** 202

**Flags:** real robot ✗, wrist cam ?, code ?, base system improved: end-to-end VLAs (poor long-horizon planning)

Venue verified as NeurIPS 2025. An RL-trained reasoning MLLM hands a visual latent plan to a diffusion action model; self-correction is shown only qualitatively. Sentinel-VLA (c) positions itself against ThinkAct's always-on reasoning.

### Introspective Planning: Aligning Robots' Uncertainty with Inherent Task Ambiguity (2024)

**Venue:** NeurIPS 2024 · **Link:** [official](https://doi.org/10.52202/079017-2299) (open access; also [OpenReview](https://openreview.net/forum?id=4TlUE0ufiz)) · **arXiv:** [2402.06529](https://arxiv.org/abs/2402.06529) · **Citations:** 54

**Flags:** real robot ✗ (benchmark-level evaluation; real demo not confirmed), wrist cam n/a, code ?, base system improved: KnowNo

Retrieved introspective rationales tighten KnowNo's over-conservative prediction sets and cut unnecessary questions. Kept by the failure and HITL slices; the planner slice dropped it only for lacking a real robot.

### Reflective Planning: Vision-Language Models for Multi-Stage Long-Horizon Robotic Manipulation (ReflectVLM) (2025)

**Venue:** CoRL 2025 · **Link:** [official](https://proceedings.mlr.press/v305/feng25b.html) (open access) · **arXiv:** [2502.16707](https://arxiv.org/abs/2502.16707) · **Citations:** 72

**Flags:** real robot ✗ (procedurally generated tasks only), wrist cam none, code ?, base system improved: — (VLMs lack physical lookahead)

The VLM proposes actions, a diffusion dynamics model imagines the outcome, and the VLM reflects and revises before acting. Very close to a "Sim → correct" stage, with a learned simulator.

### Guiding Long-Horizon Task and Motion Planning with Vision Language Models (VLM-TAMP) (2024)

**Venue:** ICRA 2025 · **Link:** [official](https://doi.org/10.1109/ICRA55743.2025.11128705) (login needed) · **arXiv:** [2410.02193](https://arxiv.org/abs/2410.02193) · **Citations:** 114

**Flags:** real robot ✗ (project page shows kitchen simulation only; unconfirmed), wrist cam ?, code ?, base system improved: —

A VLM writes subgoals for TAMP and replans on failure. Promote it if real hardware is confirmed.

### Large Language Models as Generalizable Policies for Embodied Tasks (LLARP) (2023)

**Venue:** ICLR 2024 · **Link:** official link not resolved (ICLR 2024, OpenReview) · **arXiv:** [2310.17722](https://arxiv.org/abs/2310.17722) · **Citations:** 138

**Flags:** real robot ✗ (Habitat mobile rearrangement), wrist cam ?, code ?, base system improved: —

An LLM adapted with RL to act as a policy across many rearrangement tasks. Out of the arm focus and simulation-only, but it passes venue and citations.

### AutoTAMP: Autoregressive Task and Motion Planning with LLMs as Translators and Checkers (2023)

**Venue:** ICRA 2024 · **Link:** official link not given in notes · **arXiv:** [2306.06531](https://arxiv.org/abs/2306.06531) · **Citations:** 237

**Flags:** real robot ✗ (2D and multi-agent simulation), wrist cam none, code ?, base system improved: —

Re-prompting checks the syntax and semantics of signal temporal logic before planning. A checker loop, but no real arm.

### ISR-LLM: Iterative Self-Refined Large Language Model for Long-Horizon Sequential Task Planning (2023)

**Venue:** ICRA 2024 · **Link:** official link not given in notes · **arXiv:** [2308.13724](https://arxiv.org/abs/2308.13724) · **Citations:** 161

**Flags:** real robot ✗, wrist cam none, code ?, base system improved: —

A symbolic validator loop refines LLM plans iteratively; evaluation is simulation-only.

### Vision-Language Interpreter for Robot Task Planning (ViLaIn) (2023)

**Venue:** ICRA 2024 · **Link:** official link not given in notes · **arXiv:** [2311.00967](https://arxiv.org/abs/2311.00967) · **Citations:** 74

**Flags:** real robot ✗ (listed as future work), wrist cam none, code ?, base system improved: —

Corrective re-prompting from PDDL planner errors. Its successor ViLaIn-TAMP adds real bimanual hardware and wrist cameras but is below the citation bar (section 6).

Lower-relevance sim-only papers that also pass venue and citations:

| Title | Year | Venue | arXiv | Cites | Note |
|---|---|---|---|---|---|
| Chat with the Environment (Matcha) | 2023 | IROS 2023 | [2303.08268](https://arxiv.org/abs/2303.08268) | 93 | Interactive multimodal perception agent; arm only in CoppeliaSim |
| RoboFlamingo | 2023 | ICLR 2024 (spotlight) | [2311.01378](https://arxiv.org/abs/2311.01378) | 521 | Early open VLA, CALVIN only; superseded by OpenVLA |
| DeeR-VLA | 2024 | NeurIPS 2024 | [2411.02359](https://arxiv.org/abs/2411.02359) | 172 | Efficiency only, CALVIN only |
| VLA-RL | 2025 | IROS 2026 (per S2) | [2505.18719](https://arxiv.org/abs/2505.18719) | 232 | Online RL for OpenVLA in LIBERO; SimpleVLA-RL covers the idea with real results |
| Eureka | 2023 | ICLR 2024 | [2310.12931](https://arxiv.org/abs/2310.12931) | 914 | LLM reward code, Isaac Gym only; base system of DrEureka |
| RoboGen | 2023 | ICML 2024 | [2311.01455](https://arxiv.org/abs/2311.01455) | 357 | Generative simulation pipeline, no real robot |
| Gen2Sim | 2023 | ICRA 2024 | [2310.18308](https://arxiv.org/abs/2310.18308) | 104 | LLM tasks/rewards + generated assets, sim only |
| Demonstration-Free Robotic Control via LLM Agents (FAEA) | 2026 | IROS 2026 | [2601.20334](https://arxiv.org/abs/2601.20334) | 20 | Privileged-state sim benchmarks; authors do not claim hardware |
| 3D-VLA | 2024 | ICML 2024 · [PMLR](https://proceedings.mlr.press/v235/zhen24a.html) | [2403.09631](https://arxiv.org/abs/2403.09631) | 455 | 3D goal-generation world model evaluated offline |

## 4. Lineage map: base system → improved system

Each arrow means the later paper names the earlier one as a base or baseline and fixes a stated limitation. These chains are the starting points for the next phase of linking papers by citations.

**LLM planners over skills**
- SayCan → Inner Monologue (seed chain) → DoReMi (feedback only after a skill ends), REFLECT (no "why" in binary feedback), CoPAL (no geometric/motion errors), ViLa (text-only LLM)
- SayCan → Text2Motion (no geometric feasibility across steps); SayCan → KnowNo (confident hallucination) → Introspective Planning (over-asking); SayCan → CAPE (retries without fixing causes); SayCan → ProgPrompt
- SayCan → Code as Policies → Statler (no world state), MALMM (single LLM, no step feedback), NeSyRo (weak grounding), Code-as-Symbolic-Planner (poor combinatorial planning), PRoC3S (unseen kinematic constraints), DROC (forgets corrections)
- Code as Policies → VoxPoser → ReKep → OmniManip (also from CoPa and MOKA)
- VoxPoser / CaP / Scaling Up → Manipulate-Anything
- DoReMi / REFLECT → Code-as-Monitor (slow, reactive) → AgentChord (stepwise detect–reason–recover is slow)
- REFLECT → RONAR (scripted/sim data); REFLECT / AHA → Phoenix (no executable fix); AHA → ARMOR; AHA / RoboFAC → ViFailback (sim failure data does not transfer)
- Language to Rewards → LMPC (needs many corrections) → CoRAL (contact-rich, MPPI)
- LLM-TAMP methods → LLM3; ViLaIn → ViLaIn-TAMP (flagged, below citation bar)
- Merlo et al.'s own video-to-plan pipeline → Merlo et al. RA-L 2025 (human-in-the-loop replanning)

**Simulation and sim-to-real**
- Plan-Seq-Learn → ManipGen (sim-only, per-task RL → zero-shot real)
- Prompting with the Future → SIMPACT (adds multi-physics simulation and VLM optimisation)
- CLIPort → GenSim → GenSim2; Scaling Up and Distilling Down → Manipulate-Anything; Eureka → DrEureka
- Octo / OpenVLA → ReBot; OpenVLA-OFT → SimpleVLA-RL; π0.5 → Ctrl-World; RialTo → Real-is-Sim (twin as permanent mediator)

**VLA lineage**
- RT-1 → RT-2 → RT-H (language motions + human corrections); RT-1 / RT-2 → RT-Trajectory → HAMSTER, MolmoAct (trace conditioning); RT-2 → OpenVLA
- OpenVLA → OpenVLA-OFT, ECoT, TraceVLA, TinyVLA, CoT-VLA, HAMSTER, LAPA, RoboMonkey, Magma; Octo / OpenVLA / RT-1-X → V-GPS → RoboMonkey (test-time steering)
- Octo → ConRFT; Octo / OpenVLA → RLDG; SERL → HIL-SERL → RLDG
- π0 → Hi Robot (flat VLA, no mid-task feedback) → π0.5 (seed); π0 → Knowledge Insulation, RTC, FAST; π0 / OpenVLA / Octo → DexVLA → PointVLA
- π0-FAST / OpenVLA / OpenVLA-OFT → FailSafe; π0.5 → ViFailback, YUBI, Ctrl-World
- OpenVLA → HAMSTER (seed); RVT → RACER (seed); YAY Robot (human corrections) → RACER (automatic corrections)
- SpatialVLA / OpenVLA → InstructVLA; OpenVLA / ECoT → ChatVLA; CogACT / π0 → HybridVLA; ThinkAct (seed) → Sentinel-VLA (contrast)

**Wrist camera**
- Dobb-E (arXiv-only) → RUM → CAP
- UMI → FastUMI, DexUMI, MV-UMI, UMI-on-Legs → UMI-on-Air; UMI → RDT2, YUBI
- LERF → LERF-TOGO; F3RM + LERF-TOGO → GraspSplats; HYDRA → SPHINX; ALOHA → Mobile ALOHA

**Human-in-the-loop and preview**
- ChatGPT for Robotics → Alchemist (no editor or visualisation) → SHRIMP (seed); Wake et al. 2023 (NL plan adjustment) → SHRIMP's re-prompting
- RoboCritics and ImageInThat (same Wisconsin lab as SHRIMP) → candidate add-ons to SHRIMP
- LILA → LILAC; Language to Rewards → LMPC

## 5. Papers needing your university login

Every kept paper whose official copy sits on IEEE Xplore, ACM DL, Springer/Nature, Elsevier or Science. Where the notes say the publisher copy is open access, that is marked; the rest need a login. **An arXiv preprint exists for every row except Alchemist**, so you can read any of them free; the login only gets you the version of record.

| Title | Publisher | Official link | Access | arXiv |
|---|---|---|---|---|
| Code as Policies | IEEE (ICRA 2023) | https://doi.org/10.1109/ICRA48891.2023.10160591 | login | [2209.07753](https://arxiv.org/abs/2209.07753) |
| ProgPrompt | IEEE (ICRA 2023) | https://doi.org/10.1109/ICRA48891.2023.10161317 | login | [2209.11302](https://arxiv.org/abs/2209.11302) |
| LATTE | IEEE (ICRA 2023) | https://doi.org/10.1109/ICRA48891.2023.10161068 | login | [2208.02918](https://arxiv.org/abs/2208.02918) |
| Statler | IEEE (ICRA 2024) | https://doi.org/10.1109/ICRA57147.2024.10610634 | login | [2306.17840](https://arxiv.org/abs/2306.17840) |
| CoPAL | IEEE (ICRA 2024) | https://doi.org/10.1109/ICRA57147.2024.10610434 | login | [2310.07263](https://arxiv.org/abs/2310.07263) |
| DROC | IEEE (ICRA 2024) | https://doi.org/10.1109/ICRA57147.2024.10610455 | login | [2311.10678](https://arxiv.org/abs/2311.10678) |
| Interactive Planning for Partially Observable Tasks | IEEE (ICRA 2024) | https://doi.org/10.1109/ICRA57147.2024.10610981 | login | [2312.06876](https://arxiv.org/abs/2312.06876) |
| CAPE | IEEE (ICRA 2024) | https://doi.org/10.1109/ICRA57147.2024.10611376 | login | [2211.09935](https://arxiv.org/abs/2211.09935) |
| SERL (component) | IEEE (ICRA 2024) | https://doi.org/10.1109/ICRA57147.2024.10610040 | login | [2401.16013](https://arxiv.org/abs/2401.16013) |
| DoReMi | IEEE (IROS 2024) | https://doi.org/10.1109/IROS58592.2024.10802284 | login | [2307.00329](https://arxiv.org/abs/2307.00329) |
| LLM3 | IEEE (IROS 2024) | https://doi.org/10.1109/IROS58592.2024.10801328 | login | [2403.11552](https://arxiv.org/abs/2403.11552) |
| Polaris | IEEE (IROS 2024) | https://doi.org/10.1109/IROS58592.2024.10801446 | OA per S2 | [2408.07975](https://arxiv.org/abs/2408.07975) |
| COME-robot | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11127975 | login | [2404.10220](https://arxiv.org/abs/2404.10220) |
| RACER (seed) | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11127799 | login | [2409.14674](https://arxiv.org/abs/2409.14674) |
| BUMBLE | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11128444 | login | [2410.06237](https://arxiv.org/abs/2410.06237) |
| ManipGen | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11128407 | login | [2410.22332](https://arxiv.org/abs/2410.22332) |
| RUM | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11127857 | login | [2409.05865](https://arxiv.org/abs/2409.05865) |
| Blox-Net | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11127489 | login | [2409.17126](https://arxiv.org/abs/2409.17126) |
| iRe-VLA | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11127299 | login | [2501.16664](https://arxiv.org/abs/2501.16664) |
| VLM-TAMP (sim-only) | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11128705 | login | [2410.02193](https://arxiv.org/abs/2410.02193) |
| Robi Butler | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11128329 | OA per S2 | [2409.20548](https://arxiv.org/abs/2409.20548) |
| Adaptive Compliance Policy (component) | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11128452 | login | [2410.09309](https://arxiv.org/abs/2410.09309) |
| EgoMimic (component) | IEEE (ICRA 2025) | https://doi.org/10.1109/ICRA55743.2025.11127989 | login | [2410.24221](https://arxiv.org/abs/2410.24221) |
| MALMM | IEEE (IROS 2025) | https://doi.org/10.1109/IROS60139.2025.11247340 | login | [2411.17636](https://arxiv.org/abs/2411.17636) |
| Code-as-Symbolic-Planner | IEEE (IROS 2025) | https://doi.org/10.1109/IROS60139.2025.11247174 | login | [2503.01700](https://arxiv.org/abs/2503.01700) |
| RoboDexVLM | IEEE (IROS 2025) | https://doi.org/10.1109/IROS60139.2025.11247714 | login | [2503.01616](https://arxiv.org/abs/2503.01616) |
| ReBot | IEEE (IROS 2025) | https://doi.org/10.1109/IROS60139.2025.11246305 | login | [2503.14526](https://arxiv.org/abs/2503.14526) |
| Robot Failure Recovery with Optimized Prompts | IEEE (ACC 2025) | https://doi.org/10.23919/ACC63710.2025.11107751 | login | [2409.03966](https://arxiv.org/abs/2409.03966) |
| Unified VLM + Reactive Planner + BT Failure Handling | IEEE (CASE 2025) | https://doi.org/10.1109/CASE58245.2025.11164021 | login | [2503.15202](https://arxiv.org/abs/2503.15202) |
| ExploreVLM | IEEE (ROBIO 2025) | https://doi.org/10.1109/ROBIO66223.2025.11377225 | login | [2508.11918](https://arxiv.org/abs/2508.11918) |
| ImageInThat | IEEE/ACM (HRI 2025) | https://doi.org/10.1109/HRI61500.2025.10974179 | OA per S2 | [2503.15500](https://arxiv.org/abs/2503.15500) |
| VeriGraph | IEEE (ICRA 2026) | https://doi.org/10.1109/ICRA57385.2026.11697591 | login | [2411.10446](https://arxiv.org/abs/2411.10446) |
| MolmoAct | IEEE (ICRA 2026) | https://doi.org/10.1109/ICRA57385.2026.11696546 | login | [2508.07917](https://arxiv.org/abs/2508.07917) |
| Uni-Skill | IEEE (ICRA 2026) | https://doi.org/10.1109/ICRA57385.2026.11697397 | login | [2603.02623](https://arxiv.org/abs/2603.02623) |
| Real-is-Sim | IEEE (ICRA 2026) | https://doi.org/10.1109/ICRA57385.2026.11697400 | login | [2504.03597](https://arxiv.org/abs/2504.03597) |
| CollabVLA | IEEE (ICRA 2026) | DOI not retrieved; [OpenReview record](https://openreview.net/forum?id=vjf6lpAjMW) | login | [2509.14889](https://arxiv.org/abs/2509.14889) |
| UMI-on-Air (component) | IEEE (ICRA 2026) | DOI not resolved | login | [2510.02614](https://arxiv.org/abs/2510.02614) |
| ActiveUMI (component) | IEEE (ICRA 2026) | DOI not resolved | login | not resolved |
| FailSafe | IEEE (IROS 2026, per arXiv) | Xplore record not yet found | login | [2510.01642](https://arxiv.org/abs/2510.01642) |
| Look Closer (component) | IEEE (RA-L 2022) | https://doi.org/10.1109/LRA.2022.3144512 | login | [2201.07779](https://arxiv.org/abs/2201.07779) |
| Interactive Language | IEEE (RA-L 2023) | DOI not retrieved | login | [2210.06407](https://arxiv.org/abs/2210.06407) |
| CLARA | IEEE (RA-L 2024) | https://doi.org/10.1109/LRA.2023.3338514 | OA per S2 | [2306.10376](https://arxiv.org/abs/2306.10376) |
| ReplanVLM | IEEE (RA-L 2024) | https://doi.org/10.1109/LRA.2024.3471457 | login | [2407.21762](https://arxiv.org/abs/2407.21762) |
| GPT-4V(ision) for Robotics | IEEE (RA-L 2024) | https://doi.org/10.1109/LRA.2024.3477090 | OA (hybrid) | [2311.12015](https://arxiv.org/abs/2311.12015) |
| TinyVLA | IEEE (RA-L 2025) | https://doi.org/10.1109/LRA.2025.3544909 | login | [2409.12514](https://arxiv.org/abs/2409.12514) |
| LEGATO (component) | IEEE (RA-L 2025) | https://doi.org/10.1109/LRA.2025.3535182 | login | [2411.03682](https://arxiv.org/abs/2411.03682) |
| Merlo et al., HITL Replanning | IEEE (RA-L 2025) | https://doi.org/10.1109/LRA.2025.3604702 | OA per S2 | [2507.20870](https://arxiv.org/abs/2507.20870) |
| GPC | IEEE (RA-L 2026) | https://doi.org/10.1109/LRA.2026.3673995 | login | [2502.00622](https://arxiv.org/abs/2502.00622) |
| InteLiPlan | IEEE (RA-L 2026) | https://doi.org/10.1109/LRA.2026.3662577 | OA per S2 | [2409.14506](https://arxiv.org/abs/2409.14506) |
| PointVLA | IEEE (RA-L 2026) | DOI not retrieved; [OpenReview record](https://openreview.net/forum?id=2EbNuK525w) | login | [2503.07511](https://arxiv.org/abs/2503.07511) |
| ChatGPT Empowered Long-Step Robot Control | IEEE Access 2023 | https://doi.org/10.1109/ACCESS.2023.3310935 | OA | [2304.03893](https://arxiv.org/abs/2304.03893) |
| ChatGPT for Robotics | IEEE Access 2024 | https://doi.org/10.1109/ACCESS.2024.3387941 | OA | [2306.17582](https://arxiv.org/abs/2306.17582) |
| MV-UMI (component) | IEEE Access 2026 | https://doi.org/10.1109/ACCESS.2026.3709982 | OA (gold) | [2509.18757](https://arxiv.org/abs/2509.18757) |
| LILAC | ACM (HRI 2023) | https://doi.org/10.1145/3568162.3578623 | OA per HITL slice / login per failure slice | [2301.02555](https://arxiv.org/abs/2301.02555) |
| Alchemist | ACM (HRI 2024) | https://doi.org/10.1145/3610977.3634969 | OA | none in notes |
| VoicePilot | ACM (UIST 2024) | https://doi.org/10.1145/3654777.3676401 | OA | [2404.04066](https://arxiv.org/abs/2404.04066) |
| RoboCritics | ACM (HRI 2026) | https://doi.org/10.1145/3757279.3785550 | OA | [2603.06842](https://arxiv.org/abs/2603.06842) |
| BRIDGE | ACM (HRI 2026) | https://doi.org/10.1145/3757279.3785634 | OA | [2601.10796](https://arxiv.org/abs/2601.10796) |
| SHRIMP (seed) | ACM (UIST 2026) | https://doi.org/10.1145/3830398.3830644 | OA per S2 | [2608.08884](https://arxiv.org/abs/2608.08884) |
| Text2Motion | Springer (Autonomous Robots 2023) | https://doi.org/10.1007/s10514-023-10131-7 | OA per HITL slice / login per planner slice | [2303.12153](https://arxiv.org/abs/2303.12153) |
| TidyBot | Springer (Autonomous Robots 2023) | https://doi.org/10.1007/s10514-023-10139-z | OA | [2305.05658](https://arxiv.org/abs/2305.05658) |
| Semantic Anomaly Detection with LLMs | Springer (Autonomous Robots 2023) | https://doi.org/10.1007/s10514-023-10132-6 | not checked | [2305.11307](https://arxiv.org/abs/2305.11307) |
| ELLMER | Springer Nature (Nat. Mach. Intell. 2025) | https://www.nature.com/articles/s42256-025-01005-x | OA (hybrid) | [2406.11231](https://arxiv.org/abs/2406.11231) |
| ROS-LLM | Springer Nature (Nat. Mach. Intell. 2026) | https://doi.org/10.1038/s42256-026-01186-z | OA per S2 | [2406.19741](https://arxiv.org/abs/2406.19741) |
| FPC-VLA | Elsevier (Expert Systems with Applications 2026) | DOI not retrieved | login | [2509.04018](https://arxiv.org/abs/2509.04018) |
| HIL-SERL | Science (Science Robotics 2025) | https://doi.org/10.1126/scirobotics.ads5033 | login | [2410.21845](https://arxiv.org/abs/2410.21845) |

Flagged papers in section 6 with IEEE links (ViLaIn-TAMP, PerceptTwin, IKER, DAHLIA) also need a login: see their rows there.

## 6. Flagged for your decision

### 6.1 arXiv-only preprint tier (KEPT, at user's decision on 2026-11-26)

These papers have no peer-reviewed venue. They are kept and should be cited as preprints: use them as context, not as primary evidence. 2026 entries should be re-checked for a venue in the next round.

| Title | Year | arXiv | Cites | Why it matters |
|---|---|---|---|---|
| GR00T N1 | 2025 | [2503.14734](https://arxiv.org/abs/2503.14734) | 1928 | Dual-system VLM + DiT design; humanoid focus |
| RoboTwin 2.0 | 2025 | [2506.18088](https://arxiv.org/abs/2506.18088) | 849 | MLLM code-gen data generator; a PMLR v306 entry ([chen26j](https://proceedings.mlr.press/v306/chen26j.html)) appeared in search but its conference was not identified — check |
| SmolVLA | 2025 | [2506.01844](https://arxiv.org/abs/2506.01844) | 811 | Small open VLA with asynchronous inference |
| LLM+P | 2023 | [2304.11477](https://arxiv.org/abs/2304.11477) | 758 | One-shot text→PDDL; no execution loop |
| Gemini Robotics | 2025 | [2503.20020](https://arxiv.org/abs/2503.20020) | 562 (wrist slice; the VLA slice's S2 record showed 2, a mismatch) | Closed industry VLA tech report |
| CogACT | 2024 | [2411.19650](https://arxiv.org/abs/2411.19650) | 539 | Diffusion action module; base for HybridVLA / Dita comparisons |
| π*0.6 / RECAP | 2025 | [2511.14759](https://arxiv.org/abs/2511.14759) | 451 | RL from autonomous experience plus expert (teleop) corrections on π0.6 — highly relevant to the correction loop |
| GR-2 | 2024 | [2410.06158](https://arxiv.org/abs/2410.06158) | 394 | Video-pretraining successor of GR-1 |
| EgoScale | 2026 | [2602.16710](https://arxiv.org/abs/2602.16710) | 182 | Flow VLA pretrained on 20,854 h egocentric human video |
| Dobb-E (On Bringing Robots Home) | 2023 | [2311.16098](https://arxiv.org/abs/2311.16098) | 180 | Wrist-only iPhone "Stick"; base system RUM improves |
| RIPT-VLA | 2025 | [2505.17016](https://arxiv.org/abs/2505.17016) | 172 | Interactive post-training; CVPR-workshop poster only |
| Harness VLA (2026 agent-harness wave) | 2026 | [2607.08448](https://arxiv.org/abs/2607.08448) | 134 | Frozen VLA as a retryable primitive in a memory-guided agent; Franka; wrist camera |
| GR-3 | 2025 | [2507.15493](https://arxiv.org/abs/2507.15493) | 122 | Tech report |
| Gemini Robotics 1.5 | 2025 | [2510.03342](https://arxiv.org/abs/2510.03342) | 120 | Embodied-reasoning orchestrator + "think before act" VLA |
| RoboDual | 2024 | [2410.08001](https://arxiv.org/abs/2410.08001) | 92 | OpenVLA generalist + diffusion specialist |
| RoboGSim | 2024 | [2411.11839](https://arxiv.org/abs/2411.11839) | 91 | 3DGS real2sim2real, no language |
| Hume | 2025 | [2505.21432](https://arxiv.org/abs/2505.21432) | 68 | Value-guided System-2 thinking over π0 |
| RePLan | 2024 | [2401.04157](https://arxiv.org/abs/2401.04157) | 67 | VLM perceiver + LLM replanner on real Franka; ICLR 2024 rejection |
| EgoZero | 2025 | [2505.20290](https://arxiv.org/abs/2505.20290) | 61 | Smart-glasses egocentric data |
| RoboFAC | 2025 | [2505.12224](https://arxiv.org/abs/2505.12224) | 55 | Failure analysis + correction integrated with a VLA; code released |
| Agentic Robot | 2025 | [2505.23450](https://arxiv.org/abs/2505.23450) | 50 | Planner–executor–VLM verifier; wrist + third-person verifier views |
| RoboScript | 2024 | [2402.14623](https://arxiv.org/abs/2402.14623) | 46 | LLM code across sim and real |
| Video2Policy | 2025 | [2502.09886](https://arxiv.org/abs/2502.09886) | 42 | Videos → sim tasks + LLM rewards → real; no ICML entry found |
| LLM-Based Human-Robot Collaboration Framework | 2023 | [2308.14972](https://arxiv.org/abs/2308.14972) | 39 | Below the 2023 bar even if a venue is found |
| SC-VLA (Self-Correcting VLA) | 2024 | [2405.17418](https://arxiv.org/abs/2405.17418) | 34 | Fast acting + slow reflecting systems |
| WristWorld | 2025 | [2510.07313](https://arxiv.org/abs/2510.07313) | 30 | Synthesises missing wrist views with a 4D world model |
| Robix | 2025 | [2509.01106](https://arxiv.org/abs/2509.01106) | 28 | VLM high level with interruptions and dialogue |
| CycleVLA | 2026 | [2601.02295](https://arxiv.org/abs/2601.02295) | 23 | VLM failure predictor triggers subtask backtracking; wrist + third-person |
| PhysWorld | 2025 | [2511.07416](https://arxiv.org/abs/2511.07416) | 23 | Video gen → physical world model → RL → real |
| SwitchVLA | 2025 | [2506.03574](https://arxiv.org/abs/2506.03574) | 21 | Mid-execution instruction changes; two wrist + third-person |
| HiFi-UMI | 2026 | [2607.25895](https://arxiv.org/abs/2607.25895) | 21 | UMI-only post-training deploys on a real robot |
| LoHo-Manip | 2026 | [2604.21924](https://arxiv.org/abs/2604.21924) | 18 | Receding-horizon VLM task manager + trace + VLA; top-down + wrist |
| LiLo-VLA | 2026 | [2602.21531](https://arxiv.org/abs/2602.21531) | 17 | VLA version of the PSL/ManipGen split; wrist camera; replanning |
| Seeing is Believing | 2025 | [2504.03245](https://arxiv.org/abs/2504.03245) | 16 | VLM uncertainty for belief-space planning on a real arm |
| AnyTask | 2025 | [2512.17853](https://arxiv.org/abs/2512.17853) | 15 | LLM task design + data agents → zero-shot real |
| Reflective Self-Adaptation for VLA | 2025 | [2510.12710](https://arxiv.org/abs/2510.12710) | 12 | Self-improving VLA |
| AP-VLM (Scene Exploration by VLMs) | 2024 | [2409.17641](https://arxiv.org/abs/2409.17641) | 8 | **Best "VLM picks the next wrist-camera viewpoint" match**; eye-in-hand on Franka and UR5 |
| SLIM | 2025 | [2501.09905](https://arxiv.org/abs/2501.09905) | 6 | **Single wrist RGB camera**, trained purely in simulation, sim-to-real with task instructions (legged arm) |
| VISTA | 2026 | [2606.04708](https://arxiv.org/abs/2606.04708) | 6 | Fixes UMI→VLA gaps (fisheye OOD, infeasible human trajectories) |
| Recova | 2026 | [2610.01178](https://arxiv.org/abs/2610.01178) | 5 | **Closest arXiv match to your pipeline**: recovery developed in a reconstructed twin, verified on the real robot; wrist + overhead |
| CoEnv / CoEx | 2026 | [2604.05484](https://arxiv.org/abs/2604.05484) | 3 | Coding agent practises in a real-to-sim twin before multi-arm real execution |
| DREAM | 2026 | [2608.29078](https://arxiv.org/abs/2608.29078) | 3 | Real-to-sim twin generates verified demos to fine-tune a VLA |
| VPTwin | 2026 | [2609.33104](https://arxiv.org/abs/2609.33104) | 2 | Isaac Sim twin + video predictor verify VLM actions |
| Agentic Neuro-Symbolic Planning ... with Digital Twins | 2026 | [2606.08214](https://arxiv.org/abs/2606.08214) | 0 | **Most SHRIMP-like design found**: Unity3D twin for human inspection, modification and re-verification before execution |
| ECHO (wrist-only, event camera) | 2026 | [2609.34893](https://arxiv.org/abs/2609.34893) | 0 | Explicitly wrist-only world-action model on π0 |
| Exocentric head views in UMI-style wrist manipulation | 2026 | [2610.14075](https://arxiv.org/abs/2610.14075) | 0 | Controlled study: head view adds no consistent gain when large-FoV wrist cams see the task |
| FoveaVLA | 2026 | [2610.20064](https://arxiv.org/abs/2610.20064) | 0 | Counterpoint: foveation on external views beats wrist-equipped π0.5 |
| Verify2Act; VerifLM | 2026 | [2611.25243](https://arxiv.org/abs/2611.25243); [2611.03268](https://arxiv.org/abs/2611.03268) | 0; 0 | Twin/world-model verification of VLM plans |

**The rest of the 2026 agent-harness wave** (coding or VLM agents driving robots through tool APIs with execution feedback; re-check venues in 2027): RoboClaw [2603.11558](https://arxiv.org/abs/2603.11558) (62), Show-Harness [2609.10522](https://arxiv.org/abs/2609.10522) (58; wrist D405), RHO [2606.16458](https://arxiv.org/abs/2606.16458) (42), Agent as Policy [2609.12541](https://arxiv.org/abs/2609.12541) (36; overhead + wrist), VoLo [2606.07723](https://arxiv.org/abs/2606.07723) (34), RoboHarness [2607.18060](https://arxiv.org/abs/2607.18060) (33), Guava [2606.18363](https://arxiv.org/abs/2606.18363) (23), MAESTRO [2511.00917](https://arxiv.org/abs/2511.00917) (18; wrist + third-person), URAI [2609.39018](https://arxiv.org/abs/2609.39018) (17), Act-Observe-Rewrite [2603.04466](https://arxiv.org/abs/2603.04466) (15), World Action Agent [2609.29964](https://arxiv.org/abs/2609.29964) (15; preview-and-revise rehearsal, no real robot found), PLanAR [2602.01662](https://arxiv.org/abs/2602.01662) (9; shoulder + wrist), NovaPlan [2602.20119](https://arxiv.org/abs/2602.20119) (8), ManiAgent [2510.11660](https://arxiv.org/abs/2510.11660) (8), SPARK [2606.30613](https://arxiv.org/abs/2606.30613) (6; wrist RealSense), VLCP [2608.16978](https://arxiv.org/abs/2608.16978) (6). Lower uptake: Robust-TAMP, ViReSkill, MoMaStage, UniManip, RePlan-VLA, W2-VLA, RoboSnap, Real2Gym, UMI-WM, Spatial-UMI-Dream, Ego-CEVR.

### 6.2 Workshop-only keeps (weak venue)

| Title | Year | Workshop | Link | arXiv | Cites | Note |
|---|---|---|---|---|---|---|
| Look Before You Leap: GPT-4V in Robotic Vision-Language Planning (ViLa) | 2023 | VLMNM @ ICRA 2024 | [OpenReview](https://openreview.net/forum?id=n82dpqpa7J) | [2311.17842](https://arxiv.org/abs/2311.17842) | 265 | GPT-4V plans from images and replans after each step on a real Franka; the planner slice kept it as weak, the wrist slice found no venue |
| Interactive Robot Learning from Verbal Correction (OLAF) | 2023 | LangRob @ CoRL 2023 | [OpenReview](https://openreview.net/forum?id=5UEmvCmj7R) | [2310.17555](https://arxiv.org/abs/2310.17555) | 50 | Verbal correction → LLM relabels → policy update; real Franka with **wrist camera**. Two slices called it arXiv-only; the failure slice found the workshop record |
| Evaluating Uncertainty-based Failure Detection for Closed-Loop LLM Planners (KnowLoop) | 2024 | ICRA 2024 workshop | arXiv only | [2406.00430](https://arxiv.org/abs/2406.00430) | 22 | Adds confidence to Inner Monologue-style feedback, as Inner Monologue's future work asked |

Discarded workshop-only papers: RoboTool, PA-RL, GRS, RoboTwin (early), Conditional Multi-Stage Failure Recovery (section 7).

### 6.3 Peer-reviewed but below the citation bar (strong fit; your call)

| Title | Year | Venue · link | arXiv | Cites | Why it is close |
|---|---|---|---|---|---|
| Grounded Vision-Language Interpreter for Long-Horizon Bimanual TAMP (ViLaIn-TAMP) | 2025 | IROS 2026 · [IEEE](https://doi.org/10.1109/IROS61738.2026.11777487) (login) | [2506.03270](https://arxiv.org/abs/2506.03270) | 1 | Names its base (ViLaIn), adds a corrective loop from TAMP failures, dual UR5e with **wrist RealSense on each arm**; the planner slice kept it provisionally |
| PerceptTwin: Semantic Scene Reconstruction for Iterative LLM Planning and Verification | 2026 | ICRA 2026 · [IEEE](https://doi.org/10.1109/ICRA57385.2026.11696188) (OA per S2) | [2606.04226](https://arxiv.org/abs/2606.04226) | 0 | Auto-built sim twin for LLM and **human** plan verification; closest peer-reviewed match to SHRIMP's preview. Real robot not identified; human-verification gain reported as 18% (abstract) vs 8% (project page). Code: github.com/Velythyl/PerceptTwin |
| IKER: Real-to-Sim-to-Real with VLM-Generated Iterative Keypoint Rewards | 2025 | ICRA 2025 · [IEEE](https://doi.org/10.1109/ICRA55743.2025.11127585) (login) | [2502.08643](https://arxiv.org/abs/2502.08643) | 2 (likely a split S2 record) | VLM reward code → RL in a real-to-sim twin → real, with iterative re-specification (relevance 5); check Google Scholar and promote if ≥5 |
| DAHLIA | 2025 | IROS 2026 · [IEEE](https://doi.org/10.1109/IROS61738.2026.11777624) | [2503.21969](https://arxiv.org/abs/2503.21969) | 4 | Episodic plan–evaluate–replan code generation on real Franka and UR5e; one citation short |
| Vocal Sandbox | 2024 | CoRL 2024 | [2411.02599](https://arxiv.org/abs/2411.02599) | 9 | Spoken teaching and correction; below the 2024 bar of 15 |

### 6.4 Venue claims not yet confirmed, or relevance unverified

- **Accepted per arXiv comment, proceedings not found:** FailSafe (IROS 2026), PRIMO R1 (ECCV 2026), Hide-and-Seek (NeurIPS 2026; a virtual poster page exists), YUBI (CoRL 2026).
- **Venue from Semantic Scholar metadata only:** Ctrl-World and SimpleVLA-RL (ICLR 2026), Real-is-Sim (ICRA 2026), RialTo (RSS 2024), VLA-RL (IROS 2026), Interactive Language (RA-L 2023, DOI missing), ActiveUMI (ICRA 2026, arXiv ID unresolved).
- **Other venue questions:** PointVLA (RA-L 2026 from an OpenReview record), HybridVLA (two ICLR 2026 records), GraspVLA (PMLR v305 per the VLA slice; the sim slice could not confirm), FPC-VLA (Elsevier DOI not retrieved), REMAC (S2 says Pattern Recognition; unconfirmed; 13 cites), SPR "See, Plan, Rewind" ("CVPR Findings" status unclear; 10 cites), DREAM-VLA (an icml.cc/virtual/2025 page may be a workshop poster).
- **Venue and citations pass, but relevance unverified:** SaPaVe (CVPR 2026, 20 cites; wrist vs actuated-head camera unknown), GaussianGrasper (RA-L 2024, 128 cites; whether views come from a wrist camera unknown), Mobi-π and DSRL (CoRL 2025; content not checked), CodeDiffuser (RSS 2025, 12 cites; set aside by the wrist slice as out of slice, never evaluated by the planner slice).
- **Seed venues not verified by any notes file:** SayCan, PaLM-E, CLIPort (see their entries).

## 7. Discarded

| Title | Year | Reason |
|---|---|---|
| LLM-State | 2023 | arXiv/CoRR only; 25 cites, below 2023 bar |
| Instruct2Act | 2023 | arXiv-only; one-shot code, simulation only |
| Errors are Useful Prompts (CLAIRify) | 2023 | No venue; syntax verifier for a chemistry DSL, not manipulation feedback |
| Creative Robot Tool Use with LLMs (RoboTool) | 2023 | Workshop-only; open-loop plans |
| Socratic Models | 2022 | ICLR 2023, but robot part is a small open-loop CLIPort demo |
| Demo2Code | 2023 | NeurIPS 2023; open-loop, games/simulation only |
| EmbodiedGPT | 2023 | End-to-end embodied model without closed-loop skill planning |
| Robot Learning in the Era of Foundation Models (survey) | 2023 | Survey, not a system |
| Grounded Decoding | 2023 | NeurIPS 2023; token-level grounding, no execution loop |
| PhysObjects (Physically Grounded VLMs) | 2023 | ICRA 2024; no execution feedback loop |
| CoPa | 2024 | IROS 2024, 188 cites, but open-loop; superseded by OmniManip |
| MOKA | 2024 | RSS 2024, 211 cites, wrist ZED-mini, but open-loop per stage (borderline; revisit for VLM keypoint grounding) |
| RoboCodeX | 2024 | ICML 2024; open-loop code generation |
| SayPlan | 2023 | CoRL 2023; building-scale navigation, arm not central |
| LaMMA-P | 2024 | ICRA 2025; AI2-THOR multi-agent, not an arm, not closed-loop |
| LIMP (Verifiably Following Complex Robot Instructions) | 2024 | ICRA 2025; LTL translation, navigation-heavy |
| DELTA | 2024 | ICRA 2025; open-loop, mostly simulation |
| LLM-GROP | 2025 | IJRR 2025; plans placement once, no feedback |
| MomaGraph | 2025 | ICLR 2026; mainly representation/dataset/benchmark (borderline) |
| Grounding LMs with Semantic Digital Twins | 2025 | ICRA 2026, but ALFRED only and 2 cites |
| Beyond Failure Recovery: Engagement-Aware HITL | 2026 | RSS 2026, 1 cite; caregiving engagement, not an arm planner |
| Recover (neuro-symbolic) | 2024 | IROS 2024; AI2-THOR only, no arm |
| Real-Time Anomaly Detection and Reactive Planning with LLMs | 2024 | RSS 2024; quadrotor/vehicle domains |
| FIPER | 2025 | NeurIPS 2025; IL-only runtime monitor, no language/VLM |
| FAIL-Detect | 2025 | RSS 2025; IL-only runtime monitor, no language/VLM |
| "Task Success" is not Enough | 2024 | COLM 2024; benchmark study, not a system |
| Inference-Time Policy Steering (ITPS) | 2024 | ICRA 2025; sketch/point steering, no language |
| Contrastive λ-Repformer | 2024 | CoRL 2024; offline predictor, 13 cites (below bar) |
| PhyCritic | 2026 | CVPR 2026; general physical-AI judge, not a robot system |
| Counterfactual VLA | 2025 | Autonomous driving |
| MILE | 2025 | ICRA 2025; intervention learning without language |
| REX | 2024 | DIS 2024; HCI design study (useful background for SHRIMP's failure-explanation future work) |
| RoboVLMs | 2024 | Nat. Mach. Intell., but an empirical design study, not a system (good background reference) |
| PA-RL | 2024 | Workshop-only |
| MimicGen / DexMimicGen / SkillMimicGen | 2023–24 | No language stage; demo-multiplication engines |
| Holodeck | 2023 | CVPR 2024; navigation scene generation |
| ManiSkill3 | 2024 | Simulator/benchmark, arXiv-only |
| RoboVerse | 2025 | RSS 2025; platform/benchmark |
| RoboCasa | 2024 | RSS 2024; simulation benchmark |
| GenManip | 2025 | CVPR 2025; benchmark |
| SIMPLER | 2024 | CoRL 2024, 716 cites; real-to-sim *evaluation* benchmark (worth citing as the standard sim proxy) |
| URDFormer | 2024 | RSS 2024; real deployment not confirmed; covered by ACDC/Articulate-Anything |
| Real2Code | 2024 | ICLR 2025; reconstruction-focused, weak pipeline fit |
| RoboTwin (early) | 2024 | ECCV workshop; superseded |
| Re³Sim; SplatSim | 2025; 2024 | 3DGS real-to-sim data tools, no language stage |
| CyberDemo | 2024 | CVPR 2024; no LLM |
| Sim-and-Real Co-Training | 2025 | RSS 2025; training recipe, no plan stage |
| DemoGen | 2025 | RSS 2025; synthetic demo editing |
| ArticuBot | 2025 | RSS 2025; no language stage |
| Scalable Real2Sim | 2025 | IROS 2025; asset-generation component |
| DreamGen | 2025 | CoRL 2025; world model as data source, no preview stage |
| HumanoidGen | 2025 | NeurIPS 2025; humanoid, sim-focused |
| SGFT; SimLauncher | 2025 | Sim-guided real RL, no language stage (SimLauncher also 10 cites) |
| GRS | 2024 | CVPR workshop only |
| RoboPearls | 2025 | ICCV 2025, 4 cites (below bar) |
| PhyPlan | 2024 | arXiv-only, 6 cites |
| Real-Time Verification of Embodied Reasoning | 2025 | arXiv-only, 7 cites |
| Real2Render2Real | 2025 | No dynamics simulation; venue not confirmed |
| AntiGrounding | 2025 | arXiv-only, 0 cites; abstract has unresolved placeholders |
| PRISM | 2026 | Lab-protocol twin, not arm manipulation; 1 cite |
| DROID | 2024 | Dataset, not a system |
| Visual Dexterity; DextrAH-G; DextrAH-RGB | 2022–24 | Fixed external cameras, no language |
| HumanPlus; Humanoid Policy ~ Human Policy | 2024–25 | Humanoid head cameras, not arm wrist systems |
| EgoVLA; EgoBridge; EgoHumanoid; EgoVerse | 2025–26 | Head-egocentric human data or datasets, not wrist systems |
| Phantom | 2025 | Human-video editing; no wrist camera |
| Vision in Action; Look, Focus, Act; AV-ALOHA | 2024–25 | Active non-wrist cameras, no language |
| Learning to Look Around; DISaM | 2024 | Low citations; neck/head cameras |
| RoboPanoptes | 2025 | Whole-body cameras, no language |
| Multi-View Masked World Models; Real-World Robot Learning with Masked Visual Pre-training | 2022–23 | Representation learning, not systems |
| CodeDiffuser | 2025 | Set aside as out of the wrist slice; not re-evaluated (see 6.4) |
| Unlocking Generalization via Modularity and Scale | 2025 | PhD thesis; cite ManipGen/PSL instead |
| FastUMI-100K | 2025 | Dataset, arXiv-only |
| Merging and Disentangling Views in Visual RL | 2025 | Low citations; multi-view RL study |
| Lang2LTL | 2023 | Navigation, not arm manipulation |
| Enabling Waypoint Generation with LLMs and Mixed Reality | 2024 | arXiv-only, 9 cites (good concept: AR preview before a real UR arm) |
| Don't Yell at Your Robot | 2024 | arXiv-only, 4 cites |
| From Vague Instructions to Task Plans | 2025 | arXiv-only, 1 cite |
| Evaluating Human Trust in LLM-Based Planners | 2025 | arXiv-only, no robot |
| AmbiK | 2025 | ACL 2025, text dataset, no robot (useful clarification benchmark) |
| Conditional Multi-Stage Failure Recovery for Embodied Agents | 2025 | Workshop; TEACh simulation, no arm |
| LLM-Based Speech Interface for Robot-Assisted Feeding | 2024 | UIST adjunct demo; cite VoicePilot |
| Regal et al. AR plan review | 2023 | Not LLM-based |
| LM-Nav; LLM-MCTS | 2022–23 | Set aside by the HITL slice (no human role) and not kept by any other slice; LM-Nav is navigation |

## 8. Gaps and observations

**No verified wrist-camera-only VLA with simulation and correction exists in the peer-reviewed set.** Every kept language system that uses a wrist camera also uses a head, base or third-person view (Hi Robot, π0, π0.5, DexGraspVLA, FOREWARN, ViFailback, COME-robot, ManipGen). The two candidates for a wrist-only VLA, RDT2 (ICML 2026) and YUBI (CoRL 2026), are trained on wrist-only UMI-style data, but RDT2's deployment camera is unverified and YUBI's wrist-only claim and venue both come from snippets or arXiv comments. Neither has a simulation or correction stage. The wrist-only systems that do close a loop (RUM, CAP) use a verifier-and-retry loop without LLM planning. Meanwhile, a 2026 counter-trend (ActiveVLA, FoveaVLA, MV-UMI) argues the fixed wrist camera is itself a limitation, while one 2026 arXiv study finds that a head view adds nothing when large-FoV wrist cameras see the task.

**Human preview and editing in a digital twin is almost unoccupied.** The automatic version is well populated (SIMPACT, Prompting with the Future, PRoC3S, LLM3, Blox-Net), but none of those puts a human editor in the loop. The human-preview designs are SHRIMP (UIST 2026), Alchemist (HRI 2024, RViz/Gazebo preview, small study) and PerceptTwin (ICRA 2026, 0 citations, real robot unconfirmed). The most SHRIMP-like design found, an industrial Unity3D twin with human inspection and re-verification, is arXiv-only with 0 citations.

**Corrections are rarely remembered.** DROC (retrieval memory), YAY Robot and RT-H (fine-tune on corrections) and LMPC (fine-tune for teachability) carry corrections to later tasks; SHRIMP does not. That is a concrete "named base + fix" opportunity.

**Multi-turn instruction degradation is barely studied in embodied settings.** REI-Bench (ICLR 2026) is the only embodied paper found that measures it, and it is simulation-only with a mobile household agent, no arm. No peer-reviewed robotic-arm paper measures how an LLM/VLM planner degrades across re-prompting turns, which is exactly how SHRIMP users interact.

**Rigorous user studies on real arms are rare.** SHRIMP (35), RoboCritics (18), BRIDGE (18), VoicePilot (11) and Alchemist (10) are the only kept systems with formal studies; ML-venue papers almost never run one.

**Items a second research round should verify:**
- Seed venues and citation counts for SayCan, PaLM-E and CLIPort (CLIPort may be CoRL 2021, outside the window).
- Real-robot validation for VLM-TAMP, ReflectVLM, Introspective Planning, CollabVLA, FailSafe, ROS-LLM, Merlo et al., ImageInThat, PerceptTwin, Ctrl-World and UniSim.
- The Language to Rewards conflict: real arm (planner and sim slices) versus arm results in simulation only (HITL slice).
- Camera setups marked "?" or "(mem)", most urgently CAP, YUBI, RDT2 deployment, F3RM mount, OneTwoVLA, MolmoAct, RoboMonkey and Code-as-Monitor.
- Paper-level links for entries with only a volume page or "not resolved" (most ICLR OpenReview forums; CoRL 2024 GenSim2, ACDC, TRANSIC; RSS 2024 DrEureka, RialTo; CVPR 2026 ActiveVLA), and missing DOIs for Interactive Language, CollabVLA, PointVLA, FPC-VLA, UMI-on-Air, ActiveUMI and FailSafe.
- IKER's citation count (likely a split record) and the 2026 near-misses (ViLaIn-TAMP, PerceptTwin, DAHLIA) after a few more months of citations.
- The unscreened failure-recovery titles from citation graphs (Guardian, Failure Detection with Zero-Shot Error Correction (RA-L), Self-Corrective Task Planning by Inverse Prompting (ICRA 2025), Robotic Task Ambiguity Resolution (IROS 2025), Mixed-Initiative Dialog, Steerable VLA Policies and others) and the un-searched HRI venues (CHI 2024–26, RO-MAN, THRI).
- The "cited by" lists of OpenVLA, RT-2 and π0 were not traversed exhaustively, so further 2026 VLA follow-ups may exist.

## 9. Adjacent literature: multi-turn LLM degradation

| Paper | Venue status | Cites (S2, 2026-11-26) | Relevance |
|---|---|---|---|
| LLMs Get Lost In Multi-Turn Conversation (Laban et al.), [arXiv 2505.06120](https://arxiv.org/abs/2505.06120) | **Peer-reviewed: ICLR 2026 poster** ([ICLR page](https://iclr.cc/virtual/2026/poster/10009146)) | 618 | Text-only. An underspecified instruction spread over turns drops performance by 39% on average across six tasks, mostly as higher unreliability; models that take a wrong turn early rarely recover |
| MultiChallenge (Sirdeshmukh et al.), arXiv 2501.17399 | **Peer-reviewed: Findings of ACL 2025** (per S2) | 219 | Text-only multi-turn conversation benchmark |
| LLMs Get Lost in Evolving User Intent (Tack, Laban, Neville), [arXiv 2607.20734](https://arxiv.org/abs/2607.20734) | **arXiv-only** as of 2026-11-26 | 19 | Text-only; high uptake for a 4-month-old preprint |
| REI-Bench: Can Embodied Agents Understand Vague Human Instructions in Task Planning?, arXiv 2505.10872 | **ICLR 2026** (per arXiv page) | 9 | **The only embodied measurement found.** Placing the instruction at the end of a multi-turn dialogue lowered LLaMA3.1-8B+SayCan success from 57.7% to 46.9%; implicit references cut success by up to 36.9% ([arXiv HTML](https://arxiv.org/html/2505.10872v3)). AI2-THOR/ALFRED only, no arm |
| Multi-IF; EvolIF (arXiv 2511.03508); "When Attention Closes" (arXiv 2605.12922) | Venue not verified | — | Other text-only multi-turn instruction-following benchmarks |

Supporting HRI and trust work (not arm systems): **Understanding LLM-powered Human-Robot Interaction** (Kim, Lee, Mutlu; HRI 2024, [ACM](https://doi.org/10.1145/3610977.3634966), arXiv 2401.03217, 247 cites; same lab as SHRIMP); **LLM-Driven Robots Risk Enacting Discrimination, Violence, and Unlawful Actions** (Int. J. Social Robotics 2025, [Springer](https://doi.org/10.1007/s12369-025-01301-x), 55 cites; a safety argument for human plan verification); **LaMI** (CHI EA 2024 late-breaking work, [ACM](https://doi.org/10.1145/3613905.3651029), 105 cites; extended abstract only). Language to Rewards and LMPC (both in the main list) support multi-turn correction but do not measure degradation.
