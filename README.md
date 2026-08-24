# Ontology-Enriched GraphRAG: A Case Study in Portuguese Geoscience Question Answering

**Authors:** T. R. da Rocha, J. Netto, K. Becker  
**Affiliations:** Universidade Federal do Rio Grande do Sul (UFRGS), Brazil; Instituto Federal do Rio Grande do Sul (IFRS), Brazil  
**Venue:** Symposium on Knowledge Discovery, Mining and Learning (KDMiLe 2026)

## Abstract

Retrieval-Augmented Generation (RAG) significantly enhances Large Language Models (LLMs) in Question-Answering (QA) tasks. However, traditional text-based retrieval may prove insufficient in specialized domains, such as geoscience, where critical information is highly interconnected and distributed across complex concepts, relations, and interpretative descriptions. While Graph-based Retrieval-Augmented Generation (GraphRAG) addresses part of this limitation by structuring evidence into entity-relation graphs, it remains susceptible to terminological inconsistencies, synonyms, and domain-specific variants. To bridge this gap, this paper presents a controlled empirical study evaluating ontology-enriched GraphRAG for Portuguese geoscience QA. We systematically compared four generation strategies: \textit{LLM-only}, textual RAG, standard GraphRAG, and ontology-enriched GraphRAG. The ontology-driven approach grounds text-extracted entities in formal reference ontologies using a cascading matching strategy that starts with embedding-based semantic similarity, followed by URI-based, label-based, and alternative-label-based matching. Evaluated across semantic, lexical, contextual, and graph-level metrics, our results confirm that external retrieval is indispensable, as retrieval-based strategies outperform the \textit{LLM-only} baseline. Textual RAG achieved the strongest lexical overlap, while ontology-enriched GraphRAG achieved the highest \textit{Correctness}, \textit{Completeness}, and \textit{Contextual Recall}. GraphRAG provided stronger grounding and question alignment, as reflected by higher \textit{Faithfulness} and \textit{Answer Relevancy}. Beyond these answer- and context-level gains, the most substantial effect of ontology enrichment was structural, driving a substantial expansion in graph semantic coverage, graph size, and matching rate. These findings suggest that ontology grounding acts primarily as a powerful enabling mechanism for semantic representation; however, its impact on answer quality depends on retrieval, subgraph selection, and prompt construction.

## Repository Scope

This repository is intended to centralize the research artifacts associated with the paper, including:

- the main paper;
- the supplementary material;
- links to the GitHub repositories containing the implementation used in the study.

## Contents

### Paper

- [Paper.pdf](./Paper.pdf) — full paper manuscript.

### Supplementary Material

- [Supplementary-material.pdf](./Supplementary-material.pdf) — additional experimental results and methodological details, including extended tables and algorithmic descriptions of the complete experimental pipeline.

## Code Repositories

The software artifacts associated with this study are distributed across the following repositories:

| Repository                                                       | Role in the project                                                                                                                                                        |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [cognee-server](https://github.com/tiagoriosrocha/cognee-server) | Backend repository where the full processing pipeline is executed and processing outputs are stored, including the question-level graphs generated during the experiments. |
| [cognee-viewer](https://github.com/tiagoriosrocha/cognee-viewer) | Front-end application used to manage and monitor experiment executions.                                                                                                    |
| [llm-as-judge](https://github.com/tiagoriosrocha/llm-as-judge)   | Evaluation repository responsible for running the assessment workflows and computing all reported metrics.                                                                 |

## Artifact Organization

Together, these repositories support the full experimental workflow reported in the paper:

1. `cognee-server` executes the retrieval, graph construction, ontology matching, and answer-generation pipeline.
2. `cognee-viewer` provides the interface for managing runs and inspecting execution status.
3. `llm-as-judge` performs the evaluation procedures used to assess model outputs and derive the reported metrics.

## Citation

If you use these materials, please cite the corresponding paper:

> T. R. da Rocha, J. Netto, and K. Becker. _Ontology-Enriched GraphRAG: A Case Study in Portuguese Geoscience Question Answering_. 36ª Brazilian Conference on Intelligent Systems (BRACIS) - Symposium on Knowledge Discovery, Mining and Learning (KDMiLe). 2026.
