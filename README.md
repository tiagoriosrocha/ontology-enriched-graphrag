# Ontology-Enriched GraphRAG: A Case Study in Portuguese Geoscience Question Answering

**Authors:** T. R. da Rocha, J. Netto, K. Becker  
**Affiliations:** Universidade Federal do Rio Grande do Sul (UFRGS), Brazil; Instituto Federal do Rio Grande do Sul (IFRS), Brazil  
**Venue:** Symposium on Knowledge Discovery, Mining and Learning (KDMiLe 2026)

## Abstract

Retrieval-Augmented Generation (RAG) improves Question Answering (QA) by providing external evidence to Large Language Models (LLMs). However, text-based retrieval may be limited in certain domains, where relevant information is often distributed across concepts, entities, and relations. This paper presents a controlled case study on Portuguese geoscience QA, comparing multiple LLM models, retrieval strategies, ontology matching strategies, and complementary evaluation criteria, including semantic, lexical, contextual, and graph-level metrics. The ontology-enriched configuration aligns textual entities with concepts from reference geoscience ontologies by combining matching with lexical and embedding-based semantic similarity. The results show that external retrieval is essential for this task. Textual RAG achieved the best overall answer quality in *Correctness*, *Completeness*, and lexical overlap, while GraphRAG achieved higher *Faithfulness*, indicating stronger grounding in retrieved evidence. Ontology enrichment produced modest gains in answer-level metrics, especially *Correctness*, *Completeness*, and *Contextual Relevancy*, but its strongest effect was structural, increasing graph size and matching rate. These findings suggest that ontology grounding improves the semantic representation used by GraphRAG, but answer quality still depends on object selection, subgraph filtering, prompt construction, and the model's ability to use domain concepts.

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

| Repository | Role in the project |
| --- | --- |
| [cognee-server](https://github.com/tiagoriosrocha/cognee-server) | Backend repository where the full processing pipeline is executed and processing outputs are stored, including the question-level graphs generated during the experiments. |
| [cognee-viewer](https://github.com/tiagoriosrocha/cognee-viewer) | Front-end application used to manage and monitor experiment executions. |
| [llm-as-judge](https://github.com/tiagoriosrocha/llm-as-judge) | Evaluation repository responsible for running the assessment workflows and computing all reported metrics. |

## Artifact Organization

Together, these repositories support the full experimental workflow reported in the paper:

1. `cognee-server` executes the retrieval, graph construction, ontology matching, and answer-generation pipeline.
2. `cognee-viewer` provides the interface for managing runs and inspecting execution status.
3. `llm-as-judge` performs the evaluation procedures used to assess model outputs and derive the reported metrics.

## Citation

If you use these materials, please cite the corresponding paper:

> T. R. da Rocha, J. Netto, and K. Becker. *Ontology-Enriched GraphRAG: A Case Study in Portuguese Geoscience Question Answering*. KDMiLe 2026.
