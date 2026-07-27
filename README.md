# WATHEEQ (وثيق) 

An autonomous enterprise AI agent designed for automated contract auditing and regulatory compliance verification. WATHEEQ leverages a robust, multi-step LangGraph State Machine to execute secure, deterministic end-to-end workflows.

## Core Architecture & Workflow
1. **Guardrails Node:** Validates inputs securely and filters content.
2. **Extract Clauses Node:** AI-powered parsing to accurately extract legal clauses.
3. **Compliance Check (RAG):** Cross-references clauses against corporate policies using **ChromaDB** and semantic search.
4. **Reflexion Node:** Implements self-critique loops to ensure rigorous, error-free outputs.
5. **Final Report Generation:** Produces executive summaries and risk-scoring reports.
6. **Immutable Audit Trail:** Tracks latency, token costs, and event metrics per execution step.

## Tech Stack
* **Python**
* **LangGraph** (State Machine & Workflow Orchestration)
* **ChromaDB** (Vector Database for RAG)
* **Large Language Models** (LLMs)
```mermaid
graph LR
    %% Set Node Styling Definitions
    classDef startend fill:#E1F5FE,stroke:#01579B,stroke-width:2px,rx:10,ry:10;
    classDef process fill:#FFFDE7,stroke:#FBC02D,stroke-width:2px,rx:5,ry:5;
    classDef db fill:#E0F2F1,stroke:#00796B,stroke-width:2px,stroke-dasharray: 5 5;
    classDef decision fill:#F3E5F5,stroke:#7B1FA2,stroke-width:2px;
    classDef output fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,rx:10,ry:10;

    %% 1. Start/Input Phase
    Start([<br/><b>Start Audit</b><br/>]):::startend --> Guardrails

    %% 2. Main Workflow Nodes
    Guardrails[<br/><b>1. Guardrails Node</b><br/>Input Validation<br/>]:::process --> Extract

    Extract[<br/><b>2. Extract Clauses</b><br/>Parse Legal Clauses<br/>]:::process --> Compliance

    Compliance[<br/><b>3. Compliance Check</b><br/>RAG & ChromaDB<br/>]:::process --> Reflexion

    Reflexion[<br/><b>4. Reflexion Node</b><br/>Self-Critique Score<br/>]:::process --> DecisionSplit

    %% 3. External Database Connection
    ChromaDB[<br/><b>ChromaDB</b><br/>Vector Store<br/>]:::db -.-> Compliance

    %% 4. Conditional Logic (Reflexion Loop)
    DecisionSplit{<br/><b>Score >= 80?</b><br/>}:::decision

    DecisionSplit -- "Rework (< 80)" --> Extract
    DecisionSplit -- "Proceed (>= 80)" --> Report

    %% 5. Final Output & Audit Phase
    Report[<br/><b>5. Final Report</b><br/>Executive Summary<br/>]:::output --> Audit

    Audit[<br/><b>6. Audit Trail</b><br/>Log Latency & Cost<br/>]:::process --> Finish([<br/><b>Complete</b><br/>]):::startend

   
