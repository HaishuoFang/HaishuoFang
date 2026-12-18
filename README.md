# Haishuo Fang

PhD researcher at [UKP Lab, TU Darmstadt](https://www.informatik.tu-darmstadt.de/ukp/) · [Google Scholar](https://scholar.google.com/citations?user=psk6FooAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/haishuo-fang-62321b160/) · [Email](mailto:fanghaishuo@outlook.com)

I train LLM agents with reinforcement learning and evaluate whether their actions match user intent. I’m the first author of ProReviewer, InferAct, and DARA. My research asks how agents can verify a scientific claim before writing a review or catch a mistake before clicking “Buy now.”

## ProReviewer · Training agents to investigate scientific claims

**[Replay a peer review →](https://ukplab.github.io/arxiv2026-ProReviewer/)** Pick any of five papers and trace each review comment back to the evidence the agent recorded.

ProReviewer uses a structured log to decide what to read next, track unanswered questions, and verify claims. We released the supervised fine-tuning and reinforcement learning pipeline, along with a CLI skill you can run without a GPU.

[Code](https://github.com/UKPLab/arxiv2026-ProReviewer) · [Preprint](https://arxiv.org/abs/2606.13349) · [Dataset](https://huggingface.co/datasets/UKPLab/ProReviewer-Dataset)

## InferAct · Detecting mistakes before execution

InferAct infers what goal an agent appears to be pursuing and alerts the user when it conflicts with their request. In experiments on three tasks, we saw **up to 20% improvement in macro-F1** over baselines for detecting misaligned actions.

[EMNLP 2025 paper](https://aclanthology.org/2025.emnlp-main.12/) · [Code](https://github.com/UKPLab/emnlp2025-inferact)

## DARA · Answering questions over knowledge graphs

DARA breaks complex questions into smaller steps and maps them to knowledge graph queries.

[Findings of ACL 2024 paper](https://aclanthology.org/2024.findings-acl.203/) · [Code](https://github.com/UKPLab/acl2024-DARA) · [Model](https://huggingface.co/UKPLab/dara-mistral-7b) · [Dataset](https://huggingface.co/datasets/UKPLab/dara)

## Open-source contributions

| Project | My contribution | Repo stars |
| --- | --- | :---: |
| [**Harbor**](https://github.com/harbor-framework/harbor) | I built the [FinanceAgent adapter](https://github.com/harbor-framework/harbor/pull/267) and developed its [**LLM-as-a-judge evaluator**](https://github.com/harbor-framework/harbor/blob/f9480c8ac68bed55e91ebe9a35527edbedbd5151/adapters/financeagent/template/tests/run_test.py). It checks financial answers against references, allows for rounding differences, and explains each verdict. The oracle solution passed all 50 public validation tasks. | [![Harbor stars](https://img.shields.io/github/stars/harbor-framework/harbor?style=flat-square&color=EAB54D)](https://github.com/harbor-framework/harbor/stargazers) |
| [**arxiv2md**](https://github.com/timf34/arxiv2md) | I added an [ar5iv fallback](https://github.com/timf34/arxiv2md/pull/4) and [fixed table extraction](https://github.com/timf34/arxiv2md/pull/5) for arXiv-to-Markdown conversion. | [![arxiv2md stars](https://img.shields.io/github/stars/timf34/arxiv2md?style=flat-square&color=EAB54D)](https://github.com/timf34/arxiv2md/stargazers) |
| [**UKP-SQuARE**](https://github.com/UKP-SQuARE/square-core) | I built a [knowledge graph QA skill](https://github.com/UKP-SQuARE/square-core/pull/428) and [added support for multiple graphs](https://github.com/UKP-SQuARE/square-core/pull/445) with Virtuoso. [ACL 2023 demo](https://aclanthology.org/2023.acl-demo.55/) | [![UKP-SQuARE stars](https://img.shields.io/github/stars/UKP-SQuARE/square-core?style=flat-square&color=EAB54D)](https://github.com/UKP-SQuARE/square-core/stargazers) |
| [**CARE**](https://github.com/UKPLab/CARE) | I designed and integrated an LLM-as-a-judge grading pipeline for a collaborative reading platform with **2,000+ users**. | [![CARE stars](https://img.shields.io/github/stars/UKPLab/CARE?style=flat-square&color=EAB54D)](https://github.com/UKPLab/CARE/stargazers) |

**Harbor Adapters and Harbor-Mix** · NeurIPS 2026, Evaluations & Datasets  
Our work brings multiple benchmarks into a common framework for evaluating agents at scale.
