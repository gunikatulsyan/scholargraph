# ScholarGraph Literature Review — Starter Set

**Version:** 0.1  
**Status:** Initial source-verified screening; papers have not all been read in full.  
**Purpose:** Establish the research landscape before claiming a gap or freezing the system design.

This is a curated starting set, not a completed systematic review. The notes below are based on publisher, conference, or arXiv abstracts and metadata. Read the full papers and record detailed methods, limitations, and findings before relying on them in a research argument.

## A. Retrieval-augmented generation and evidence grounding

### 1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks
- **Authors:** Patrick Lewis et al.
- **Year / venue:** 2020, NeurIPS 2020
- **Link:** https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html
- **Why it matters:** Foundational RAG work combining parametric language-model memory with a non-parametric dense retrieval index.
- **Read for:** The original motivation for retrieval, architecture, evaluation tasks, and provenance limitations.
- **Questions:** What exactly is retrieved? How is retrieval evaluated? What assumptions does this architecture make about passages and query relevance?

### 2. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection
- **Authors:** Akari Asai, Zeqiu Wu, Yizhong Wang, Avi Sil, Hannaneh Hajishirzi
- **Year / venue:** 2024, ICLR 2024
- **Link:** https://proceedings.iclr.cc/paper_files/paper/2024/hash/25f7be9694d7b32d5cc670927b8091e1-Abstract-Conference.html
- **Why it matters:** Studies adaptive retrieval and self-reflection to improve factuality and citation accuracy.
- **Read for:** Retrieval decisions, critique signals, factuality evaluation, and whether a separate agent is actually needed for verification.
- **Questions:** Which errors does self-reflection catch? What is the cost of reflection? How are citations judged?

### 3. Corrective Retrieval Augmented Generation (CRAG)
- **Authors:** Shi-Qi Yan, Jia-Chen Gu, Yun Zhu, Zhen-Hua Ling
- **Year:** 2024
- **Link:** https://arxiv.org/abs/2401.15884
- **Why it matters:** Adds a retrieval evaluator and corrective actions when retrieved documents are weak or unreliable.
- **Read for:** Retrieval-quality estimation, fallback retrieval, and robustness to poor evidence.
- **Questions:** How reliable is the retrieval evaluator? When does external search help or introduce noise?

## B. Knowledge graphs and graph-based retrieval

### 4. From Local to Global: A Graph RAG Approach to Query-Focused Summarization
- **Authors:** Darren Edge et al.
- **Year:** 2024 (revised 2025)
- **Link:** https://arxiv.org/abs/2404.16130
- **Why it matters:** Introduces GraphRAG using entity graphs and community summaries for corpus-level sensemaking questions.
- **Read for:** Graph construction, community detection/summaries, local versus global questions, and comparison with conventional RAG.
- **Questions:** Which query types benefit? What are graph-construction costs and error sources? Does the evaluation transfer to scientific literature?

### 5. Graph Retrieval-Augmented Generation: A Survey
- **Authors:** Boci Peng et al.
- **Year:** 2024
- **Link:** https://arxiv.org/abs/2408.08921
- **Why it matters:** Organizes GraphRAG into indexing, retrieval, and generation stages and surveys methods and evaluation.
- **Read for:** Taxonomy, design alternatives, evaluation methods, and stated open problems.
- **Questions:** Which limitations are already well studied? Which evaluation gaps remain? How does the survey distinguish graph-based methods?

### 6. HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models
- **Authors:** Bernal Jiménez Gutiérrez, Yiheng Shu, Yu Gu, Michihiro Yasunaga, Yu Su
- **Year / venue:** 2024, NeurIPS 2024
- **Link:** https://proceedings.neurips.cc/paper_files/paper/2024/hash/6ddc001d07ca4f319af96a3024f6dbd1-Abstract-Conference.html
- **Why it matters:** Combines knowledge graphs, language models, and Personalized PageRank for multi-hop retrieval and knowledge integration.
- **Read for:** Graph-based retrieval mechanics, multi-hop benchmarks, efficiency comparisons, and limits of knowledge integration.
- **Questions:** How does it compare to GraphRAG? What assumptions does it make about extracted entities and relations? Is its benchmark suitable for scholarly corpora?

## C. Agents, orchestration, and data systems

### 7. ReAct: Synergizing Reasoning and Acting in Language Models
- **Authors:** Shunyu Yao et al.
- **Year / venue:** 2023, ICLR 2023
- **Link:** https://arxiv.org/abs/2210.03629
- **Why it matters:** A foundational reasoning-and-action loop where a model interacts with external tools and environments.
- **Read for:** Tool use, action-observation cycles, task trajectories, and interpretability.
- **Questions:** What can a single agent do without multi-agent coordination? Which failure modes remain?

### 8. A Survey on Large Language Model Based Autonomous Agents
- **Authors:** Lei Wang et al.
- **Year / venue:** 2024, Frontiers of Computer Science
- **Link:** https://link.springer.com/article/10.1007/s11704-024-40231-1
- **Why it matters:** Surveys agent construction, applications, evaluation, and open challenges.
- **Read for:** Agent components, memory/planning/tool-use patterns, and evaluation taxonomy.
- **Questions:** Which agent capabilities are mature enough to use? Which are difficult to evaluate reliably?

