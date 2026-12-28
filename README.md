<p align="center">
  <img src="assets/banner.svg" alt="Trịnh Đức Lộc — Senior Software Engineer &amp; AI/ML Researcher" width="100%" />
</p>

### About Me

I am a **Senior Software Engineer & AI/ML Researcher** studying **Computer Science** at the **Vietnamese-German University (VGU)**. My work sits at the intersection of production data/ML systems engineering and rigorous applied ML—building end-to-end recommendation platforms, agentic AI runtimes, database query execution engines, and reproducible deep learning benchmarks.

- **Recommendation & Data Platforms:** End-to-end real-time personalization (Two-Tower + ANN retrieval, GBDT ranking, FastAPI low-latency serving, Redis feature stores, Kafka/Flink streaming, Spark + Apache Iceberg lakehouses, Airflow, A/B testing with SRM & CUPED, and PSI/KS drift monitoring).
- **Agentic AI Systems:** Modular developer harnesses built around **MCP (Model Context Protocol)**, `SKILL.md` conventions, guardrails, lifecycle hooks, and plugins across **Python, Go, and Java**.
- **Deep Learning & Systems Foundations:** Vision Transformers under field domain shift, spectral analysis of Attention & LoRA (`float64` verification), and sort-based database aggregation internals.

---

### Cat Dynamic Run

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/cat-run-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/cat-run-light.svg" />
    <img src="assets/cat-run-dark.svg" alt="LocTrinhCS Cat Dynamic Run — Live GitHub Contribution Activity" width="100%" />
  </picture>
</p>

---

### Featured Projects

| Repository | Description | Stack | Status / Links |
|---|---|---|---|
| [**ai-recommend-system**](https://github.com/LocTrinhCS/ai-recommend-system) | End-to-end short-video recommendation & personalization platform: PyTorch Two-Tower + ANN retrieval, GBDT/Stage-2 ranking, FastAPI serving with graceful fallback, Kafka/Flink + Spark/Iceberg + Dataform + Airflow, A/B testing (SRM/CUPED), and PSI/KS drift monitoring. | `Python` `PyTorch` `FastAPI` `Spark` `Iceberg` `Kafka` `Airflow` | [![CI](https://github.com/LocTrinhCS/ai-recommend-system/actions/workflows/ci.yml/badge.svg)](https://github.com/LocTrinhCS/ai-recommend-system/actions/workflows/ci.yml) |
| [**ai-agent-harness**](https://github.com/LocTrinhCS/ai-agent-harness) | Zero-dependency polyglot AI Agent Harness implementing MCP (including a runnable JSON-RPC 2.0 stdio dev-tools server), best-practice `SKILL.md` packs, guardrails, hooks, and plugins. | `Python` `Go` `Java` `MCP` | [![CI](https://github.com/LocTrinhCS/ai-agent-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/LocTrinhCS/ai-agent-harness/actions/workflows/ci.yml) |
| [**ai-rice-field-perception**](https://github.com/LocTrinhCS/ai-rice-field-perception) | Cross-domain benchmark comparing parameter-matched CNNs (`ResNet-34`, `ConvNeXt-T`) vs. Vision Transformers (`DeiT-S`, `Swin-T`) for rice disease perception under field shift & camera corruptions. | `Python` `PyTorch` `timm` | [![CI](https://github.com/LocTrinhCS/ai-rice-field-perception/actions/workflows/ci.yml/badge.svg)](https://github.com/LocTrinhCS/ai-rice-field-perception/actions/workflows/ci.yml) · [Project Page](https://loctrinhcs.github.io/ai-rice-field-perception/) |
| [**ai-spectral-attention-lora**](https://github.com/LocTrinhCS/ai-spectral-attention-lora) | Pure NumPy/SciPy (`float64`) implementation of Multi-Head Attention, manual LoRA backpropagation, SVD/Nyström/Linformer spectral anatomy, and a 20-problem verifiable suite. | `Python` `NumPy` `SciPy` `LaTeX` | [Capstone Report & Code](https://github.com/LocTrinhCS/ai-spectral-attention-lora) |
| [**db-sort-aggregation-engine**](https://github.com/LocTrinhCS/db-sort-aggregation-engine) | Sort-based database aggregation engine (Do, Graefe, & Naughton, *ACM TODS*): Volcano iterator operators, in-memory B-Tree early aggregation, wide merging, and OVC comparisons. | `Python` `B-Tree` `Query Engine` | [![CI](https://github.com/LocTrinhCS/db-sort-aggregation-engine/actions/workflows/ci.yml/badge.svg)](https://github.com/LocTrinhCS/db-sort-aggregation-engine/actions/workflows/ci.yml) |

---

### Technical Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-141c17?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-141c17?style=flat-square&logo=openjdk&logoColor=white)
![Go](https://img.shields.io/badge/Go-141c17?style=flat-square&logo=go&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-141c17?style=flat-square&logo=postgresql&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-141c17?style=flat-square&logo=latex&logoColor=white)

**ML, RecSys & Agent Systems**  
![PyTorch](https://img.shields.io/badge/PyTorch-166534?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-166534?style=flat-square&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-166534?style=flat-square&logo=fastapi&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-166534?style=flat-square&logo=numpy&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol_(MCP)-0f766e?style=flat-square)
![RecSys](https://img.shields.io/badge/Two--Tower_%26_ANN_RecSys-0f766e?style=flat-square)

**Data Platform, Infra & CI/CD**  
![Apache Spark](https://img.shields.io/badge/Apache_Spark_%26_Iceberg-334155?style=flat-square&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka_%26_Flink-334155?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-334155?style=flat-square&logo=apacheairflow&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-334155?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-334155?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-334155?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-334155?style=flat-square&logo=githubactions&logoColor=white)

---

### Engineering Principles

- **Production ownership end to end:** From leakage-free feature engineering and offline gates to low-latency serving, A/B experimentation, and drift monitoring.
- **Reproducibility & safety first:** Config-driven pipelines, fixed seeds, SHA-256 artifact verification, and graceful degradation under failure.
- **Automated verification:** Every repository ships with unit/integration tests and CI pipelines before release.
