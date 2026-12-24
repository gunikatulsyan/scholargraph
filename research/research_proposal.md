# ScholarGraph: Initial Research Proposal

**Working title:** An Agentic Knowledge Discovery and Decision-Support Framework for Scientific Literature

**Status:** Draft for literature review and refinement  
**Version:** 0.1

## 1. Problem statement

Scientific research questions often require a researcher to connect evidence scattered across papers, datasets, methods, and disciplines. Conventional keyword search and standard vector-based retrieval can help locate relevant passages, but may not explicitly represent relationships among concepts or support multi-step evidence synthesis.

Agentic systems may decompose complex questions into subtasks and coordinate retrieval or analysis. However, adding agents does not automatically improve reliability: it can also introduce unsupported claims, duplicated work, inconsistent reasoning, higher latency, and greater computational cost.

This project will investigate whether combining structured scientific knowledge with controlled agent workflows improves evidence-grounded retrieval and decision support, and under what conditions any improvement is worth the added complexity.

## 2. Proposed research question

**Primary question**

Can a knowledge-graph-augmented agentic system improve evidence-grounded information retrieval and decision support for complex scientific research tasks compared with conventional RAG baselines?

**Subquestions**

1. Does graph-augmented retrieval improve evidence coverage and retrieval quality over vector-only retrieval?
2. Do agentic workflows improve performance on multi-step research questions compared with a single-pass system?
3. How accurately can the system connect generated statements and recommendations to supporting source passages?
4. What trade-offs arise in latency, cost, robustness, and system complexity?
5. Which task types benefit from graph structure and agent coordination, and which do not?

## 3. Research objectives

- Review research on RAG, graph-based retrieval, knowledge representation, multi-agent systems, and decision support.
- Define a bounded benchmark of multi-step scientific literature questions.
- Build a provenance-aware representation of papers, concepts, methods, datasets, and claims.
- Implement comparable retrieval and reasoning baselines.
- Evaluate answer quality, evidence grounding, citation correctness, and decision quality.
- Analyse failure cases and identify conditions where the proposed architecture helps or harms.

## 4. Proposed contribution

The intended contribution is an empirical evaluation and reproducible prototype, not simply an application that combines existing AI libraries.

Potential contributions, subject to literature review:

- A benchmark and evaluation protocol for evidence-grounded multi-step literature tasks.
- A provenance-aware graph-plus-vector retrieval pipeline.
- A controlled comparison of single-pass, graph-augmented, and agentic approaches.
- An analysis of reliability and efficiency trade-offs in agent-assisted research decision support.

The novelty of these contributions is not yet established. It must be assessed against prior work before making a novelty claim.

## 5. Experimental approach

Compare at least the following system conditions:

- **B0 — Conventional search/RAG:** semantic retrieval followed by a single response-generation step.
- **B1 — Graph-augmented RAG:** semantic retrieval combined with graph traversal or graph-based context expansion.
- **B2 — Agentic retrieval:** a bounded agent workflow using the same underlying retrieval sources.
- **P — Proposed system:** graph-augmented retrieval with a controlled agent workflow and explicit evidence verification.

Keep models, source corpus, prompts where applicable, and evaluation questions as consistent as possible across conditions. Document unavoidable differences.

## 6. Evaluation dimensions

- **Retrieval:** precision@k, recall@k, and nDCG where relevance labels are available.
- **Answer quality:** correctness and completeness assessed against a documented rubric.
- **Evidence grounding:** proportion of factual claims supported by retrieved source passages.
- **Citation quality:** citation precision, citation coverage, and whether cited passages actually support the associated claims.
- **Decision support:** quality against predefined criteria, with human assessment where appropriate.
- **Efficiency:** latency, token usage, and estimated inference cost.
- **Robustness:** consistency under paraphrased questions, incomplete evidence, and retrieval noise.

No single metric will be treated as a complete measure of research quality.

## 7. Scope and constraints

The initial study should focus on a bounded scientific domain and a manageable corpus. The domain and corpus will be selected after the literature review and dataset feasibility assessment.

The first version will not attempt to:
- prove that a research gap is genuinely novel;
- replace expert peer review;
- autonomously conduct or publish scientific research;
- cover every academic discipline;
- make high-stakes decisions without human review.

## 8. Risks

- **False novelty:** apparent gaps may already be addressed in literature not present in the corpus.
- **Citation hallucination:** generated claims may be linked to irrelevant or non-supporting sources.
- **Benchmark leakage:** evaluation questions or answers may occur in model training data.
- **Evaluation subjectivity:** research quality and decision quality require carefully designed rubrics.
- **Agent overhead:** multi-agent coordination may increase cost without improving outcomes.
- **Corpus bias:** source coverage, language, venue, and publication date may skew findings.

## 9. Immediate next steps

1. Conduct a structured literature search and maintain a related-work matrix.
2. Verify the exact scope and expectations of the target Aalto research topics.
3. Select a narrow scientific domain and lawful, accessible corpus.
4. Define task categories, annotation guidelines, and evaluation rubrics.
5. Freeze the primary research question and hypotheses.
6. Implement the simplest baseline before adding graph and agent components.

## 10. References

No references are listed yet. Add only papers that have been located, read, and checked for bibliographic accuracy. Track DOI or stable publisher links, the research question, method, dataset, findings, limitations, and relevance to this project in the literature review.
