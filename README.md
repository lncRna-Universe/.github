# lncRna Universe

**An integrated research ecosystem for long non-coding RNA discovery, characterization and classification.**

## About

lncRna Universe is a research initiative focused on understanding long non-coding RNAs (lncRNAs) through bioinformatics, comparative transcriptomics and machine learning. It brings together modular computational tools and complementary research projects, with an emphasis on reproducibility, biological interpretation and transparent methodology.

## Research objectives

- Identify and characterize lncRNAs in reference and experimental transcriptomes.
- Investigate sequence, exon–intron structure and genomic context.
- Evaluate coding potential and machine learning approaches to transcript classification.
- Explore transcript diversity and splice-site architecture across species.
- Develop reproducible, interoperable computational workflows.

## General overview

![lncRna Universe ecosystem](assets/ecosystem.svg)

## General workflow

![General analytical workflow](assets/workflow.svg)

<details>
<summary>Alternative workflow diagram (Mermaid)</summary>


```mermaid
flowchart TD
    RAW[Reference and experimental transcriptomes] --> DS[lncRna-DataSet]
    DS --> CP[lncRna-CodPot]
    DS --> FT[lncRna-Features]
    CP --> ML[lncRna-MLClass]
    FT --> ML
    ML --> OUT[lncRNA identification and characterization]
    DS --> SA[lncRna-SpliceAtlas]
    FT -.-> SA
    CT[lncRna-Containers] -.-> CP
    CT -.-> FT
    CT -.-> ML
    classDef data fill:#e5effb,stroke:#5687bd,color:#18334e
    classDef analysis fill:#e3f2e9,stroke:#29936d,color:#163e2d
    classDef research fill:#f3e8fa,stroke:#9278bc,color:#432b60
    classDef infra fill:#eeeeee,stroke:#8993a0,color:#333333
    class RAW,DS data
    class CP,FT,ML,OUT analysis
    class SA research
    class CT infra
```

</details>

The diagram represents the intended modular architecture, rather than a fully implemented workflow. Individual tools may also be used independently.

## Repositories

| Project | Scope |
| --- | --- |
| **lncRna-DataSet** | Transcriptome inspection, standardization, reference preparation and dataset splitting. |
| **lncRna-CodPot** | Coding potential prediction and benchmarking. |
| **lncRna-Features** | Sequence, structural and genomic characterization of transcripts. |
| **lncRna-MLClass** | Machine learning for transcript classification and prediction. |
| **lncRna-SpliceAtlas** | Comparative research on canonical and noncanonical splice sites. |
| **lncRna-Containers** | Reproducible computational environments and containerized tools. |

Repository names describe the planned organization of the ecosystem. Links will be added as individual repositories are established.

## Development status

The ecosystem is under active development. The current priority is validation of existing dataset preparation tools, collection of user feedback and methodological review before further expansion.

The **lncRna Project** GitHub Project serves as the shared space for coordinating development, testing, research tasks and feedback.

## Collaboration

Scientific collaboration, methodological discussion, reproducibility testing and constructive feedback are welcome. Please use the Issues section of the relevant repository for technical reports and suggestions, where available.

---

*lncRna Universe — connecting computational tools and biological questions in lncRNA research.*
