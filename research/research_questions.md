# Research Questions and Hypotheses

**Status:** Provisional — revise after the literature review.

## Primary research question

Can a knowledge-graph-augmented agentic system improve evidence-grounded retrieval and decision support for complex scientific research tasks compared with conventional RAG baselines?

## Research questions

| ID | Question | Evidence required |
|---|---|---|
| RQ1 | Does graph augmentation improve retrieval over vector-only retrieval? | Relevance-labelled retrieval benchmark |
| RQ2 | Does agent-based decomposition improve multi-step answer quality? | Controlled comparison against single-pass systems |
| RQ3 | Does explicit evidence verification improve citation support and factual grounding? | Claim-to-passage annotations and citation audit |
| RQ4 | What are the latency and cost trade-offs of graph and agent components? | Repeated runtime and usage measurements |
| RQ5 | Which question types benefit most or least from graph structure and agent coordination? | Results stratified by task category |

## Candidate hypotheses

These are hypotheses to test, not established facts.

- **H1:** Graph-augmented retrieval will improve evidence coverage on questions requiring relationships across multiple papers compared with vector-only retrieval.
- **H2:** Agentic task decomposition will improve answer completeness on selected multi-step tasks, but may increase latency and cost.
- **H3:** An explicit claim-verification step will improve citation support precision compared with generation without verification.
- **H4:** Improvements will vary by task type; graph and agent components will not necessarily help simple factual lookup tasks.

## Operational definitions

- **Evidence coverage:** the degree to which the answer's required factual elements are supported by retrieved source passages.
- **Citation support precision:** the fraction of audited citations that substantively support the claims to which they are attached.
- **Answer completeness:** the proportion of rubric-defined required elements present in an answer.
- **Decision quality:** performance against criteria defined before evaluation, assessed by a documented rubric.
- **Agent overhead:** additional latency, token use, and estimated cost introduced by agent coordination.

## Falsifiability and reporting

For each hypothesis, define the dataset, metric, comparison, and analysis before running the final experiment. Report confidence intervals or uncertainty where appropriate, include negative results, and avoid changing success criteria after observing results.
