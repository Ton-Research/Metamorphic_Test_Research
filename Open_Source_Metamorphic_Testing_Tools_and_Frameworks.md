# Open-Source Metamorphic Testing Tools and Frameworks

**English** | [简体中文](./Open_Source_Metamorphic_Testing_Tools_and_Framework_CN.md)

> Last checked on December 25, 2026. This review draws on project repositories, configuration files, and research papers. The tools were not installed locally, and the experiments were not replicated.

Metamorphic testing (MT) detects anomalies by checking whether multiple executions satisfy an expected relationship called a **metamorphic relation (MR)**. For example, sorting a list of integers in ascending order should produce the same result whether or not the list is shuffled beforehand.

## Project Comparison

| Project | Repository | Main implementation languages | Test targets and core features | Can it test programs written in other languages? | Papers and technical reports |
| --- | --- | --- | --- | --- | --- |
| GeMTest | [GitHub](https://github.com/tum-i4/gemtest) | Python | Turns manually written MRs into pytest cases for functions, command-line programs, and models. | Yes. Use a Python wrapper to invoke an external program or call it through a language bridge. | [ICSE Companion 2025](https://doi.org/10.1109/ICSE-Companion66252.2025.00020) |
| GenMorph | [GitHub](https://github.com/jonayerdi/genmorph) | Java, Python | Uses genetic programming to search for MRs for Java methods and evaluates false positives and mutation scores. | The public implementation targets Java methods. Python orchestrates the experiments. | [TSE 2024](https://doi.org/10.1109/TSE.2024.3407840) |
| MR-Scout | [GitHub](https://github.com/MR-Scout/MR-Scout.github.io) | Java | Analyzes existing unit tests to extract, parameterize, and filter MRs. | The public implementation parses Java test source code. Porting requires adapting the parser and assertion handling. | [TOSEM 2024](https://doi.org/10.1145/3656340) |
| LLMorph | [GitHub](https://github.com/steven-b-cho/llmorph) | Python | Transforms natural language inputs to check the consistency of large language models across NLP tasks. | Tests models through their interfaces. It provides no general-purpose interface for testing programs. | [ICSME 2025](https://doi.org/10.1109/ICSME64153.2025.00025)<br>[ASE 2025](https://doi.org/10.1109/ASE63991.2025.00385) |
| Gotten | [GitHub organization](https://github.com/g0tten) | Java (Eclipse plug-in) | Generates test environments from domain models, searches for follow-up test cases, and evaluates MRs. | Yes. A Java `Processor` can connect to simulators or external APIs. | [IST 2023](https://doi.org/10.1016/j.infsof.2023.107164)<br>[MODELS Companion 2023](https://doi.org/10.1109/MODELS-C59198.2023.00021)<br>[SLE 2021](https://doi.org/10.1145/3486608.3486904)<br>[IST 2026](https://doi.org/10.1016/j.infsof.2026.108150) |
| MDPMorph | [GitHub](https://github.com/jiapeng-li-se/MDPMorph) | Python | Tests deep reinforcement learning agents by comparing actions, trajectories, and rewards. | Requires adapters for the Python environment and policy interfaces. The review found no general cross-language support. | [ISSRE 2025](https://doi.org/10.1109/ISSRE66568.2025.00028)<br>[ASE 2025](https://doi.org/10.1109/ASE63991.2025.00381) |
| AgentAssay | [GitHub](https://github.com/qualixar/agentassay) | Python | Performs metamorphic checks, trace analysis, and statistical regression testing on agent workflows. | External agents can be wrapped if their execution traces are converted to the framework’s format. | [arXiv 2026](https://arxiv.org/abs/2603.02601) |
| StaAgent | [GitHub](https://github.com/yorkueecsuser/StaAgent) | Python (framework entry point), Java (test programs) | Uses multiple agents to generate seed programs and semantically equivalent variants based on detection rules, then checks whether static analyzers issue consistent warnings. | The paper evaluates only Java programs, using SpotBugs, SonarQube, Error Prone, Infer, and PMD. | [arXiv 2025](https://arxiv.org/pdf/2507.15892) |
