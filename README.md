# Hi, I'm Gauri Rane

**B.S. Economics (Minor: Mathematics & Computing), IIT Kharagpur (2023–2027) · CFA Level I Passed**  
Credit Risk, SQL & Decision Analytics · Product & FinTech Builder

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/gauri-rane-26a0632b6)
[![Email](https://img.shields.io/badge/Email-gsrane4%40gmail.com-1E3A5F?style=flat&logo=gmail&logoColor=white)](mailto:gsrane4@gmail.com)
[![Product Portfolio](https://img.shields.io/badge/Product_Portfolio-Notion-2166C4?style=flat&logo=notion&logoColor=white)](https://desert-ethernet-7e4.notion.site/Gauri-Rane-Product-FinTech-Portfolio-4416b1e6d98e8004b16cf9b46139e3e0?source=copy_link)

---

## Core Toolkit

- **Languages & Querying:** Python (`Pandas`, `NumPy`, `Scikit-learn`, `LightGBM`, `Statsmodels`, `InterpretML EBM`), SQL (`DuckDB`, `PostgreSQL`, `SQLite`, CTEs, Window Functions), Excel, Git
- **Credit Risk & Regulatory:** WoE/IV Scorecards (`300–900`), PD / LGD / EAD, IFRS 9 & Ind AS 109 3-Stage ECL, SICR, SR 11-7 Leakage Audits, PSI, KS, VIF, 80% Disparate-Impact Fairness
- **Causal Inference & Markets:** Out-of-Time (OOT) Validation, Randomized Controlled Trials (`SRM`, `ATE`, `MDE`), Uplift Modeling (`T-Learner`, `Qini`), `OLS`, `ECM`, `ADF`, Drawdown & Factor Analysis

---

## Featured Projects

### 1. [Commercial (SME) Credit Risk & IFRS 9 / Ind AS 109 ECL Engine](https://github.com/gauriirane/sme-credit-risk-ifrs9-ecl)
*Official US SBA 7(a) FOIA Loan-Level Data (`FY2000–FY2016`) + FRED Macroeconomic Series*

- **Business Problem:** Underwrite commercial SME loans, price risk-adjusted APRs, and stress-test 3-stage ECL provisioning using strictly leak-free origination data.
- **Key Rigor:** Cleaned **1.24M → 912,927 resolved loans (`$207.96B`)** in DuckDB SQL; caught **SR 11-7** `TermInMonths` workout leakage (OOT AUC `0.968 → 0.637`) and a pre-2010 `CollateralInd` sign flip.
- **Outcome:** Monotonic 8-feature **WoE/IV scorecard** (`OOT AUC 0.620`, `PSI 0.046`, `VIF ≤ 1.43`) retained **97.4%** of LightGBM's accuracy with **7× less overfitting** and **12.7×** default separation (`28.50%` vs `2.24%`). Guarantee-adjusted Net LGD (`68.2% → 21.5%`, **73.5% shield**), FRED macro stress (`R² = 0.593`, `p = 0.0003`), and optimal cutoffs (`515 → 535`) avoiding **`$7.9M–$22.7M`** in expected credit losses.

---

### 2. [Consumer Churn, Funnel Diagnostics & Real RCT Uplift Targeting](https://github.com/gauriirane/churn-funnel-causal-uplift)
*UCI Online Retail II (`1.07M` rows) + Kevin Hillstrom 64,000-Customer Email RCT*

- **Business Problem:** Prove why *predicting who is likely to churn* ≠ *knowing who to spend retention budget on* — using zero synthetic A/B tests.
- **Key Rigor:** Audited **1.07M → 36,604 valid orders (`£17.07M`)** in DuckDB SQL; validated Hillstrom **64,000-customer RCT** (`SRM χ² = 0.203, p = 0.904`, all 7 covariates balanced).
- **Outcome:** Interpretable **Logistic RFM** (`OOT AUC 0.805`) beat LightGBM (`0.801`) on unseen shoppers and exposed the risk-vs-value trap (`90.9%` churn decile = `£116k` vs `7.6%` loyalists = `£7.45M`). A 5-fold **T-Learner uplift model** achieved **`+$3,006` Qini** vs **`-$2,651`** risk targeting, generating **`$19.3k` (`1.98×`)** on a 40% budget and **`+$6,503` net profit** at `$0.50`/send (while risk targeting lost `-$3,049`).

---

### 3. [Alt-Credit Engine — UCO Bank PSB Hackathon *(National Track Winner, ₹3L)*](https://github.com/gauriirane/alt-credit-engine)
*Privacy-Preserving Thin-File Credit Scoring & Vernacular Onboarding*

- **Business Problem:** Expand credit access to thin-file Indian borrowers (MSMEs, vendors, farmers, students) without sacrificing regulatory auditability or fairness.
- **Key Rigor:** 42-feature glass-box **EBM scorecard** (`300–900`, `0.72 CV AUC`, `90%` holdout accuracy, `KS 0.39`) with **ECM/ADF** cashflow resilience, **5 operational safety gates** (incl. Ledoit-Wolf Mahalanobis OOD anti-gaming & split conformal abstention), and **4-dimension 80%** disparate-impact audits.
- **Compliance & UX:** EN/HI/BN onboarding with **Sarvam AI** voice STT/TTS, **RBI Account Aggregator** scoped consent, **DPDP** erasure (`AES-256` vault), and officer-signed tri-lingual adverse-action letters. *(Team project — primary repo credited to teammate.)*

---

## Experience Snapshot

- **Winvest Capital (WeekendInvesting, SEBI Cat 3 AIF)** — *Quantitative Research Intern | LOR* (`Mar 2026 – Oct 2026`): 21 quant studies on 25+ yrs of Nifty 50/500 OHLCV data.
- **Pangaea Realty (Founder's Office)** — *Quant Research & Decision Analytics Intern* (`Mar 2026 – Jul 2026`): Archetype-cascade scoring model (`0–100`), Min-Max Winsorization, IMF/World Bank macro benchmarking & DTAA/LRS arbitrage.

---

*Exploring product case studies, live prototypes (`VyaparRadar` — shortlisted for Groww interview, `BOSS-Campus`), and PRDs? Check out my [Notion Product Portfolio](https://desert-ethernet-7e4.notion.site/Gauri-Rane-Product-FinTech-Portfolio-4416b1e6d98e8004b16cf9b46139e3e0?source=copy_link).*
