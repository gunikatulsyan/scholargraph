# ScholarGraph

**An Agentic Knowledge Discovery and Decision-Support Framework for Scientific Literature**

ScholarGraph is a research project exploring whether structured scientific knowledge and agent-based workflows can improve evidence-grounded retrieval and decision-making on complex research questions.

The project is being developed around two connected themes:

1. **AI-native data and knowledge management** — how agents retrieve, organize, inspect, and reason over structured scientific information.
2. **AI-assisted complex decision-making** — how evidence from multiple sources can be synthesized into transparent, traceable recommendations.

> **Research status:** Initial concept. Research questions, scope, datasets, baselines, and evaluation criteria are provisional and will be refined through a literature review. No performance claims are made.

## Core research question

Can a knowledge-graph-augmented agentic system improve evidence-grounded information retrieval and decision support for complex scientific research tasks compared with conventional retrieval-augmented generation (RAG) baselines?

## Research objectives

- Build a traceable representation of scientific papers, concepts, methods, datasets, and claims.
- Compare vector retrieval, graph-augmented retrieval, and agentic workflows.
- Evaluate answer quality, evidence grounding, citation correctness, and decision quality.
- Study trade-offs in latency, computational cost, robustness, and system complexity.

## Planned system components

- **Paper ingestion:** collect and normalize permitted scholarly metadata and full text.
- **Knowledge extraction:** identify entities and relationships with provenance.
- **Knowledge graph:** represent papers, claims, methods, datasets, and citations.
- **Retrieval:** combine semantic and graph-based retrieval.
- **Agent workflow:** plan research subtasks, gather evidence, and verify outputs.
- **Decision support:** compare options against explicit criteria and cited evidence.
- **Evaluation:** run reproducible experiments against defined baselines.

## Initial technology candidates

These are candidates, not fixed requirements:

- Python and FastAPI
- Neo4j or another graph store
- Qdrant or another vector index
- Sentence Transformers
- LangGraph or a lightweight custom orchestrator
- React and TypeScript for an optional research interface
- Docker for reproducible execution

Technology choices will follow the research requirements rather than drive them.

## Repository structure

```text
research/       Research proposal, questions, and methodology
docs/           System design and experiment documentation
backend/        Application and research implementation (planned)
experiments/    Baselines, datasets, runs, and results (planned)
```

## Development principles

- Define hypotheses and baselines before building complex agents.
- Preserve provenance from every generated claim to its source.
- Separate measured results from assumptions and generated suggestions.
- Record dataset versions, configurations, and experiment seeds.
- Report limitations and negative results honestly.
- Respect scholarly copyright, licenses, and API terms.

## Current status

- [x] Repository initialized
- [ ] Literature review and related-work map
- [ ] Final research question and hypotheses
- [ ] Dataset and benchmark selection
- [ ] Baseline implementation
- [ ] Knowledge graph and agentic system
- [ ] Comparative evaluation
- [ ] Research report

## Research integrity

ScholarGraph is not intended to claim that it can automatically discover objectively novel research gaps without validation. Candidate gaps and recommendations must be treated as hypotheses, supported by traceable evidence and, where possible, reviewed by people with relevant subject expertise.
