\# OMIS — Obelisk Market Intelligence System



\*\*An evidence-based market intelligence and analytical system for amateur astronomical instrumentation, with a primary focus on Tunisia.\*\*



\## 1. Overview



OMIS is a research-oriented software project developed within the Obelisk initiative.



Its purpose is to collect, organize and analyze publicly available commercial, socioeconomic and international trade data to investigate the amateur astronomy instrumentation market.



The system aims to provide an analytical foundation for understanding market structure, product pricing, economic accessibility and the potential competitiveness of locally supplied astronomical instruments.



\## 2. Research Question



Can commercial, socioeconomic and international trade data be combined to evaluate the economic accessibility and commercial feasibility of amateur astronomical instrumentation in Tunisia?



\## 3. Research Objectives



\- \*\*Local market characterization:\*\* Identify available products, brands, retailers, price segments and market diversity.

\- \*\*Economic accessibility:\*\* Compare instrument prices with household expenditure, income distributions and relevant socioeconomic indicators.

\- \*\*International benchmarking:\*\* Examine comparable foreign markets using commercial and economic indicators.

\- \*\*Market structure:\*\* Investigate product categories, specifications, pricing patterns and import dependence.

\- \*\*Local manufacturing feasibility:\*\* Explore potential opportunities for locally manufactured astronomical instruments and components.

\- \*\*Machine learning:\*\* Investigate appropriate predictive and exploratory methods supported by the collected data.



\## 4. Research Scope



The initial research relies strictly on publicly observable and accessible information:



\- Commercial product listings and advertised prices.

\- Official socioeconomic and household expenditure statistics.

\- International trade statistics.

\- Publicly available economic and currency indicators.



No consumer questionnaire or private sales data is included in the initial research.



\### Important limitations



\- Advertised prices do not necessarily represent transaction prices.

\- Economic affordability does not establish consumer demand.

\- A limited observation period cannot establish long-term price evolution.

\- International comparisons must account for differences in taxation, shipping, currencies and data reference periods.

\- Missing information will remain explicitly identified rather than fabricated or silently inferred.



\## 5. System Overview



OMIS is designed around three principal layers:



1\. \*\*Data layer:\*\* Acquisition, validation, processing, provenance management and persistent storage.

2\. \*\*Application and analytical layer:\*\* Market analysis, economic indicators, international comparisons, machine learning and reporting.

3\. \*\*Presentation layer:\*\* A lightweight web interface for exploring instruments, dashboards, market comparisons and analytical results.



The web interface serves primarily as a presentation and navigation layer. Research and analytical operations are handled by the backend.



\## 6. Planned Functional Areas



\- Optical instrument catalogue.

\- Commercial price analysis.

\- Economic accessibility analysis.

\- International market comparison.

\- Market intelligence dashboard.

\- Machine learning experiments and results.

\- Research reports and data exports.



\## 7. Repository Structure



```text

omis/

├── config/                  # Application configuration

├── data/                    # Research data and intermediate datasets

│   ├── raw/

│   ├── interim/

│   ├── processed/

│   └── external/

├── docs/                    # Research and technical documentation

│   ├── research/

│   ├── architecture/

│   └── diagrams/

├── notebooks/               # Exploratory analysis and experiments

├── scripts/                 # Operational and data-processing scripts

├── src/omis/                # Main application source code

│   ├── acquisition/

│   ├── processing/

│   ├── database/

│   ├── analysis/

│   ├── machine\_learning/

│   ├── api/

│   ├── web/

│   └── reporting/

└── tests/                   # Automated tests

```



This structure is provisional and may evolve as the research and implementation requirements become clearer.



\## 8. Technology Stack



The technology stack is currently under evaluation.



Python is the primary backend and analytical language under consideration. The database, web framework and frontend technologies will be selected according to the project's functional and academic requirements.



\## 9. Development Status



\*\*Current phase: Research design and initial system architecture.\*\*



Initial UML use-case, sequence and component diagrams are being developed before implementation.



No production functionality is currently claimed.



\## 10. Project Philosophy



OMIS prioritizes traceable evidence, reproducible analysis and clear separation between observed facts, derived indicators, estimates and hypotheses.



The objective is not merely to produce visualizations, but to build an analytical tool whose methods and conclusions can be examined, justified and reproduced.



\---



Developed as part of the Obelisk initiative.

