# KYC & AML Onboarding Efficiency — Power BI Starter

GitHub-ready starter materials aligned to the proposed dashboard in the academic project report.

> **Synthetic data notice:** All rows and values in `data/` are generated for demonstration. They are not bank data, not a sample from a real bank, and not empirical research findings. The report uses public secondary material only; it did not access internal banking records or collect customer/employee data. Never present these values as actual bank performance.

## Contents
- `data/`: application-stage event fact table and dimension CSVs.
- `powerbi/KYC_AML_Measures.dax`: starter DAX measures.
- `powerbi/DATA_MODEL_AND_REPORT_DESIGN.md`: relationships and six report-page outlines.
- `docs/DATA_DICTIONARY.md`: field definitions and caveats.
- `docs/POWER_BI_BUILD_STEPS.md`: build and GitHub publishing steps.

## Build in Power BI Desktop
1. Import all CSV files from `data/` using Get data → Text/CSV.
2. Create relationships as described in `powerbi/DATA_MODEL_AND_REPORT_DESIGN.md`.
3. Add measures from `powerbi/KYC_AML_Measures.dax` using Modeling → New measure.
4. Build the six pages in the model guide and save as `KYC_AML_Onboarding_Dashboard.pbix`.
5. Publish to an approved Power BI workspace only if permitted by your institution.

## Limitations
No PBIX is included; create it in Power BI Desktop. Synthetic data must not be quoted as research findings or used for customer profiling, risk decisions, or compliance operations. No confidential screening rules or personal identifiers are included.

## License
MIT for original starter files; synthetic dataset is for demonstration.
