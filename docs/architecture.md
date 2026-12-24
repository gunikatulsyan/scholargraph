# ScholarGraph — Initial Architecture

**Status:** Conceptual architecture; implementation choices are not frozen.

## Design goal

Build an inspectable research system in which each material output can be traced to source documents and passages. Keep research logic separate from the user interface and make experimental components replaceable.

## Logical flow

```text
Scholarly sources
      |
      v
Ingestion and normalization
      |
      v
Document store ---- Metadata and provenance
      |
      +--------------------+
      |                    |
      v                    v
Embedding pipeline    Entity/relationship extraction
      |                    |
      v                    v
Vector index          Knowledge graph
      |                    |
      +---------+----------+
                |
                v
        Retrieval coordinator
                |
                v
        Bounded agent workflow
        - plan subtasks
        - retrieve evidence
        - analyse and compare
        - verify claims
                |
                v
        Evidence-linked response
                |
                v
        Evaluation and run logs
```

## Proposed modules

| Module | Responsibility |
|---|---|
| Ingestion | Import permitted metadata and documents; normalize identifiers |
| Parsing | Extract sections, passages, tables, and references where feasible |
| Extraction | Identify entities and candidate relationships with provenance |
| Graph store | Persist entities, relationships, and source references |
| Vector store | Index passage embeddings for semantic retrieval |
| Retrieval | Combine vector search and graph traversal |
| Orchestration | Execute bounded, logged research subtasks |
| Verification | Audit claims against retrieved passages |
| Decision support | Compare alternatives using explicit criteria and evidence |
| Evaluation | Run benchmark cases and calculate metrics |

## Key data principles

- Every paper and passage should have a stable internal identifier.
- Every extracted graph relationship should retain its source and extraction provenance.
- Inferred relationships must be distinguishable from explicitly stated relationships.
- Generated claims should link to the passages that support them.
- Missing or contradictory evidence should be represented, not silently discarded.

## Initial API concepts

These are conceptual interfaces, not implemented endpoints:

- `POST /documents/ingest`
- `GET /documents/{document_id}`
- `POST /research/query`
- `GET /research/runs/{run_id}`
- `GET /graph/neighborhood`
- `POST /evaluation/runs`

## Architecture decisions still open

- Graph database versus a simpler relational representation for the first experiment.
- Vector database versus a local FAISS index.
- Hosted versus local language models.
- Agent framework versus a small custom orchestrator.
- Full-text ingestion strategy and source licensing.

Choose the simplest architecture that supports the experiment. Avoid adding infrastructure before a baseline requires it.
