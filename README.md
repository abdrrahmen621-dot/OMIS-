# OMIS
### Obelisk Market Intelligence System

**Understanding the economics of amateur astronomy.**

OMIS is an analytical research project developed within the **Obelisk** initiative. It investigates the amateur astronomical instrumentation market, with a particular focus on Tunisia, through the combination of commercial observations, socioeconomic indicators and international trade data.

The objective is to transform fragmented public information into structured evidence that can support market analysis, economic accessibility studies and informed decisions about local astronomical instrument manufacturing.

---

## The Research

> Can commercial, socioeconomic and international trade data be combined to evaluate the economic accessibility and commercial feasibility of amateur astronomical instrumentation in Tunisia?

The project approaches this question through five complementary areas:

| Research area | Investigation |
|:--|:--|
| **Market structure** | Products, manufacturers, retailers, categories and price segments |
| **Economic accessibility** | Instrument prices relative to household expenditure and income |
| **International benchmarking** | Comparison of Tunisia with selected foreign markets |
| **Trade analysis** | Import patterns, international suppliers and market dependence |
| **Manufacturing feasibility** | Potential opportunities for locally supplied instruments and components |

### Data sources

The research relies on publicly observable and accessible information:

- Commercial product listings and advertised prices.
- Official household expenditure and socioeconomic statistics.
- International trade databases.
- Public economic, currency and purchasing-power indicators.

**Research integrity matters.** Advertised prices are not transaction prices. Affordability does not establish consumer demand. Short-term observations cannot establish long-term market trends. Observations, derived indicators, estimates and hypotheses must remain distinguishable.

---

## System Architecture

OMIS follows a modular architecture built around three principal layers.

```text
              EXTERNAL DATA SOURCES
       Retailers · Statistical portals · Trade APIs
                         │
                         ▼
              DATA ACQUISITION
       Collection · Import · Source provenance
                         │
                         ▼
             PROCESSING & STORAGE
       Validation · Normalization · Database
                         │
                         ▼
              ANALYTICAL ENGINE
       ┌─────────────────┼─────────────────┐
       ▼                 ▼                 ▼
   Market Analysis  Economic Analysis  Machine Learning
       └─────────────────┼─────────────────┘
                         │
                         ▼
                WEB INTERFACE
        Dashboards · Catalogue · Comparisons
              Models · Research Reports
```

The web application is intentionally designed as a lightweight presentation layer. The underlying research, data processing and analytical operations belong to the backend.

---

## Planned Capabilities

| Module | Purpose |
|:--|:--|
| 🔭 **Optical Instruments** | Explore products, specifications and commercial prices |
| 📊 **Market Dashboard** | Examine market structure and key indicators |
| 🌍 **Market Comparison** | Compare selected countries and economic contexts |
| 💰 **Economic Accessibility** | Investigate instrument prices relative to expenditure |
| 🧠 **ML Laboratory** | Explore predictive and unsupervised learning experiments |
| 📑 **Research Reports** | Present and export analytical findings |

These are planned capabilities, not implemented features.

---

## Technical Direction

The implementation will prioritize a modular, reproducible and maintainable codebase.

| Area | Direction |
|:--|:--|
| Backend & data processing | Python |
| Data analysis | Scientific Python ecosystem |
| Machine learning | scikit-learn under consideration |
| Database | Relational database |
| Frontend | HTML, CSS and JavaScript under consideration |
| Version control | Git & GitHub |

Technology choices will be finalized as the requirements and data model become more concrete.

---

## Repository Structure

```text
OMIS/
│
├── config/                  # Application configuration
│
├── data/
│   ├── raw/                 # Original acquired data
│   ├── interim/             # Intermediate transformations
│   ├── processed/           # Analysis-ready datasets
│   └── external/            # External reference datasets
│
├── docs/
│   ├── research/            # Research methodology and sources
│   ├── architecture/        # Technical architecture
│   └── diagrams/            # UML and system diagrams
│
├── notebooks/               # Exploratory research
├── scripts/                 # Operational scripts
│
├── src/
│   └── omis/
│       ├── acquisition/     # External data collection
│       ├── processing/      # Cleaning and validation
│       ├── database/        # Persistence and data access
│       ├── analysis/        # Market and economic analysis
│       ├── machine_learning/# ML experiments and models
│       ├── api/             # Backend interfaces
│       ├── web/             # User-facing application
│       └── reporting/       # Research outputs
│
└── tests/                   # Automated tests
```

The directory structure is a set of architectural boundaries, not a requirement to create every module before it is needed.

---

## Development Roadmap

| Phase | Objective |
|:--|:--|
| **01 — Research Design** | Define research questions, scope and data sources |
| **02 — System Design** | Establish UML diagrams, data model and architecture |
| **03 — Data Foundation** | Implement acquisition, validation and persistent storage |
| **04 — Market Analysis** | Develop descriptive and economic indicators |
| **05 — Machine Learning** | Evaluate suitable predictive and exploratory methods |
| **06 — Web Application** | Present insights through an integrated interface |
| **07 — Evaluation** | Validate results, document limitations and consolidate findings |

---

## Current Status

**Phase 01–02 · Research Design & System Architecture**

The project is currently in its initial design stage. Research scope, functional requirements, repository structure and preliminary UML diagrams are being established before implementation begins.

---

## Project Philosophy

OMIS is not intended to be another dashboard populated with attractive but unexplained charts.

Every result should be traceable to its underlying data. Every transformation should be reproducible. Every analytical conclusion should distinguish what the evidence demonstrates from what it merely suggests.

**The goal is not simply to describe a market, but to understand it well enough to make better engineering and business decisions.**

---

*Developed as part of the Obelisk initiative.*