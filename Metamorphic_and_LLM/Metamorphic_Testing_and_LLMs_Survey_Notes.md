# Reading Notes on Metamorphic Testing and Large Language Models

**English** | [简体中文](./CN/论文研读-蜕变测试与大模型-综述.md)

## Paper Index

- [01 | Bidirectional Empowerment of Metamorphic Testing and Large Language Models: A Systematic Survey](#paper-01)

<a id="paper-01"></a>

## 01 | Bidirectional Empowerment of Metamorphic Testing and Large Language Models: A Systematic Survey

### Paper Details

- **Title** — Bidirectional Empowerment of Metamorphic Testing and Large Language Models: A Systematic Survey
- **Authors** — Zheng Zheng, Zenghui Zhou, Yinwang Xu, Daixu Ren, and Tsong Yueh Chen
- **Version** — These notes cover arXiv v1, dated May 12, 2026.
- **Links** — [Abstract](https://arxiv.org/abs/2605.13898) | [Full text](https://arxiv.org/html/2605.13898v1)
- **Study type** — Systematic literature review covering 93 studies. The search cutoff was April 30, 2026.
- **Keywords** — Metamorphic testing (MT), metamorphic relations (MRs), large language models (LLMs), the test oracle problem, and test automation.
- **Summary** — The survey organizes the field around two complementary uses of these techniques. **MT assesses the reliability of LLMs, and LLMs automate the MT workflow.** Its main contributions are a taxonomy of the research and a synthesis of the evidence. The authors do not propose a new unified testing algorithm.

### Research Framework and Main Topics

When an LLM prompt has no single correct answer, metamorphic testing can reveal potential problems by checking whether the model’s responses to related inputs satisfy an expected relation. Conversely, LLMs can extract candidate metamorphic relations from requirements, documentation, and code to help testers generate executable test cases.

```mermaid
flowchart LR
    T(["How MT and LLMs<br/>support each other"])
    T --> A("MT for LLMs<br/>Evaluate language models with MT")
    T --> B("LLMs for MT<br/>Automate MT with language models")

    A --> A1("Define the test objective<br/>Check consistency and conformance to requirements<br/>Assess capabilities and understand behavior")
    A1 --> A2("Select a test scenario<br/>Hallucinations · Fairness · Robustness · Code generation<br/>RAG · Multi-turn dialogue · Agents")

    B --> B1("Identify candidate metamorphic relations (MRs)<br/>Extract MRs from requirements, documentation, code, or tests<br/>Validate the relations and their preconditions")
    B1 --> B2("Generate executable tests<br/>Construct source and follow-up inputs<br/>Implement input transformations and relation checks")

    A2 --> C("Run the tests<br/>Check whether outputs or<br/>behaviors satisfy the MR")
    B2 --> C
    C --> D("Analyze the causes<br/>of MR violations")
    D --> E("Improve the tests or<br/>the system under test")
    E -.->|Retest| C

    classDef title fill:#20304A,stroke:#20304A,color:#FFFFFF,font-weight:bold
    classDef blue fill:#2656A0,stroke:#2656A0,color:#FFFFFF,font-weight:bold
    classDef sky fill:#EFF5FF,stroke:#88ACE1,color:#193D73
    classDef teal fill:#096B62,stroke:#096B62,color:#FFFFFF,font-weight:bold
    classDef mint fill:#E9F8F3,stroke:#70B7A7,color:#124F48
    classDef loop fill:#FFF5DF,stroke:#D9A44C,color:#70410C
    class T title
    class A blue
    class A1,A2 sky
    class B teal
    class B1,B2 mint
    class C,D,E loop
    linkStyle default stroke:#8494AB,stroke-width:1.5px
```

**How should we interpret the feedback loop?** When an output violates an MR, first check that the relation applies and that the input transformation worked as intended. Then decide whether to change the test or the system under test.

### Main Findings and Challenges

The first two columns summarize the challenges in Section 6 of the survey. I developed the questions in the final column to compare subsequent papers. They are separate from the authors’ own assessment criteria.

| Challenge | Core issue and consequences | Questions for evaluating subsequent papers |
|---|---|---|
| **MR validity** | LLMs may generate invalid relations. Input transformations may also change the meaning of a task, leading to false positives. | Are the MR’s preconditions explicit? Did the authors validate both the relation and the transformation? Did they confirm that reported failures reflect real defects? |
| **Randomness and reproducibility** | A single violation may reflect random variation, making its cause difficult to establish reliably. | Did the authors repeat runs and report failure rates or statistical uncertainty? Did they record the model version, sampling parameters, and environment? |
| **Data contamination and shared biases** | Transformed examples may still resemble training data. Models that generate and judge tests may share biases, undermining confidence in the evaluation. | Did the authors examine data sources and potential overlap with training data? Did they control the diversity of transformations or evaluate across model families? |
| **Test scope for complex systems** | Agent failures can involve states, actions, and execution processes. Comparing response text alone can miss them. | Did the authors check states, execution traces, or final outcomes? Did they cover interactions across turns and between components? |
| **Cost and industrial feasibility** | Generating, executing, and judging tests consume resources. The benefits may fall short of the costs. | Did the authors report call counts, runtime, or human effort? Did they compare defects detected per unit of cost? |
| **Standardization and comparability** | Differences in taxonomies, datasets, and metrics make methods difficult to compare. | Are the metrics and experimental settings clearly defined? Did the authors use comparable baselines and provide materials for replication? |

### My Assessment and Follow-Up Questions

The following points are my interpretation of the paper. The authors have not established them as findings.

- **Usefulness** — The survey provides an overview of the field and a starting point for finding relevant studies. Assessing individual methods still requires examining the experiments in the original papers.
- **Evaluation priorities** — Alongside the number of MRs generated, compare their validity, preconditions, false positive rates, defect detection capabilities, and the human effort required.
- **Potential research questions** — How can we independently validate LLM-generated MRs? How can we distinguish random variation from reproducible defects? How should we define relations between agent states across multiple turns?

For each subsequent methods paper, record **system under test → MR source and preconditions → input transformation → output assessment → experimental baselines and metrics → limitations**. Pay particular attention to how the authors establish that a transformation is valid and how they confirm that an observed inconsistency reflects a real defect.
