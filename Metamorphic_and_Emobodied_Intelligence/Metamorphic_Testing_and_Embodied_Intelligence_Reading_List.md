# Metamorphic Testing and Embodied Intelligence | Survey Reading List

**English** | [简体中文](./CN/蜕变测试与具身智能-综述清单.md)

As of December 29, 2026, this search of publicly available literature found no survey devoted exclusively to **metamorphic testing for embodied intelligence** that systematically covers perception, planning, and action execution. The two closest surveys take different approaches. **01** starts with robot testing. **02** focuses on metamorphic testing (MT) and limits its scope to autonomous driving. If you study robotic arms or embodied agents, start with 01 and then go straight to the three primary studies near the end of this list.

## Reading Guide

| No. | Survey | Relevance | What to read first |
|---|---|---|---|
| 01 | [Intelligent Robot Testing and Automation](#review-01) | Explicitly discusses metamorphic relations (MRs) | How to assess robot test outcomes |
| 02 | [Metamorphic Testing and Fuzzing in Autonomous Driving](#review-02) | MT is one of two main themes | How to combine scenario transformations with the search for anomalies |
| 03 | [How Metamorphic Testing and Large Language Models Support Each Other](#review-03) | Includes an embodied agent case study | Task success, actions, and trajectory costs |
| 04 | [Testing, Validation, and Verification of Robotic and Autonomous Systems](#review-04) | Background on robot testing | Systems under test, experimental settings, and evidence |
| 05 | [Automating Benchmark Construction for Embodied Intelligence](#review-05) | Background on evaluation design | Simulators, task generation, and metrics |
| 06 | [Testing Autonomous Driving Systems at Different Levels](#review-06) | Background from a related field | Module-level and system-level testing |
| Further reading | [Three Directly Relevant Primary Studies](#studies) | Spatial cognition, planning, and action execution | MRs you can implement in practice |

## 1. Surveys That Explicitly Discuss Metamorphic Testing

<a id="review-01"></a>

### 01 | Intelligent Robot Testing and Automation

[A Survey on Intelligent Robot Testing and Automation](https://ieeexplore.ieee.org/abstract/document/11662502) · Rengarajan et al. · IEEE AITest 2026 · [DOI](https://doi.org/10.1109/AITest70988.2026.00041)

This survey examines quality assurance for robots across three approaches: traditional testing, AI-assisted testing, and automated testing involving AI agents. It discusses how to use metamorphic relations when the expected output is unknown. Studies of driving scenarios, including DeepTest and DeepRoad, illustrate how to transform test inputs. Search the paper for `metamorphic relations` and `DeepRoad`.

**Reading question**  
When adapting transformations of driving images to tests on physical robots, which conditions must remain unchanged? As a thought exercise, consider a change in lighting. You would need to check that the target remains visible and that the sensors are still operating within their specified ranges.

<a id="review-02"></a>

### 02 | Metamorphic Testing and Fuzzing in Autonomous Driving

[A Review on Testing Approaches for Autonomous Driving Systems Based on Metamorphic Testing and Fuzzing Testing](https://doi.org/10.1002/smr.70119) · Sun et al. · Journal of Software: Evolution and Process, 2026, 38(5), e70119

The review compares the datasets, models, and simulators used in MT and fuzzing. It also discusses how to combine scenario search with test oracles. This is the most relevant survey for research on automatically generating follow-up scenarios. Adapting these methods to robotic manipulation requires rechecking the conditions governing contact, collisions, and reachability.

**Reading question**  
For each study, record separately how the researchers find challenging scenarios and how they decide whether a test has failed. Which methods only increase the frequency of anomalies, and which can also identify the relation that was violated?

<a id="review-03"></a>

### 03 | How Metamorphic Testing and Large Language Models Support Each Other

[Bidirectional Empowerment of Metamorphic Testing and Large Language Models: A Systematic Survey](https://arxiv.org/abs/2605.13898) · Zheng et al. · arXiv, 2026

This survey was covered earlier in the reading on large language models. Revisit [Section 4.2.5](https://arxiv.org/html/2605.13898v1#S4.SS2.SSS5), search for `NoD-DGMT`, and compare two criteria: whether the final task states are equivalent and how much the paths cost. Then read [Section 6.3](https://arxiv.org/html/2605.13898v1#S6.SS3) and [Section 6.4](https://arxiv.org/html/2605.13898v1#S6.SS4) to consider how to control for randomness and interactions among components.

**Reading question**  
Two runs both complete the task, but one takes a longer route. What constraints on starting positions, feasible paths, obstacles, and action costs would justify classifying the detour as a planning defect?

## 2. Background Surveys for Experimental Design

The following three surveys are included for their value in designing experiments. They fall outside the category of MT-specific surveys.

<a id="review-04"></a>

### 04 | Testing, Validation, and Verification of Robotic and Autonomous Systems

[Testing, Validation, and Verification of Robotic and Autonomous Systems: A Systematic Review](https://doi.org/10.1145/3542945) · Araujo, Mousavi, and Varshosaz · ACM TOSEM, 2023 · [Authors’ version (PDF)](https://kclpure.kcl.ac.uk/ws/portalfiles/portal/175185986/Testing_Robots_and_Autonomous_Systems_A_Literature_Survey_6.pdf)

This systematic review covers 195 studies and provides a foundation in robot testing. Use its taxonomy to record what each study tested, the experimental setting, and the evidence supporting its findings. Pay particular attention to the distinction between anomalies observed in simulation and defects reproduced on physical robots.

<a id="review-05"></a>

### 05 | Automating Benchmark Construction for Embodied Intelligence

[Intelligent Automation for Embodied Benchmark Construction: Pipelines, Embodiments, Simulators, and Trends](https://arxiv.org/abs/2606.12207) · arXiv, 2026

This survey covers task design, data collection and annotation, benchmark and metric generation, execution, and diagnostic feedback. It is useful for designing reproducible source and follow-up scenarios. For each simulator, record whether it can reset the initial state, vary one factor at a time, and export action trajectories and object states.

<a id="review-06"></a>

### 06 | Testing Autonomous Driving Systems at Different Levels

[A survey of testing automated driving system](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-025-41327-y) · Frontiers of Computer Science

This survey discusses testing at three levels: AI modules, firmware, and integrated systems. Its approach can inform fault localization experiments in embodied intelligence. One possible experiment is to hold perception outputs fixed, rerun only planning and control, and check whether an anomaly observed during end-to-end testing recurs.

<a id="studies"></a>

## 3. From Surveys to Three Primary Studies on Embodied Intelligence

Each study below proposes a specific method. The last column lists questions to check as you read.

| Level | Paper and link | Key idea | MR assumptions to check |
|---|---|---|---|
| Spatial cognition | [MetaSpace: Metamorphic Testing for Spatial Cognition in Embodied Agents](https://doi.org/10.1145/3798212) | Constructs tests from multimodal state information across space and time in actual execution traces to check the consistency of spatial cognition. | Are coordinate frames, viewpoints, and time points aligned? |
| Task planning | [Detecting Non-Optimal Decisions of Embodied Agents via Diversity-Guided Metamorphic Testing](https://arxiv.org/abs/2512.20083) | NoD-DGMT compares related scenarios to identify cases where agents complete a task but make unnecessarily costly decisions. | Is the follow-up plan still feasible in the source scenario, and are the costs directly comparable? |
| Action execution | [Metamorphic Testing of Vision-Language Action-Enabled Robots](https://arxiv.org/abs/2602.22579) | Uses five MRs based on two relation patterns to assess how input changes affect the trajectories of robots controlled by vision-language-action models. | When several trajectories can succeed, how can we distinguish acceptable variation from behavioral degradation? |

## 4. Connections to the Current Research Topic

Building on [counterexample-driven MR validation and repair](../Metamorphic_and_LLM/Counterexample_Driven_MR_Validation_and_Repair_Reading_List.md), a useful starting point is **how to distinguish invalid scenario transformations and random variation from genuine defects in an agent’s policy**.

Consider a hypothetical grasping task. If a robotic arm fails to grasp the target after a background object moves, first check whether the object now obscures the target or blocks the arm’s path. Then repeat both the source and transformed scenarios to estimate their respective success rates. If the original MR omitted the precondition that the target must remain unobstructed, add it and use an independent set of scenarios to check whether the repair excludes too many cases.

Report the proportion of valid scenarios retained, the false positive rate, and the detection rate for known defects together. A drop in the number of failures alone is insufficient evidence that the repair works.

---

**Search scope**  
The search drew on public paper pages, preprints, and accessible full texts. Search terms included `metamorphic testing`, `embodied agents`, `robot testing`, `vision-language-action`, `autonomous driving`, `survey`, `systematic review`, and related Chinese terms. Entries 02 and 06 rely primarily on the publishers’ abstracts. This selective reading list does not reflect an exhaustive screening of bibliographic databases.
