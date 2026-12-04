# Execution Graph (Experimental)

> **Status Legend:**  
> 🟢 Done (`merged`) | 🔵 In Review (`in-review`) | 🟡 Ready (`ready-for-dev`) | ⚪ Blocked (`waiting dependencies`)

```mermaid
flowchart LR
    %% Styling per lifecycle state
    classDef epic fill:#1f2328,stroke:#8b949e,stroke-width:2px,color:#ffffff,font-weight:bold
    classDef done fill:#1a7f37,stroke:#2da44e,color:#ffffff
    classDef review fill:#0969da,stroke:#54aeff,color:#ffffff
    classDef ready fill:#9a6700,stroke:#d4a72c,color:#ffffff
    classDef blocked fill:#f6f8fa,stroke:#d0d7de,stroke-dasharray: 5 5,color:#57606a

    subgraph EPIC1 ["Epic #1: Refinement Workflow [size:XXL]"]
        direction LR
        T1_1["#1.1 Package & Config Loader<br/>(size:S)"]:::review
        T1_2["#1.2 GitHub & LLM Clients<br/>(size:M)"]:::ready
        T1_3["#1.3 Core refinement.py<br/>(size:M)"]:::blocked
        T1_4["#1.4 Master Action & Docs<br/>(size:S)"]:::blocked
        MERGE_EPIC(["Merge epic/1 ➔ develop"]):::blocked

        %% Dependency edges (execution flow)
        T1_1 --> T1_3
        T1_2 --> T1_3
        T1_3 --> T1_4
        T1_4 --> MERGE_EPIC
    end

    %% Future roadmap nodes (preview)
    subgraph EPIC2 ["Epic #2: Triage & Splitting (Planned)"]
        direction LR
        T2_1["#2.1 triage.py"]:::blocked
        T2_2["#2.2 splitter.py"]:::blocked
        T2_1 --> T2_2
    end

    MERGE_EPIC -.->|unblocks dogfooding| T2_1
    
    click T1_1 "https://github.com/fletort/smart-ai/issues/3"
    click T1_2 "https://github.com/fletort/smart-ai/issues/4"
    click T1_3 "https://github.com/fletort/smart-ai/issues/5"
    click T1_4 "https://github.com/fletort/smart-ai/issues/6"

```
