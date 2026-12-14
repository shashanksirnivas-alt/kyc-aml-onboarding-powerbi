# Build and publish

## Create the PBIX
1. Open Power BI Desktop and import every CSV in `data/`.
2. Set key fields to whole number, date fields to Date, labels and IDs to Text.
3. Create relationships in `powerbi/DATA_MODEL_AND_REPORT_DESIGN.md`.
4. Add measures from `powerbi/KYC_AML_Measures.dax` one at a time.
5. Build the six report pages and save as `KYC_AML_Onboarding_Dashboard.pbix`.

## Publish to GitHub
1. Create a repository such as `kyc-aml-onboarding-powerbi` on GitHub.
2. Upload the extracted folder contents, or run:
   - `git init`
   - `git add .`
   - `git commit -m "Add KYC AML Power BI starter project"`
   - `git branch -M main`
   - `git remote add origin https://github.com/<YOUR-USERNAME>/kyc-aml-onboarding-powerbi.git`
   - `git push -u origin main`
3. Your repository page will be `https://github.com/<YOUR-USERNAME>/kyc-aml-onboarding-powerbi` after the push.

GitHub hosts project files; it does not host an interactive Power BI report. Publishing to Power BI Service is separate. Follow institutional sharing rules and do not upload real customer information.