### 9. A Survey on LLM-Based Multi-Agent Systems: Workflow, Infrastructure, and Challenges
- **Authors:** Xinyi Li et al.
- **Year:** 2024
- **Link:** https://link.springer.com/article/10.1007/s44336-024-00009-2
- **Why it matters:** Reviews multi-agent workflows, infrastructure, and challenges.
- **Read for:** Coordination patterns, communication overhead, role specialization, and failure modes.
- **Questions:** What evidence supports multiple agents over one well-designed agent? How are coordination costs measured?

### 10. Data Agents: Agentic Data Systems
- **Authors:** Guoliang Li, Peiyao Zhou, Xuanhe Zhou, Ji Sun, Yuyu Luo, Ju Fan
- **Year:** 2026 preprint
- **Link:** https://arxiv.org/abs/2609.24137
- **Why it matters:** Directly addresses agentic systems for data organization, processing, analysis, orchestration, feedback, and memory.
- **Read for:** The emerging data-agent architecture and overlap with AI-native data management.
- **Caution:** Treat this as a recent preprint unless a peer-reviewed publication version is verified. Check its publication status and full experimental details.
- **Questions:** What is meant by a data agent? How does the proposed system differ from agentic RAG? Which capabilities can transfer to scientific knowledge management?

### 11. AgentBench: Evaluating LLMs as Agents
- **Authors:** Xiao Liu et al.
- **Year / venue:** 2024, ICLR 2024
- **Link:** https://proceedings.iclr.cc/paper_files/paper/2024/hash/e9df36b21ff4ee211a8b71ee8b7e9f57-Abstract-Conference.html
- **Why it matters:** Evaluates LLM agents across multiple interactive environments and identifies weaknesses in long-horizon reasoning and decision-making.
- **Read for:** Benchmark design, task diversity, agent failure analysis, and evaluation methodology.
- **Questions:** Which benchmark dimensions transfer to research tasks? What would a domain-specific benchmark need to add?

## D. Multi-hop reasoning and human-AI decision support

### 12. HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering
- **Authors:** Zhilin Yang et al.
- **Year / venue:** 2018, EMNLP 2018
- **Link:** https://aclanthology.org/D18-1259/
- **Why it matters:** Provides multi-document questions with sentence-level supporting facts, a useful model for evidence-grounded evaluation.
- **Read for:** Supporting-fact annotations, comparison questions, and benchmark construction.
- **Questions:** Can this dataset test scientific reasoning, or is a scholarly corpus and task set necessary?

### 13. Decision-Oriented Dialogue for Human-AI Collaboration
- **Authors:** Jessy Lin, Nicholas Tomlin, Jacob Andreas, Jason Eisner
- **Year / venue:** 2024, Transactions of the Association for Computational Linguistics
- **Link:** https://aclanthology.org/2024.tacl-1.50/
- **Why it matters:** Formalizes human-AI collaboration for complex decisions and finds that language models can underperform human assistants despite longer dialogues.
- **Read for:** Decision-quality evaluation, human preferences and constraints, and limits of conversational AI.
- **Questions:** How should ScholarGraph distinguish a useful decision aid from a system that merely produces a plausible recommendation?

---

## Recommended reading order

Read these first, in order:

1. Lewis et al. — RAG foundation.
2. Edge et al. — GraphRAG.
3. Peng et al. — GraphRAG survey.
4. Gutiérrez et al. — HippoRAG.
5. Asai et al. — Self-RAG.
6. Yan et al. — CRAG.
7. Yao et al. — ReAct.
8. Wang et al. — Autonomous-agent survey.
9. Li et al. — Multi-agent systems survey.
10. Li et al. — Data Agents (2026 preprint).
11. Liu et al. — AgentBench.
12. Yang et al. — HotpotQA.
13. Lin et al. — Decision-Oriented Dialogue.

## Literature review matrix

For every paper, record:

| Field | What to capture |
|---|---|
| Research problem | What precise problem is being addressed? |
| Research gap | What limitation motivates the work? |
| Method | Architecture, algorithm, or experimental design |
| Data | Dataset, corpus, scale, and access conditions |
| Baselines | What is it compared against? |
| Metrics | What is measured and how? |
| Findings | What did the experiments actually establish? |
| Limitations | What do the authors acknowledge? What remains unclear? |
| Relevance | Which ScholarGraph research question does it inform? |
| Follow-up | Which papers or methods should be read next? |

## Important preliminary observation

The starter set already shows that GraphRAG, graph-based multi-hop retrieval, agent orchestration, self-critique, and agent evaluation have substantial prior work. Therefore, “combine a knowledge graph with multiple agents” is not a defensible novelty claim by itself.

Potential areas to investigate—not yet established research gaps—include:
- claim-level provenance and verification in scientific literature synthesis;
- controlled comparisons that isolate graph, agent, and verification contributions;
- evaluation of research decision quality rather than answer fluency alone;
- reliability and efficiency trade-offs on multi-paper scientific questions.

Do not select one as the final gap until the full papers and their related-work sections have been examined.
