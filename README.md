# A Systematic Review of LLM-Based Related Work Generation

<p align="center">
  <a href="#-review-methodology"><img alt="Review Methodology" src="https://img.shields.io/badge/Review_Methodology-475569?style=for-the-badge"></a>
  <a href="#-included-studies"><img alt="Included Studies" src="https://img.shields.io/badge/Included_Studies-475569?style=for-the-badge"></a>
  <a href="#-synthesis-of-research-gaps"><img alt="Research Gaps" src="https://img.shields.io/badge/Research_Gaps-475569?style=for-the-badge"></a>
  <a href="./data"><img alt="Extracted Data" src="https://img.shields.io/badge/Extracted_Data-2563eb?style=for-the-badge"></a>
</p>

This repository presents the supporting materials and findings of a systematic review examining **Large Language Model (LLM)-based pipelines for related work generation**. The review investigates how existing approaches formulate and implement the task, the extent to which they support scholarly literature review writing, and the research gaps that remain.

The review adopts a PRISMA-informed methodology with two stages of snowballing and identifies **11 distinct pipelines** published between 2023 and 2026. Its findings provide an empirical basis for examining the limitations of existing approaches and opportunities for advancing computational support for literature review writing.

## 📖 Repository Organisation

The repository is organised around the following sections.

