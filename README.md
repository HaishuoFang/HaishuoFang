# Haishuo Fang

PhD researcher at [UKP Lab, TU Darmstadt](https://www.informatik.tu-darmstadt.de/ukp/) · [Google Scholar](https://scholar.google.com/citations?user=psk6FooAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/haishuo-fang-62321b160/) · [Email](mailto:fanghaishuo@outlook.com)

I build **reliable and verifiable LLM agents** through reinforcement learning and evidence-grounded evaluation. My research focuses on scientific peer review, detecting misaligned actions before execution, and building infrastructure for agent evaluation.

## 🔬 Selected Research

### ProReviewer (arXiv 2026) · Evidence-driven scientific peer review

An **evidence-driven peer-review agent** that mirrors how human experts review papers — **investigating claims, gathering evidence, and verifying findings before forming judgments.**

**[Replay a peer review →](https://ukplab.github.io/arxiv2026-ProReviewer/)** Explore five papers and follow the agent’s investigation through its structured review log.

We released the supervised fine-tuning and reinforcement learning pipeline, along with a CLI skill you can run without a GPU.

[Code](https://github.com/UKPLab/arxiv2026-ProReviewer) · [Preprint](https://arxiv.org/abs/2606.13349) · [Dataset](https://huggingface.co/datasets/UKPLab/ProReviewer-Dataset)

### InferAct (EMNLP 2025) · Detecting misaligned actions before execution

InferAct infers what goal an agent appears to be pursuing and alerts the user when it conflicts with their request during runtime. In experiments on three tasks, we saw **up to 20% improvement in macro-F1** over baselines for detecting misaligned actions.

[Paper](https://aclanthology.org/2025.emnlp-main.12/) · [Code](https://github.com/UKPLab/emnlp2025-inferact)

### DARA (Findings of ACL 2024) · Question answering over knowledge graphs

DARA interleaves **task decomposition and schema grounding**. As it breaks a question into subtasks, the agent queries the graph for relevant relations and classes, then combines the resulting expressions into a single executable query.

[Paper](https://aclanthology.org/2024.findings-acl.203/) · [Code](https://github.com/UKPLab/acl2024-DARA) · [Model](https://huggingface.co/UKPLab/dara-mistral-7b) · [Dataset](https://huggingface.co/datasets/UKPLab/dara)

## 🛠️ Open-Source Contributions

| Project | My contribution | Repo stars |
| --- | --- | :---: |
| [**Harbor**](https://github.com/harbor-framework/harbor) | I built the FinanceAgent adapter and developed a reusable **LLM-as-a-judge evaluator**. | [![Harbor stars](https://img.shields.io/github/stars/harbor-framework/harbor?style=flat-square&color=EAB54D)](https://github.com/harbor-framework/harbor/stargazers) |
| [**arxiv2md**](https://github.com/timf34/arxiv2md) | I added an ar5iv fallback and fixed table extraction for arXiv-to-Markdown conversion. | [![arxiv2md stars](https://img.shields.io/github/stars/timf34/arxiv2md?style=flat-square&color=EAB54D)](https://github.com/timf34/arxiv2md/stargazers) |
| [**UKP-SQuARE**](https://github.com/UKP-SQuARE/square-core)<br>ACL 2023 Demo | I built a knowledge graph QA skill and added support for multiple graphs with Virtuoso. | [![UKP-SQuARE stars](https://img.shields.io/github/stars/UKP-SQuARE/square-core?style=flat-square&color=EAB54D)](https://github.com/UKP-SQuARE/square-core/stargazers) |
| [**CARE**](https://github.com/UKPLab/CARE) | I designed and integrated an LLM-as-a-judge grading pipeline for a collaborative reading platform with **2,000+ users**. | [![CARE stars](https://img.shields.io/github/stars/UKPLab/CARE?style=flat-square&color=EAB54D)](https://github.com/UKPLab/CARE/stargazers) |

**Harbor Adapters and Harbor-Mix** · NeurIPS 2026, Evaluations & Datasets  
Our work brings multiple benchmarks into a common framework for evaluating agents at scale.
