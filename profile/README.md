<div align="center">

<img src="assets/audoclyphia_logo_animated_stacked.svg" alt="Audoclyphia Logo" width="500"/>

## 📑 AI-Powered Automation for Software Documentation 📑

### Audoclyphia: Automating Cross-Repository Documentation Using Knowledge Graphs

[Published paper on IEEE Xplore](https://ieeexplore.ieee.org/document/11817659)

</div>


# 🏌🏻‍♂️ Who we are
Audoclyphia is our Final Graduation Project from the **Faculty of Computing and Artificial Intelligence, Cairo University**, under the supervision of *Dr. Mohammad El-Ramly*.
The project was conducted under the technical guidance and industry support of the **Siemens Digital Industries Software** Sponsorship Program, reflecting advanced practices in AI-assisted engineering, automation, and intelligent system optimization. Our Siemens supervisors were *Eng. Mahmoud Ibrahim* and *Eng. Omar Hesham*.

<div align="center">

<img src="assets/fcai.png" alt="faculty of computing and artificial intelligence logo" height="80"/>
&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/siemens.png" alt="Siemens Digital Industries Software logo" height="50"/>
&nbsp;&nbsp;&nbsp;&nbsp;
<img src="assets/cu.jpg" alt="cairo university logo" height="80"/>
&nbsp;&nbsp;&nbsp;&nbsp;

</div>

# 🎓 Abstract

Synchronizing documentation with evolving codebases remains an engineering challenge. As code changes, documentation debt accumulates and project context becomes stale, especially when services span multiple repositories.

**Audoclyphia** is an asynchronous multi-agent system for generating and maintaining software documentation. It incrementally indexes code in a project-scoped Neo4j knowledge graph and uses semantic signals and LLM verification to infer calls between repositories. Its parser interface is designed to be language- and framework-agnostic, with tree-sitter adapters implemented for **Python, Java, JavaScript, and C++**.

Specialized LangGraph agents retrieve graph context to generate **READMEs, UML diagrams, API specifications, code comments, and changelogs**. The system checks outputs against the graph and proposes documentation changes through pull requests. It can store qualifying PR feedback in LangMem as repository-specific examples for future prompts. The paper did not evaluate the effect of that feedback on output quality.

# 📊 Evaluation

The paper reports a **76.65% composite score** reconstructed from archived evidence across 13 workflow runs covering seven unique repositories. It weights deterministic checks and AI judgments at 40% each, with CLEAR operational metrics contributing 20%.

| Evaluation Track | Score | Measures |
|---|---:|---|
| Deterministic (rule-based) | 0.774 | Structural correctness and alignment with source and graph evidence |
| AI-judged (LLM-as-a-judge) | 0.764 | Artifact-specific rubrics for documentation quality |
| Operational health (CLEAR) | 0.758 | Normalized cost, latency, knowledge graph and Q&A efficacy, generation success, and milestone completion |

**Human evaluation:** In an exploratory blind study, 20 participants gave Audoclyphia an average rating of **4.15 / 5** versus **3.88 / 5** for an anonymous baseline (paired difference **+0.27**, 95% bootstrap CI **[0.05, 0.51]**). Audoclyphia received **34 of 60** preferences, the baseline received **20**, and **6** were ties. The **63%** preference figure uses only the 54 non-tied judgments.

**Cross-repository linking:** Three temperature-zero runs on a four-service Java PetClinic benchmark yielded **1.000 repository-link F1** and **0.769 endpoint-link F1** against a source-audited set of six links. The paper treats these results as provisional pending second-author confirmation of the reference set.

# 🪸 Demo

<div align="center">

### GitHub Installation and Multi-Repository Project Initialization Workflow
<img src="assets/init.gif" alt="Initialization and Installation Workflow" width="500"/>

### Initialization Results
<img src="assets/results.gif" alt="Initialization and Installation Workflow" width="500"/>

</div>

# 🏛️ System Architecture
Audoclyphia uses an **event-driven microservices architecture**. The **GitHub Integration Service** turns repository events into typed tasks. **RabbitMQ** connects the **Indexing Pipeline Service** and **Multi-Agent Service** for asynchronous processing, while **Protocol Buffers** define the messages exchanged between services. **PostgreSQL** stores user and project metadata, and **Neo4j** stores the project-scoped knowledge graph. The system proposes documentation updates through pull requests.

<div align="center">
<img src="assets/Arch.png" alt="event-driven microservices architecture" width="500"/>
</div>

# 🕸️ Repositories

| Repo | Role | Tech Stack |
|---|---|---|
| GitHub Integration Service | Hosts the GitHub App webhook that receives repository events, including pushes and pull requests. Prepares repository data, merges pull request commits for downstream processing through RabbitMQ, and opens a dedicated pull request with the generated documentation. | Node.js, Express, Octokit (GitHub integration) |
| Indexing Pipeline Service | Ingests and indexes code from multiple repositories into a language-agnostic knowledge graph. Parses files to extract entities and relationships, generates embeddings for semantic search, and summarizes nodes and clusters to support context retrieval. | Tree-sitter (AST parsing), `nomic-embed-text-v1.5` (embedding model), Sentence Transformer, Leiden algorithm (community detection) |
| Multi-Agent Service | Coordinates specialized AI agents that generate and maintain project documentation. The agents use the underlying knowledge graph as their source of context for generation. | LangGraph, LangMem, Mermaid.js, Xiaomi MiMo v2.5 (generation model used in the paper) |
| Chatbot Service | Exposes a REST API for querying project information in the knowledge graph using Graph Retrieval-Augmented Generation (GraphRAG). | LangGraph, Model Context Protocol (MCP) server, Redis |
| Platform Frontend + Backend | Provides the dashboard for creating projects, configuring documentation for repositories, and managing project team members. Users can also view project documentation and interact with the project chatbot. | Backend: Node.js, Express. Frontend: Next.ts, shadcn/ui, Tailwind CSS, TanStack, Zustand. |

# 🧩 Indexing Pipeline Workflow

<div align="center">
<img src="assets/indexing.png" alt="Indexing Pipeline Workflow" width="700"/>
</div>

# 🕹️ Multi-Agent Service Architecture

<div align="center">
<img src="assets/ma.png" alt="Multi-Agent Service Architecture" width="480"/>
</div>