| Section | Description |
|---|---|
| [Overview](#-overview) | Introduces the scope and purpose of the systematic review. |
| [Task Definition](#-task-definition) | Defines related work generation and its constituent subtasks. |
| [Review Methodology](#-review-methodology) | Describes the PRISMA-informed study selection process and eligibility criteria. |
| [Included Studies](#-included-studies) | Summarises the 11 reviewed pipelines and their characteristics. |
| [Synthesis of Research Gaps](#-synthesis-of-research-gaps) | Presents nine research gaps derived from the systematic analysis. |
| [Repository Materials](#-repository-materials) | Identifies supporting research materials and analyses. |

## 🔍 Overview

Related work generation is a computational task concerned with producing a scholarly account of prior research relevant to a target scientific paper. Recent LLM-based approaches have extended the automation of this task through retrieval, information processing, synthesis, and text generation.

However, **related work generation is narrower than the broader process of literature review writing**, which also involves identifying relevant literature, determining what should be discussed, organising evidence, critically interpreting findings, and iteratively developing the scholarly narrative.

The review therefore examines existing pipelines across their task formulations, approaches, datasets, user interaction mechanisms, automatic and human evaluation methodologies, reported limitations, and ethical considerations.

The findings indicate that existing pipelines primarily approach related work generation as a Natural Language Processing (NLP) task and provide only partial support for the broader scholarly process.

## 🎯 Task Definition

Following [Hoang and Kan (2010)](https://aclanthology.org/C10-2049/), related work generation is defined as the task of automatically producing the related work section of a scientific paper. Given a **target paper** and a **set of cited papers**, the objective is to identify relevant prior studies and generate a coherent, contextualised account of their contributions in relation to the target paper.

The target paper provides the research context, while the cited papers constitute the source material used to construct the related work section.

The task comprises three subtasks, summarised below.

| Subtask | Description |
|---|---|
| **Relevant Document Identification** | Determine which papers from the provided collection should be included in the related work section. |
| **Salient Aspect Identification** | Identify the information within those papers that is most relevant to the topics addressed in the target paper. |
| **Topic-Biased Related Work Generation** | Produce a structured, multi-document synthesis organised according to a hierarchical topic representation. |

Throughout this review, the term **pipeline** refers to the workflow proposed by a study, comprising one or more processing stages. It is preferred to *system* or *tool* because none of the reviewed studies presents a complete implementation of the broader literature review writing process.

## 🔬 Review Methodology

The review followed the **Preferred Reporting Items for Systematic Reviews and Meta-Analyses (PRISMA)** methodology ([Page et al., 2021](https://doi.org/10.1016/j.ijsu.2021.105906)) to support transparency and reproducibility.

Rather than using keyword-based database searches as the primary identification strategy, the review adopted **two-stage snowballing**, using three existing surveys on related work generation as its starting point: [Li and Ouyang (2022)](https://arxiv.org/abs/2201.01880), [Justitia and Wang (2022)](https://doi.org/10.1109/ISITIA56226.2022.9855331), and [Li and Ouyang (2024)](https://arxiv.org/abs/2404.11588).

The first stage involved forward snowballing from the surveys and their primary studies. The second stage applied backward and forward snowballing to the nine studies retained following full-text screening. Both stages used [Semantic Scholar](https://www.semanticscholar.org/), with a [custom API script](https://zenodo.org/records/11154875) supporting the consistent retrieval of references and citations.

### Study Selection Process

The following flow diagram illustrates the identification, screening, eligibility assessment, and inclusion of studies across the two snowballing stages.

![PRISMA flow diagram showing the two-stage snowballing process and inclusion of 11 related work generation pipelines](./images/PRISMA_Flowchart.webp)

Overall, the review identified **11 distinct related work generation pipelines**, comprising nine studies selected during the first stage and two additional studies identified during the second stage.

The review was initially conducted on **5 July 2026** and subsequently updated until the end of September 2026. No additional studies were identified during this update.

### Eligibility Criteria

The selection process applied predefined inclusion and exclusion criteria during both title and abstract screening and full-text assessment, as summarised below.

| Type | Criterion | Description |
|---|---|---|
| Inclusion | IC1 | Studies implementing LLMs for related work generation. |
| Inclusion | IC2 | Studies focusing on the related work generation process, including retrieval methods only when implemented as part of a related work generation pipeline. |
| Inclusion | IC3 | Studies published in English. |
| Exclusion | EC1 | Editorials, tutorials, theory-based papers, posters, abstracts, and blogs. |
| Exclusion | EC2 | Studies lacking sufficient methodological description or evaluation. |

Title and abstract screening was conducted by the first author, while full-text eligibility assessment involved the first author and the other authors. Ambiguous cases were discussed until consensus was reached.

To ensure rigorous reporting, the first author carefully examined the included studies and their associated repositories. When relevant information was unclear or unavailable, the corresponding authors of the reviewed studies were contacted to request clarification or additional information.

## 📚 Included Studies

The systematic review identified **11 distinct pipelines**, represented by 12 publications. The two LitLLM publications were considered a single study because they describe the same pipeline, with the 2024 publication introducing the toolkit and the 2025 publication presenting its more comprehensive evaluation.

The following table provides an overview of the included studies, including publication year, code availability, supported workflow stages, and stated purpose.

| Reference | Paper title | Year | Code availability | Stages | Purpose |
|---|---|---|---|---|---|
| [Shi et al. (2023)](https://aclanthology.org/2023.findings-emnlp.385/) | Towards a Unified Framework for Reference Retrieval and Related Work Generation | 2023 | No | Retrieval, Generation | Not mentioned |
| Agarwal et al. ([2024](https://arxiv.org/abs/2402.01788), [2025](https://mlanthology.org/tmlr/2025/agarwal2025tmlr-litllms/)) | LitLLM: A Toolkit for Scientific Literature Review; LitLLMs, LLMs for Literature Review: Are we there yet? | 2024, 2025 | Yesᵃ | Retrieval, Generation | Draft |
| [Li and Ouyang (2025)](https://aclanthology.org/2025.coling-main.73/) | Explaining Relationships Among Research Papers | 2025 | Yesᵇ | Generation | Not mentioned |
| [Martin-Boyle et al. (2024)](https://arxiv.org/abs/2402.12255) | Shallow Synthesis of Knowledge in GPT-Generated Texts: A Case Study in Automatic Related Work Composition | 2024 | No | Generation | Draft |
| [Li et al. (2025)](https://aclanthology.org/2025.coling-main.244/) | ChatCite: LLM Agent with Human Workflow Guidance for Comparative Literature Summary | 2025 | No | Generation | Draft |
| [Liu et al. (2025)](https://aclanthology.org/2025.findings-acl.366/) | Select, Read, and Write: A Multi-Agent Framework of Full-Text-based Related Work Generation | 2025 | No | Generation | Draft |
| [Ma et al. (2025)](https://doi.org/10.1016/j.eswa.2025.127226) | Refinement and Revision in Academic Writing: Integrating Multi-source Knowledge and LLMs with Delta Feedback | 2025 | No | Generation | Draft |
| [Beger and Henneking (2025)](https://arxiv.org/abs/2503.23229) | Citegeist: Automated Generation of Related Work Analysis on the arXiv Corpus | 2025 | Yesᶜ | Retrieval, Generation | Not mentioned |
| [Zhang et al. (2025d)](https://doi.org/10.1145/3711896.3737028) | LitFM: A Retrieval Augmented Structure-aware Foundation Model For Citation Graphs | 2025 | Yesᵈ | Retrieval, Generation | Not mentioned |
| [Zhang et al. (2025g)](https://doi.org/10.1609/aaai.v39i24.34796) | Mixture of Knowledge Minigraph Agents for Literature Review Generation | 2025 | No | Generation | Not mentioned |
| [Li and Ouyang (2026)](https://aclanthology.org/2026.findings-acl.1815/) | GRASP: Graph-Reasoning Aided Survey Planning for High-Fidelity Related Work Generation | 2026 | Yesᵉ | Generation | Not mentioned |

The superscript references indicate the publicly available code and associated resources.

| Reference | Resource |
|---|---|
| ᵃ | [https://litllm.github.io/](https://litllm.github.io/) |
| ᵇ | [https://github.com/jacklxc/RelatedWorkRegeneration](https://github.com/jacklxc/RelatedWorkRegeneration) |
| ᶜ | [https://github.com/chenneking/citegeist](https://github.com/chenneking/citegeist) |
| ᵈ | [https://doi.org/10.5281/zenodo.15510767](https://doi.org/10.5281/zenodo.15510767) |
| ᵉ | [https://github.com/LVenum/related_work_generation](https://github.com/LVenum/related_work_generation) |

The descriptive characteristics of the 11 pipelines are summarised below.

| Publicly available code | Combining retrieval and generation | Explicitly intended to produce a draft |
|---|---|---|
| **5/11** | **4/11** | **5/11** |

These findings highlight differences in reproducibility, workflow coverage, and stated design purpose. In particular, six studies did not explicitly identify the intended purpose of the generated related work section, which complicates evaluation in relation to intended use.

## 🧭 Synthesis of Research Gaps

The systematic review identified **nine research gaps** representing a higher-level synthesis of the limitations identified across the reviewed studies, rather than merely describing the limitations reported by individual studies.

The synthesis draws on the analysis of task formulations, proposed approaches, datasets, user interaction mechanisms, automatic and human evaluation methodologies, reported limitations, and ethical considerations.

The following table summarises the identified research gaps and their corresponding research needs.

| Research gap | Identified limitations | Research needs |
|---|---|---|
| **1. Reproducibility** | Important methodological details were not consistently reported, limiting transparency, reproducibility, independent validation, and fair comparison. | Improve methodological reporting by providing sufficient implementation details, experimental settings, and supporting resources. |
| **2. Task Formulation** | Existing formulations do not explicitly represent how researchers develop literature reviews before writing begins, including what should be discussed, how the review should be organised, and what writing style should be adopted. Most pipelines assume that relevant reference papers are already available. | Broaden task formulations to better reflect the literature review writing process and support end-to-end related work generation. |
| **3. Approaches** | Existing approaches are primarily formulated from an NLP perspective, focusing on improving generation pipelines rather than explicitly modelling the literature review writing process. | Develop approaches that explicitly model the literature review writing process while supporting adaptation to different research contexts. |
| **4. Datasets and Experimental Validation** | Differences in datasets and evaluation settings limit comparability. The predominance of Computer Science datasets limits evidence of applicability to other research domains. The influence of LLM pre-training knowledge and reference paper availability remains insufficiently understood. | Investigate the applicability of existing approaches across research domains and the effects of pre-training knowledge and reference paper availability on the validity and interpretation of experimental results. |
| **5. User Interaction** | Existing pipelines provide limited pre-generation interaction and devote little attention to post-generation interaction, despite the inherently iterative nature of literature review writing. | Improve support for human involvement throughout the iterative development of related work sections. |
| **6. Automatic Evaluation** | Differences in task formulations, inputs, objectives, and evaluation settings complicate comparisons. LLM-as-a-judge approaches frequently lack sufficient methodological reporting and justification of evaluation criteria. | Develop transparent, reproducible, and task-specific automatic evaluation methodologies. |
| **7. Human Evaluation** | Only seven of the eleven studies conducted human evaluation. Differences in evaluation criteria, assessment methods, evaluator backgrounds, and reporting practices limit comparability. Qualitative analysis of participant feedback is also limited. | Develop more rigorous and methodologically consistent human evaluation to better understand generated related work quality and improve support for literature review writing. |
| **8. Scalability and Computational Constraints** | Computational costs, memory requirements, and limited LLM context windows constrain the processing of long documents and large collections of reference papers. | Develop approaches that maintain generation quality while improving computational efficiency and scalability. |
| **9. Ethical Considerations** | Ethical issues are generally discussed as individual concerns rather than as an integrated framework for system design, evaluation, and deployment. | Incorporate ethical considerations throughout the development lifecycle, from system design to evaluation and deployment. |

### Implications for Related Work Generation

Overall, the systematic review demonstrates that **existing LLM-based related work generation pipelines provide only partial support for the broader requirements of literature review writing**.

Although existing pipelines provide computational support for processing source information and generating related work text, their capabilities do not encompass the broader scholarly process through which researchers develop literature review sections.

Collectively, the nine research gaps indicate that existing pipelines are formulated primarily as NLP tasks rather than explicitly modelling the broader literature review writing process.

The detailed rationales and supporting evidence underpinning the identified research gaps are provided in [**Appendix B**](./Appendices/Appendix_B.pdf).

## 📂 Repository Materials

The repository provides access to supporting research materials associated with the systematic review.

The following directories contain the supporting materials.

| Directory | Description |
|---|---|
| [Appendices](./Appendices) | Supporting research materials associated with the systematic review. |
| [data](./data) | Information extracted from the 11 studies included in the systematic review. |
| [images](./images) | Original PRISMA flowchart illustrating the two-stage study selection process. |
