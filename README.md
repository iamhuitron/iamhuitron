<div align="left">

# Ian Miguel Delgado Huitrón

**Full-Stack & Frontend Software Engineer · Co-Founder at [@Xaol-Studio](https://github.com/Xaol-Studio)**  
Informatics at **UNAM** (FES Cuautitlán) · **Google Student Ambassador 2026** · Mexico City / State of Mexico

<p align="left">
  <a href="https://iamhuitron.vercel.app/"><img src="https://img.shields.io/badge/PORTFOLIO-iamhuitron.vercel.app-B89758?style=for-the-badge&logo=vercel&logoColor=FAF8F5&labelColor=141210" alt="Portfolio" /></a>
  <a href="https://iamhuitron.vercel.app/cv"><img src="https://img.shields.io/badge/CV_/_RÉSUMÉ-EN_&_ES-1D1A16?style=for-the-badge&logo=readthedocs&logoColor=D4B87A&labelColor=141210" alt="Bilingual CV" /></a>
  <a href="https://www.linkedin.com/in/iamhuitron"><img src="https://img.shields.io/badge/LINKEDIN-@iamhuitron-1D1A16?style=for-the-badge&logo=linkedin&logoColor=D4B87A&labelColor=141210" alt="LinkedIn" /></a>
  <a href="mailto:ianhuitron0687@gmail.com"><img src="https://img.shields.io/badge/CONTACT-ianhuitron0687@gmail.com-611624?style=for-the-badge&logo=gmail&logoColor=FAF8F5&labelColor=141210" alt="Email" /></a>
</p>

</div>

---

### `01` · Engineering Focus

I build client-first web applications (**Next.js**, **TypeScript**, **React**), offline-first mobile apps (**React Native**), and analytical **Python** pipelines backed by **DuckDB** and **Parquet**. With prior experience in municipal government accounting, I design software around strict fiscal rules, predictable state, and clean data integrity.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#141210', 'primaryTextColor': '#FAF8F5', 'primaryBorderColor': '#B89758', 'lineColor': '#B89758', 'secondaryColor': '#1D1A16', 'tertiaryColor': '#0D0C0A', 'mainBkg': '#141210', 'nodeBorder': '#B89758', 'clusterBkg': '#0D0C0A', 'clusterBorder': '#262420', 'titleColor': '#D4B87A', 'edgeLabelBackground': '#141210', 'fontFamily': 'JetBrains Mono, Plus Jakarta Sans, sans-serif' }}}%%
flowchart LR
    A["01 · Web & Mobile UI<br/>Next.js · TypeScript · React Native"] --> B["02 · Domain & Logic<br/>CSP Solvers · CFDI 4.0 · IMSS/LFT"]
    B --> C["03 · Columnar Data & Storage<br/>Python · DuckDB · PyArrow · SQL"]
```

---

### `02` · Selected Projects

| Project | Scope & Architecture | Stack & CI |
| :--- | :--- | :--- |
| **[`UniSched-Optimizer`](https://github.com/iamhuitron/UniSched-Optimizer)** | Combinatorial university schedule solver using backtracking constraint satisfaction, `pdf.js` extraction, and browser-side WebAssembly OCR (`tesseract.js`). · [Live](https://uni-sched-optimizer.vercel.app/) | `Next.js · TypeScript` <br> [![Catalog CI](https://github.com/iamhuitron/UniSched-Optimizer/actions/workflows/auto-scrape.yml/badge.svg)](https://github.com/iamhuitron/UniSched-Optimizer/actions/workflows/auto-scrape.yml) |
| **[`cfdi-sentinel`](https://github.com/iamhuitron/cfdi-sentinel)** | Client-side Mexican CFDI 4.0 fiscal auditor offloading ZIP/XML parsing to Web Workers, with SAT Art. 69-B screening and `.xlsx` export. · [Demo](https://xaol-website.vercel.app/demo/sat-sentinel.html) | `Next.js · Web Workers` <br> [![CI](https://github.com/iamhuitron/cfdi-sentinel/actions/workflows/ci.yml/badge.svg)](https://github.com/iamhuitron/cfdi-sentinel/actions/workflows/ci.yml) |
| **[`sat-data-pipeline`](https://github.com/iamhuitron/sat-data-pipeline)** | Constant-memory CFDI XML-to-Parquet ETL streaming into Hive-partitioned (`año`/`mes`) datasets with embedded DuckDB SQL analytics. | `Python · DuckDB · Arrow` <br> [![CI](https://github.com/iamhuitron/sat-data-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/iamhuitron/sat-data-pipeline/actions/workflows/ci.yml) |
| **[`Flowday`](https://github.com/iamhuitron/Flowday)** | Offline-first productivity app on React Native New Architecture (Expo SDK 52) with synchronous MMKV storage and CI Android APK builds. · [Live](https://flowday-rho.vercel.app/) | `React Native · Expo 52` <br> [![CI](https://github.com/iamhuitron/Flowday/actions/workflows/flowday-pipeline.yml/badge.svg)](https://github.com/iamhuitron/Flowday/actions/workflows/flowday-pipeline.yml) |
| **[`nomina-matrix`](https://github.com/iamhuitron/nomina-matrix)** | Net-to-gross Mexican payroll solver via binary search with 5-branch IMSS 2026 burden, ISR Art. 96, and LFT severance logic. · [Live](https://nomina-matrix-one.vercel.app) | `TypeScript · Next.js` <br> [![CI](https://github.com/iamhuitron/nomina-matrix/actions/workflows/ci.yml/badge.svg)](https://github.com/iamhuitron/nomina-matrix/actions/workflows/ci.yml) |
| **[`pyme-data-analytics`](https://github.com/iamhuitron/pyme-data-analytics)** | Retail analytics engine for SMEs combining RFM segmentation, ABC Pareto classification, Apriori market-basket rules, and ROP forecasting. | `Python · DuckDB · PyArrow` <br> [![CI](https://github.com/iamhuitron/pyme-data-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/iamhuitron/pyme-data-analytics/actions/workflows/ci.yml) |

Also building **[@Xaol-Studio/pyme-manager-core](https://github.com/Xaol-Studio/pyme-manager-core)** [![CI](https://github.com/Xaol-Studio/pyme-manager-core/actions/workflows/ci.yml/badge.svg)](https://github.com/Xaol-Studio/pyme-manager-core/actions/workflows/ci.yml) — browse all projects at **[iamhuitron.vercel.app/projects](https://iamhuitron.vercel.app/projects)**.

---

### `03` · Core Stack

<p align="left">
  <img src="https://img.shields.io/badge/TypeScript-1D1A16?style=for-the-badge&logo=typescript&logoColor=D4B87A&labelColor=141210" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-1D1A16?style=for-the-badge&logo=next.js&logoColor=D4B87A&labelColor=141210" alt="Next.js" />
  <img src="https://img.shields.io/badge/React_&_React_Native-1D1A16?style=for-the-badge&logo=react&logoColor=D4B87A&labelColor=141210" alt="React and React Native" />
  <img src="https://img.shields.io/badge/Python-1D1A16?style=for-the-badge&logo=python&logoColor=D4B87A&labelColor=141210" alt="Python" />
  <img src="https://img.shields.io/badge/DuckDB-1D1A16?style=for-the-badge&logo=duckdb&logoColor=D4B87A&labelColor=141210" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Apache_Arrow-1D1A16?style=for-the-badge&logo=apachearrow&logoColor=D4B87A&labelColor=141210" alt="Apache Arrow" />
  <img src="https://img.shields.io/badge/PostgreSQL_&_SQLite-1D1A16?style=for-the-badge&logo=postgresql&logoColor=D4B87A&labelColor=141210" alt="PostgreSQL and SQLite" />
  <img src="https://img.shields.io/badge/GitHub_Actions-1B3B2B?style=for-the-badge&logo=githubactions&logoColor=FAF8F5&labelColor=141210" alt="GitHub Actions" />
</p>

---

### `04` · Background & Leadership

- **Google Student Ambassador (2026 Cohort — Certified)** — Completed official Ambassador tenure at **UNAM FES Cuautitlán**, representing Google developer tools and AI ecosystems on campus.
- **Co-Founder & Software Developer** at **[@Xaol-Studio](https://xaol-website.vercel.app)** — Building web apps, relational POS/inventory engines, and fiscal tooling for local businesses.
- **B.Sc. in Informatics** — **Universidad Nacional Autónoma de México (UNAM — FES Cuautitlán)**, complemented by prior municipal government accounting and financial auditing experience.
