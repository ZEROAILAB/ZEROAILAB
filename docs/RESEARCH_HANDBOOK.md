# ZERO AI LAB research handbook

This handbook explains how to read and extend the public portfolio. It is a working standard for an independent research initiative based in Kathmandu, Nepal; it does not imply institutional accreditation or that every research direction has an active project.

## Portfolio map

```mermaid
flowchart LR
  Z[ZERO · language and machine intelligence] --> T[Tokenization and NLP evaluation]
  Z --> M[Model architecture scaffold]
  Z --> A[Agent runtime]
  G[GAIA · Earth and knowledge systems] --> D[Geospatial and open-data tools]
  G --> K[Disaster data and knowledge curation]
  C[Community infrastructure] --> L[Bilingual docs and offline learning]
  C --> R[Curated developer directory]
  I[ANIMA · life, cognition and interaction] -. research direction; no matching implementation identified .-> Z
```

Arrows show thematic relationships, not software dependencies or integrated systems. ANIMA is a stated research direction; the audited portfolio did not contain a clearly corresponding implementation.

## How to interpret project status

| Label | Meaning |
|---|---|
| Implemented | The behavior exists in the checked-in source. This says nothing by itself about production readiness. |
| Experimental | A method or artifact is being explored; quality and generalization need evaluation. |
| Planned | A documented intention with no implementation claim. |
| Unverified | Evidence such as a reproducible run, source license, or external service status has not been checked. |

An experiment report is evidence about its stated setup only. It is not evidence of broad capability, a fair comparison, or generalization beyond the evaluation data.

## Reproducibility record

For a computational experiment, record:

1. Question, hypothesis, and what observation could falsify the hypothesis.
2. Repository revision, operating system, runtime, dependency versions, and hardware actually used.
3. Data sources, versions, split construction, preprocessing, consent, license, and exclusions.
4. Model or algorithm configuration, seed, optimizer, objective, schedule, and stopping rule.
5. Evaluation protocol, baselines, aggregation rule, uncertainty, and known leakage risks.
6. Exact commands and artifact identifiers; keep secrets and restricted data out of logs.
7. Results, failed runs, limitations, and the scope of claims supported by the evidence.

Do not infer that an experiment ran merely because its script exists. Mark missing logs, data, checkpoints, or hardware details as unavailable.

## Diagram and vector notation

Use diagrams to communicate a checked-in data path, tensor shape, control boundary, or clearly labeled proposal. State whether an illustration is implemented or conceptual. For vectors, state the indexing convention and dimensions; for matrices, identify what each axis represents. Distinguish a neural-network schematic from a biological neuron or measured neural data.

## Dataset and software stewardship

Keep source, transformation, license, and access conditions attached to every dataset record. A metadata validator cannot grant permission to redistribute data. Reuse project dependencies only where the code needs them, state supported runtime versions, and avoid committing virtual environments, credentials, generated checkpoints, or unlicensed corpora.

## Citing work

Until a project has a verified scholarly publication or DOI, cite the repository, release or commit, and access date. Cite primary papers only after checking the bibliographic details and explaining which method they support. Do not cite this handbook as evidence for scientific results.
