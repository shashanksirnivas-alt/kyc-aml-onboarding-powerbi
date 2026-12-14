# Data model and report design
Import all CSVs in `data/`. Create one-to-many, single-direction relationships:
- DimDate[DateKey] -> FactApplicationStageEvent[StageStartDateKey] (active)
- DimDate[DateKey] -> FactApplicationStageEvent[StageEndDateKey] (inactive)
- DimStage[StageKey], DimChannel[ChannelKey], DimProduct[ProductKey], DimCustomerType[CustomerTypeKey], DimRiskTier[RiskTierKey], DimExceptionCategory[ExceptionCategoryKey] to their matching fact foreign keys.
Sort DimStage[StageName] by DimStage[StageOrder]. Hide surrogate keys in report view.

## Suggested six pages
1. Executive overview: eligible applications, funnel, median/P90 time, first-time-right, quality exceptions.
2. Funnel and stage conversion: reached vs completed by stage.
3. Stage-time and queue analysis: median/P90 duration and pending work.
4. Exception and rework: exception category and resubmission.
5. Control-quality monitoring: manual-review share, quality exceptions, pending and abandoned work. Manual review is not inherently a failure.
6. Channel-access monitoring: compare channel/customer-type outcomes cautiously and avoid unlike populations.

The supplied DAX measures are starter examples. Stage conversion means completed applications divided by applications reaching the selected stage; it is not an end-to-end approval rate. Validate KPI definitions with a business owner before operational use.
