<div align="center">

# OMIS

### Obelisk Market Intelligence System

<p>
  <strong>Understanding the economics of amateur astronomy.</strong>
</p>

![Status](https://img.shields.io/badge/status-research_%26_architecture-2563EB?style=flat-square)
![Focus](https://img.shields.io/badge/focus-Tunisia-0F766E?style=flat-square)
![Language](https://img.shields.io/badge/backend-Python-FACC15?style=flat-square&logo=python&logoColor=111827)
![Stage](https://img.shields.io/badge/implementation-pre--production-7C3AED?style=flat-square)

</div>

<br>

OMIS is an analytical research project developed within the **Obelisk** initiative. It investigates the amateur astronomical instrumentation market, with a particular focus on Tunisia, through the combination of commercial observations, socioeconomic indicators and international trade data.

The objective is to transform fragmented public information into structured evidence that can support market analysis, economic accessibility studies and informed decisions about local astronomical instrument manufacturing.

---

## 🧭 The Research

> **Can commercial, socioeconomic and international trade data be combined to evaluate the economic accessibility and commercial feasibility of amateur astronomical instrumentation in Tunisia?**

<table>
  <tr>
    <td width="25%" valign="top">
      <strong>Market structure</strong>
    </td>
    <td valign="top">
      Products, manufacturers, retailers, categories and price segments
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>Economic accessibility</strong>
    </td>
    <td valign="top">
      Instrument prices relative to household expenditure and income
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>International benchmarking</strong>
    </td>
    <td valign="top">
      Comparison of Tunisia with selected foreign markets
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>Trade analysis</strong>
    </td>
    <td valign="top">
      Import patterns, international suppliers and market dependence
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>Manufacturing feasibility</strong>
    </td>
    <td valign="top">
      Potential opportunities for locally supplied instruments and components
    </td>
  </tr>
</table>

### Data sources

The research relies on publicly observable and accessible information:

- Commercial product listings and advertised prices
- Official household expenditure and socioeconomic statistics
- International trade databases
- Public economic, currency and purchasing-power indicators

<details>
<summary><strong>Research integrity and limitations</strong></summary>

Advertised prices are not transaction prices. Affordability does not establish consumer demand. Short-term observations cannot establish long-term market trends. Observations, derived indicators, estimates and hypotheses must remain distinguishable.

</details>

---

## 🏗️ System Architecture

OMIS follows a modular architecture built around three principal layers.

```mermaid
flowchart TB
    Sources["External data sources<br/>Retailers · Statistics · Trade APIs"]
    Acquisition["Data acquisition<br/>Collection · Import · Provenance"]
    Storage["Processing & storage<br/>Validation · Normalization · Database"]
    Engine["Analytical engine"]
    Market["Market analysis"]
    Economic["Economic analysis"]
    ML["Machine learning"]
    Web["Web interface<br/>Dashboards · Catalogue · Reports"]

    Sources --> Acquisition --> Storage --> Engine
    Engine --> Market
    Engine --> Economic
    Engine --> ML
    Market --> Web
    Economic --> Web
    ML --> Web

    style Sources fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
    style Acquisition fill:#ECFEFF,stroke:#0891B2,color:#164E63
    style Storage fill:#F0FDF4,stroke:#16A34A,color:#14532D
    style Engine fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
    style Market fill:#FFFBEB,stroke:#D97706,color:#78350F
    style Economic fill:#FFF7ED,stroke:#EA580C,color:#7C2D12
    style ML fill:#FDF2F8,stroke:#DB2777,color:#831843
    style Web fill:#F8FAFC,stroke:#475569,color:#1E293B
```

The web application is intentionally designed as a lightweight presentation layer. The underlying research, data processing and analytical operations belong to the backend.

---

## 🧩 Planned Capabilities

| | Module | Purpose |
|:--:|:--|:--|
| 🔭 | **Optical instruments** | Explore products, specifications and commercial prices |
| 📊 | **Market dashboard** | Examine market structure and key indicators |
| 🌍 | **Market comparison** | Compare selected countries and economic contexts |
| 💰 | **Economic accessibility** | Investigate instrument prices relative to expenditure |
| 🧠 | **ML laboratory** | Explore predictive and unsupervised learning experiments |
| 📑 | **Research reports** | Present and export analytical findings |

> [!NOTE]
> These are planned capabilities, not implemented features.

---

## 🛠️ Technical Direction

The implementation will prioritize a modular, reproducible and maintainable codebase.

| Area | Direction |
|:--|:--|
| **Backend & data processing** | Python |
| **Data analysis** | Scientific Python ecosystem |
| **Machine learning** | scikit-learn under consideration |
| **Database** | Relational database |
| **Frontend** | HTML, CSS and JavaScript under consideration |
| **Version control** | Git & GitHub |

Technology choices will be finalized as the requirements and data model become more concrete.

---

## 📁 Repository Structure

```text
OMIS/
├── config/                     # Application configuration
├── data/
│   ├── raw/                    # Original acquired data
│   ├── interim/                # Intermediate transformations
│   ├── processed/              # Analysis-ready datasets
│   └── external/               # External reference datasets
├── docs/
│   ├── research/               # Research methodology and sources
│   ├── architecture/           # Technical architecture
│   └── diagrams/               # UML and system diagrams
├── notebooks/                  # Exploratory research
├── scripts/                    # Operational scripts
├── src/
│   └── omis/
│       ├── acquisition/        # External data collection
│       ├── processing/         # Cleaning and validation
│       ├── database/           # Persistence and data access
│       ├── analysis/           # Market and economic analysis
│       ├── machine_learning/   # ML experiments and models
│       ├── api/                # Backend interfaces
│       ├── web/                # User-facing application
│       └── reporting/          # Research outputs
└── tests/                      # Automated tests
```

<details>
<summary><strong>About this structure</strong></summary>

The directory structure is a set of architectural boundaries, not a requirement to create every module before it is needed.

</details>

---

## 🗺️ Development Roadmap

| Phase | Objective |
|:--|:--|
| **01 — Research design** | Define research questions, scope and data sources |
| **02 — System design** | Establish UML diagrams, data model and architecture |
| **03 — Data foundation** | Implement acquisition, validation and persistent storage |
| **04 — Market analysis** | Develop descriptive and economic indicators |
| **05 — Machine learning** | Evaluate suitable predictive and exploratory methods |
| **06 — Web application** | Present insights through an integrated interface |
| **07 — Evaluation** | Validate results, document limitations and consolidate findings |

---

## 🚦 Current Status

<table>
  <tr>
    <td><strong>Phase</strong></td>
    <td>01–02 · Research design &amp; system architecture</td>
  </tr>
  <tr>
    <td><strong>Stage</strong></td>
    <td>Initial design</td>
  </tr>
  <tr>
    <td><strong>Next step</strong></td>
    <td>Research scope, requirements, repository structure and UML diagrams</td>
  </tr>
</table>

The project is currently in its initial design stage. Research scope, functional requirements, repository structure and preliminary UML diagrams are being established before implementation begins.

---

## 💡 Project Philosophy

OMIS is not intended to be another dashboard populated with attractive but unexplained charts.

Every result should be traceable to its underlying data. Every transformation should be reproducible. Every analytical conclusion should distinguish what the evidence demonstrates from what it merely suggests.

<div align="center">

### The goal is not simply to describe a market,  
### but to understand it well enough to make better engineering and business decisions.

</div>

---

<div align="center">

**Developed as part of the Obelisk initiative**

<sub>Evidence · Reproducibility · Market Intelligence</sub>

</div>
