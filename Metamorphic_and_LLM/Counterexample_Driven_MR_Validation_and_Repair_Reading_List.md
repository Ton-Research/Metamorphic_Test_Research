# Automated Validation and Repair of LLM-Generated Metamorphic Relations Using Counterexample Feedback

**English** | [简体中文](./CN/反例驱动的蜕变关系验证与修复-论文清单.md)

This research focuses on metamorphic relations (MRs) that large language models (LLMs) generate for conventional software. When a test fails, can we identify missing conditions in the relation and revise it automatically while preserving its ability to detect real defects?

This reading list is organized by research question. The first paragraph of each entry summarizes the paper. The **reading questions** and the proposed experiment at the end suggest directions for research. These notes draw on public abstracts and available full texts. The experiments have not been replicated. For background, see [Section 6.1 of the survey on bidirectional empowerment](https://arxiv.org/html/2605.13898v1#S6.SS1).

## Reading Guide

| Paper | Main research focus | Relevance to this project |
|---|---|---|
| [01 · MR-Coupler](#paper-01) | LLM-generated metamorphic tests | Compare validation and filtering methods |
| [02 · MARS](#paper-02) | MRs for scientific software | Study how execution evidence guides revisions |
| [03 · LLM-generated counterexamples](#paper-03) | Dynamically inferred program specifications | Design experiments on counterexample generation and feedback |
| [04 · PROBE](#paper-04) | Property-based testing | Identify relations weakened by repair |
| [05 · SVPrompt-MR](#paper-05) | MRs identified by LLMs | Establish a self-verification baseline |
| [06 · GenMorph](#paper-06) | MRs for Java methods | Evaluate both false positives and false negatives |
| [07 · GAssert](#paper-07) | Assertions in Java programs | Adapt objectives for automated repair |
| [08 · MemoRIA](#paper-08) | Equivalence of method sequences | Validate candidates and remove duplicates |
| [09 · The Gotten workflow](#paper-09) | MRs and follow-up test inputs | Distinguish input generation errors from errors in the relation |
| [10 · Repository context and MR refinement](#paper-10) | MRs for augmented reality applications | Compare reasoning from context with execution feedback |

**If time is limited, read 01 → 02 → 03 → 04 first.** Start with how existing methods filter tests, then study how to revise MRs and actively search for counterexamples. Finally, check whether a repair weakens the test.

<a id="paper-01"></a>

## 01 · MR-Coupler | Reducing false positives

[MR-Coupler: Automated Metamorphic Test Generation via Functional Coupling Analysis](https://arxiv.org/abs/2604.10126) · Xu et al. · FSE 2026 · [DOI](https://doi.org/10.1145/3808213)

The authors identify functionally related pairs of methods in source code, use an LLM to generate metamorphic tests, and validate candidates through test amplification and mutation analysis. They report a 44% detection rate across 50 real-world defects. This figure measures defect detection and gives no estimate of the MR repair success rate.

**Reading question**  
Which tests does validation filter out? Starting with the same candidates, how many additional distinct defects can we find by attempting to repair rejected tests instead of discarding them?

<a id="paper-02"></a>

## 02 · MARS | Refining MRs iteratively

[Model Assisted Refinement of Metamorphic Relations for Scientific Software](https://faculty.sites.iastate.edu/mcohen/files/inline-files/MARS_2025_pre-print.pdf) · Stevens et al. · ICSE-NIER 2025 · [DOI](https://doi.org/10.1109/ICSE-NIER66352.2025.00012)

This vision paper starts with general relations and dynamic analysis results. The authors use model checking to identify missing input-output patterns, collect more execution data, and ask domain experts to revise the relations. They demonstrate three iterations on a scientific computing library. Model checking here is a formal method, and experts still exercise judgment.

**Reading question**  
What evidence does each iteration add? Which questions can program execution or specification checks resolve, and which require domain knowledge?

<a id="paper-03"></a>

## 03 · LLM-generated counterexamples | Falsifying candidate specifications

[Improving Dynamic Specification Inference with LLM-Generated Counterexamples](https://arxiv.org/abs/2604.10761) · Balestra et al. · arXiv, 2026

The authors ask an LLM to generate tests that might violate inferred program assertions, then add the new examples to the dynamic analysis. They distinguish two uses of counterexamples, filtering out invalid assertions and inferring specifications again. To adapt this approach to MRs, generate a follow-up input that satisfies the transformation constraints for a given source input and check the two outputs together.

**Reading question**  
With a fixed execution budget, can input pairs generated for a specific MR expose missing boundary conditions faster than random pairs?

<a id="paper-04"></a>

## 04 · PROBE | Detecting overly weak repairs

[Beyond Superficial Tests: Adversarial Refinement for Reliable Property-Based Testing](https://aclanthology.org/2026.findings-acl.683/) · Li et al. · Findings of ACL 2026

PROBE constructs faulty implementations that pass the current property checks, revealing behaviors the tests miss. This work on property-based testing complements paper 03. PROBE searches for faulty implementations that evade detection, while paper 03 searches for inputs that falsify assertions.

**Reading question**  
If a repair adds preconditions that exclude every difficult case, can previously detectable faulty implementations reveal this regression?

<a id="paper-05"></a>

## 05 · SVPrompt-MR | Which errors can self-verification resolve?

[SVPrompt-MR: An LLM-Based Metamorphic Relation Identification Method with Self-Verification Mechanism](https://doi.org/10.1109/APSEC66846.2025.00055) · Huang et al. · APSEC 2025 · [Method description in the survey](https://arxiv.org/html/2605.13898v1#S5.SS1)

The authors separate relation identification from verification and introduce structured prompts, domain-specific self-checks, and expert feedback. They report identifying all 44 MRs that experts found in the case study, plus 24 additional MRs. These coverage figures apply to that particular case.

**Reading question**  
With the model and candidates held fixed, which approach repairs preconditions most effectively — text-only self-verification, a failure notification, or a concrete input-output counterexample?

<a id="paper-06"></a>

## 06 · GenMorph | Balancing false positives and false negatives

[GenMorph: Automatically Generating Metamorphic Relations via Genetic Programming](https://arxiv.org/abs/2312.15302) · Ayerdi et al. · [IEEE TSE, 2024](https://ieeexplore.ieee.org/abstract/document/10542726) · [Code](https://github.com/jonayerdi/genmorph)

GenMorph uses genetic programming to search for MRs for Java methods, accounting for both false alarms and missed faults. The study covers data types including Booleans, numbers, and ordered sequences, making it useful for selecting small experimental subjects with clear semantics.

**Reading question**  
If two repairs eliminate all known false positives, can we choose between them using detection rates on held-out mutants and coverage of valid inputs?

<a id="paper-07"></a>

## 07 · GAssert | Rewriting existing assertions automatically

[GAssert: A Fully Automated Tool to Improve Assertion Oracles](https://arxiv.org/abs/2103.02901) · Terragni et al. · ICSE Demo 2021

GAssert starts with existing Java assertions and uses coevolutionary search to improve their expressions while balancing false positives, false negatives, and expression size. It handles individual program assertions. Applying it to MRs also requires a way to represent correspondences across executions.

**Reading question**  
Can we limit each iteration to changing one condition or comparison operator and record which input pairs receive a different verdict after the change?

<a id="paper-08"></a>

## 08 · MemoRIA | Validating candidates and eliminating redundancy

[Abstraction-Aware Inference of Metamorphic Relations](https://mpapad.github.io/publications/pdfs/metamorphic_relation_inference.pdf) · Nolasco et al. · 2024 · [DOI](https://doi.org/10.1145/3643747)

MemoRIA uses abstractions of object protocols to guide method sequence generation. It executes candidate sequences to check equivalence, then uses SAT analysis to eliminate redundant relations. Execution-based validation and logical redundancy elimination address separate problems.

**Reading question**  
Several MRs may become equivalent after repair. How much benefit remains when we count distinct behaviors or defects?

<a id="paper-09"></a>

## 09 · The Gotten workflow | Which part of a failing test needs repair?

[Towards metamorphic testing with LLM-based workflows: Metamorphic relation inference and follow-up test case generation](https://doi.org/10.1016/j.infsof.2026.108150) · Cañizares et al. · Information and Software Technology, 2026 · [Experimental materials](https://github.com/AI4MT/AI4MT-experiment)

The authors integrate MR inference and follow-up test generation into the Gotten framework and evaluate how iterative error correction affects follow-up test generation. A follow-up input that satisfies the transformation constraints confirms only that the generator met those requirements. The output relation still needs independent validation.

**Reading question**  
Can we check the input transformation before revising the MR to avoid weakening a correct relation because of a generator error?

<a id="paper-10"></a>

## 10 · Repository context and MR refinement | Can code reveal missing preconditions?

[Repository-Aware Metamorphic Relation Generation for Augmented Reality Applications using Large Language Models](https://arxiv.org/abs/2607.28775) · Bose et al. · arXiv, 2026

The authors compare different levels of repository context across 142 mobile augmented reality projects and use discussion among multiple agents to resolve conflicts between candidates. They manually evaluate a subset of relations and select five relations for a preliminary case study of executable tests.

**Reading question**  
When a counterexample exposes a missing precondition, which source best helps recover it — caller code, API documentation, or existing tests?

## Proposed Initial Experiment

**Research question**  
Given the same initial MRs and the same budgets for model calls and test executions, does providing concrete counterexamples yield more valid repairs than reporting failure alone while preserving input coverage and defect detection?

| Observation | Evidence to check first | Next step |
|---|---|---|
| The follow-up input violates the specified transformation. | Input constraints and transformation implementation | Fix the generator and rerun the test. |
| A valid input pair violates the MR on a trusted reference implementation. | Independent specifications, boundary conditions, and the scope of the reference implementation | Verify the evidence, then revise the relation or add preconditions. |
| The reference implementation passes, but the version under test violates the MR. | Version differences, reproduction records, and independent tests | Keep the relation and refer the test case for defect analysis. |
| A faulty implementation also passes the repaired MR. | Applicable inputs and detection records before and after repair | Check whether the relation is too weak or its scope too narrow. |
| Independent evidence is lacking. | Agreement across implementations and expert review findings | Mark the case as unconfirmed to avoid encoding a potential defect in the rule. |

Start with Java methods that operate on numbers or sequences and have clear specifications and trusted reference implementations. Apply four treatments to the same set of candidates. Compare direct filtering, LLM self-verification, failure-only feedback, and concrete counterexample feedback. Use the same number of repair rounds for the last two treatments to isolate the value of counterexample information from the benefit of additional calls.

Reserve inputs and defects for evaluation and exclude them from repair. Record the independently verified repair success rate, false positive rate, proportion of inputs satisfying the preconditions, mutant kill rate, number of real defects detected, and model call costs. If a relation excludes every held-out input, mark it as unevaluable. Finding no counterexample in a finite test suite does not prove that an MR holds for all inputs.
