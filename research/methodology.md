# ScholarGraph Research Methodology

**Status:** Provisional study protocol

## 1. Study design

A controlled comparative evaluation of retrieval and reasoning architectures on a bounded collection of scientific literature.

The study should isolate the contribution of:
1. vector retrieval;
2. graph-based context expansion;
3. agentic task decomposition;
4. evidence verification.

## 2. Corpus selection

Choose one bounded research domain after the literature review. Candidate selection criteria:

- sufficient volume of accessible scholarly material;
- stable identifiers and metadata;
- lawful access and clear reuse conditions;
- enough cross-paper relationships for graph retrieval to be meaningful;
- manageable corpus size for manual quality checks.

Record source, collection date, document identifiers, license/access conditions, exclusions, and preprocessing steps. Do not assume that publicly readable full text is automatically reusable.

## 3. Benchmark construction

Create a set of multi-step questions with categories such as:

- single-paper factual lookup;
- cross-paper comparison;
- method and dataset comparison;
- tracing relationships between concepts;
- evidence-based selection among alternatives.

For every question, maintain:
- question text and category;
- expected answer elements;
- relevant source documents and passages;
- acceptable alternative evidence;
- scoring rubric;
- annotation notes and adjudication status.

Use at least two annotators for a subset if feasible, and report agreement and disagreements. Avoid using generated answers as ground truth without independent review.

## 4. System conditions

| Condition | Retrieval and reasoning |
|---|---|
| B0 | Vector retrieval + single-pass generation |
| B1 | Vector retrieval + graph expansion + single-pass generation |
| B2 | Vector retrieval + bounded agent decomposition |
| P | Graph-augmented retrieval + bounded agents + evidence verification |

Use the same corpus and, where feasible, the same base model and generation settings. Record all differences.

## 5. Knowledge representation

Candidate node types:
- Paper
- Author
- Concept
- Method
- Dataset
- Task
- Claim

Candidate relationships:
- cites
- introduces
- evaluates
- uses_dataset
- addresses
- related_to
- supports
- contradicts

Store provenance for extracted relationships: source document, passage or section, extraction method, confidence, and review status. Distinguish explicit source statements from model-inferred relationships.

## 6. Agent workflow

Keep the workflow bounded and inspectable:

1. Planner converts a question into explicit subtasks.
2. Retriever gathers passages using vector search and graph context.
3. Analyst compares evidence and records supporting passages.
4. Verifier checks whether each material claim is supported.
5. Synthesizer produces an answer with traceable citations.

Set iteration limits, tool permissions, and stop conditions. Log each step. The verifier should be allowed to mark evidence as insufficient rather than force an answer.

## 7. Evaluation

Measure:
- retrieval precision@k, recall@k, and nDCG where labels permit;
- answer correctness and completeness using a predefined rubric;
- claim-level evidence support;
- citation precision and coverage;
- decision quality using predefined criteria and human assessment;
- latency, token use, and estimated cost;
- robustness across paraphrases and noisy or incomplete retrieval.

Use paired comparisons on the same questions. Report per-category results, aggregate results, uncertainty, and failure examples. Select statistical tests only after inspecting the data structure and study design.

## 8. Reproducibility

For every experiment, record:
- corpus snapshot and document IDs;
- code commit;
- model/provider and model version;
- prompts and configuration;
- embedding model and index parameters;
- graph construction version;
- random seeds where applicable;
- run date, runtime, token use, and cost;
- raw outputs and evaluation annotations, subject to licensing and privacy constraints.

## 9. Ablation studies

Remove one component at a time:
- no graph expansion;
- no agent decomposition;
- no verification step;
- vector-only retrieval.

This helps identify whether complexity contributes measurable value.

## 10. Limitations

Results on one corpus and task set may not generalize to other disciplines. Human evaluation can be subjective. Model updates and inaccessible training data complicate reproducibility. Graph extraction errors can propagate into downstream reasoning. These limitations should be reported explicitly.
