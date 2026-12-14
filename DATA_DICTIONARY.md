# Data dictionary

**Fact grain:** one record per application-stage event. All values are synthetic.

| Field | Definition |
|---|---|
| EventID | Unique synthetic event key. |
| ApplicationID | Synthetic application key, not a real identifier. |
| StageKey | Foreign key to DimStage. |
| StageStartDateKey / StageEndDateKey | YYYYMMDD date keys. |
| ChannelKey / ProductKey / CustomerTypeKey / RiskTierKey | Foreign keys to corresponding dimensions. RiskTier is a synthetic process segment, not a real risk assessment. |
| ExceptionCategoryKey | Foreign key; 0 means None. |
| StageStatus | Completed, Pending, In Progress, or Abandoned. |
| StageElapsedMinutes | Synthetic elapsed duration in minutes, not a bank SLA. |
| StageCompletedFlag | 1 if stage completed, otherwise 0. |
| ResubmissionCount | Synthetic number of re-submissions. |
| ManualReviewFlag | Synthetic manual-review indicator; review is not inherently a failure. |
| QualityExceptionFlag | Synthetic quality exception indicator. |
| EligibleApplicationFlag | 1 for all demonstration records; not an actual eligibility decision. |

Dimensions: DimDate (calendar), DimChannel, DimProduct, DimCustomerType, DimRiskTier, DimStage, and DimExceptionCategory. Synthetic distributions are arbitrary. Stage conversion is not end-to-end account approval.
