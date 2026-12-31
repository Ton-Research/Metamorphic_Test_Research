# 蜕变测试工具调研

[English](../Open_Source_Metamorphic_Testing_Tools_and_Frameworks.md) | **简体中文**

> 2026-12-25 核对。依据项目仓库、配置文件和论文整理，未在本地安装或复现实验。

蜕变测试（Metamorphic Testing，MT）通过多次执行之间应满足的关系来发现异常。这种关系称为**蜕变关系（Metamorphic Relation，MR）**。例如，打乱整数列表的顺序后再升序排序，两次排序结果应当相同。

## 项目速查

| 项目名称 | 仓库 | 主要实现语言 | 测试对象与核心功能 | 能否测试其他语言的程序 | 论文与技术报告 |
| --- | --- | --- | --- | --- | --- |
| GeMTest | [GitHub](https://github.com/tum-i4/gemtest) | Python | 将手写 MR 展开为 pytest 用例，测试函数、命令行程序和模型 | 可以。用 Python 包装外部程序或调用语言桥接接口 | [ICSE Companion 2025](https://doi.org/10.1109/ICSE-Companion66252.2025.00020) |
| GenMorph | [GitHub](https://github.com/jonayerdi/genmorph) | Java、Python | 用遗传编程为 Java 方法搜索 MR，评估误报和变异得分 | 公开实现面向 Java 方法。Python 负责组织实验 | [TSE 2024](https://doi.org/10.1109/TSE.2024.3407840) |
| MR-Scout | [GitHub](https://github.com/MR-Scout/MR-Scout.github.io) | Java | 分析已有单元测试，提取、参数化并筛选 MR | 公开实现解析 Java 测试源码，移植需适配语法和断言 | [TOSEM 2024](https://doi.org/10.1145/3656340) |
| LLMorph | [GitHub](https://github.com/steven-b-cho/llmorph) | Python | 变换自然语言输入，检查大语言模型在 NLP 任务上的一致性 | 通过模型接口测试，未提供通用程序测试接口 | [ICSME 2025](https://doi.org/10.1109/ICSME64153.2025.00025)<br>[ASE 2025](https://doi.org/10.1109/ASE63991.2025.00385) |
| Gotten | [GitHub 组织](https://github.com/g0tten) | Java（Eclipse 插件） | 根据领域模型生成测试环境，搜索后续用例并评估 MR | 可以。通过 Java `Processor` 接入模拟器或外部 API | [IST 2023](https://doi.org/10.1016/j.infsof.2023.107164)<br>[MODELS Companion 2023](https://doi.org/10.1109/MODELS-C59198.2023.00021)<br>[SLE 2021](https://doi.org/10.1145/3486608.3486904)<br>[IST 2026](https://doi.org/10.1016/j.infsof.2026.108150) |
| MDPMorph | [GitHub](https://github.com/jiapeng-li-se/MDPMorph) | Python | 测试深度强化学习智能体，比较动作、轨迹和奖励 | 需适配 Python 环境和策略接口，未见通用多语言支持 | [ISSRE 2025](https://doi.org/10.1109/ISSRE66568.2025.00028)<br>[ASE 2025](https://doi.org/10.1109/ASE63991.2025.00381) |
| AgentAssay | [GitHub](https://github.com/qualixar/agentassay) | Python | 对智能体工作流做蜕变检查、轨迹分析和统计回归测试 | 可封装外部智能体，需将执行轨迹转换为框架格式 | [arXiv 2026](https://arxiv.org/abs/2603.02601) |
| StaAgent | [GitHub](https://github.com/yorkueecsuser/StaAgent) | Python（框架入口）、Java（测试程序） | 多个智能体根据检测规则生成种子程序和语义等价变体，比较静态分析器的告警是否一致 | 论文仅验证 Java，覆盖 SpotBugs、SonarQube、Error Prone、Infer 和 PMD | [arXiv 2025](https://arxiv.org/pdf/2507.15892) |
