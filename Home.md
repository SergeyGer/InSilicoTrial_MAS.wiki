# InSilicoTrial MAS — technical documentation

> **Audience** · everyone
> **Answers** · orientation: what this wiki covers and where to start
> **Verified** · 2026-10-23, v1.0.0 — see the [documentation map](Documentation-Map)

Start with the **[documentation map](Documentation-Map)** if you are looking for a specific
answer, or read on for the tour.

**A multi-agent platform that simulates a clinical trial on a synthetic cohort of
digital-twin patients and returns an auditable go/no-go readout.**

This wiki is the engineering and product documentation behind the
[repository](https://github.com/SergeyGer/InSilicoTrial_MAS). The README answers
*what it does and why it matters*; this wiki answers **how it works, how to run it,
how to extend it, and what it deliberately does not do**.

![Dashboard overview](images/dashboard-overview.png)

---

## Choose your path

| If you are… | Start here | Then |
| --- | --- | --- |
| **Evaluating the project** | [Getting Started](Getting-Started) | [FAQ](FAQ) · [Ethics and Limitations](Ethics-and-Limitations) · [Roadmap](Roadmap) |
| **A software or platform engineer** | [Architecture](Architecture) | [Engines and Scaling](Engines-and-Scaling) · [Reproducibility](Reproducibility) · [Testing and Verification](Testing-and-Verification) |
| **A data scientist or modeller** | [Why Agents](Why-Agents) | [Pharmacology and Models](Pharmacology-and-Models) · [Statistics and Readouts](Statistics-and-Readouts) · [Data Model](Data-Model) |
| **A product manager** | [Why Agents](Why-Agents) | [User Interface](User-Interface) · [Roadmap](Roadmap) · [Security](Security) |
| **An ML / LLM engineer** | [LLM Integration](LLM-Integration) | [Agents](Agents) · [Observability and Troubleshooting](Observability-and-Troubleshooting) |
| **An ops engineer** | [Docker and Compose](Docker-and-Compose) | [Deployment on Databricks and AWS](Deployment-Databricks-AWS) · [Configuration and Credentials](Configuration-and-Credentials) · [Observability and Troubleshooting](Observability-and-Troubleshooting) |
| **A clinical or statistical reviewer** | [Statistics and Readouts](Statistics-and-Readouts) | [Pharmacology and Models](Pharmacology-and-Models) · [Ethics and Limitations](Ethics-and-Limitations) · [Glossary](Glossary) |

---

## The platform in one page

```mermaid
flowchart LR
    P["Protocol<br/>Agent"] -->|"screens, randomises,<br/>doses, titrates"| A["Patient Persona<br/>Agents"]
    A -->|"one auditable row<br/>per patient-visit"| S[("Medallion storage<br/>bronze / silver / gold")]
    S --> B["Biostatistician<br/>Agent"]
    B --> R["Readout: report,<br/>dashboard, exports"]
    S -.->|"replay any run<br/>exactly"| R
```

| Layer | Responsibility | Page |
| --- | --- | --- |
| Agents | Who decides what: the trial, each participant, the independent analysis | [Agents](Agents) |
| Science | PK/PD, the learned residual head, adverse-event models, calibration | [Pharmacology and Models](Pharmacology-and-Models) |
| Statistics | Endpoints, intervals, exact tests, multiplicity, DSMB rules | [Statistics and Readouts](Statistics-and-Readouts) |
| Execution | Sequential, process-pool and Spark engines, proven equivalent | [Engines and Scaling](Engines-and-Scaling) |
| Storage | Versioned bronze/silver/gold tables, time travel, manifests | [Data Model](Data-Model) |
| Interfaces | Self-contained dashboard, live Studio, written report | [User Interface](User-Interface) |
| Operations | Containers, Terraform, Databricks bundles, runbooks | [Docker and Compose](Docker-and-Compose) · [Deployment on Databricks and AWS](Deployment-Databricks-AWS) |
| Assurance | Tests, calibration bands, security scanning, reproducibility | [Testing and Verification](Testing-and-Verification) · [Security](Security) |

## Facts a reviewer usually wants first

| Question | Answer |
| --- | --- |
| Does it need a cloud account or any credentials? | No. The default provider is a deterministic offline persona; Terraform and Databricks are opt-in. |
| Does it need a GPU? | No. The learned component is a ridge residual head; the heavy work is CPU-bound simulation. |
| How large a cohort runs on a laptop? | Tens of thousands of patient-visits comfortably; the demo runs 400 patients over 6 visits in seconds. |
| Are results reproducible? | Yes — bit-identical across engines, verified by an automated test and by a replay script. |
| Is the data real? | No. Every patient is generated; the priors and drug parameters are illustrative and must be replaced before regulated use. |
| What is the licence? | MIT. |

## Documentation map

* **Getting started** — [Getting Started](Getting-Started) · [Docker and Compose](Docker-and-Compose) · [Configuration and Credentials](Configuration-and-Credentials)
* **Science** — [Why Agents](Why-Agents) · [Agents](Agents) · [Pharmacology and Models](Pharmacology-and-Models) · [Statistics and Readouts](Statistics-and-Readouts) · [Data Model](Data-Model)
* **Platform** — [Architecture](Architecture) · [Engines and Scaling](Engines-and-Scaling) · [Reproducibility](Reproducibility) · [LLM Integration](LLM-Integration) · [User Interface](User-Interface)
* **Operations** — [Deployment on Databricks and AWS](Deployment-Databricks-AWS) · [Observability and Troubleshooting](Observability-and-Troubleshooting)
* **Assurance** — [Testing and Verification](Testing-and-Verification) · [Security](Security) · [Ethics and Limitations](Ethics-and-Limitations)
* **Project** — [Roadmap](Roadmap) · [Contributing and Development](Contributing-and-Development) · [FAQ](FAQ) · [Glossary](Glossary)

---

<sub>Every page in this wiki states facts that can be checked in the repository: file
paths, commands, test names and measured numbers. Where something is illustrative or
not production-ready, the page says so explicitly.</sub>

## Watch it first

A [90-second demo](https://github.com/SergeyGer/InSilicoTrial_MAS/blob/main/docs/media/insilico-trial-demo.mp4) shows a real session.
