# final-project
# Online Shoppers Purchasing Intention — Data Dictionary

- File: `online_shoppers_intention.csv`
- Dimensions: 12,330 rows × 18 columns
- Unit of observation: One online shopping session
- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

| Variable | Type | Description, units, or coding |
|---|---|---|
| `Administrative` | Discrete numeric | Number of administrative pages visited. |
| `Administrative_Duration` | Continuous numeric | Total time spent on administrative pages, in seconds. |
| `Informational` | Discrete numeric | Number of informational pages visited. |
| `Informational_Duration` | Continuous numeric | Total time spent on informational pages, in seconds. |
| `ProductRelated` | Discrete numeric | Number of product-related pages visited. |
| `ProductRelated_Duration` | Continuous numeric | Total time spent on product-related pages, in seconds. |
| `BounceRates` | Continuous numeric | Average bounce rate of pages visited, expressed as a proportion. |
| `ExitRates` | Continuous numeric | Average exit rate of pages visited, expressed as a proportion. |
| `PageValues` | Continuous numeric | Website analytics measure of the value of pages visited. |
| `SpecialDay` | Continuous numeric | Score from 0 to 1 indicating how close the visit was to a special shopping day. |
| `Month` | Categorical | Month of the visit, stored as text. |
| `OperatingSystems` | Categorical | Numeric code for the visitor’s operating system. |
| `Browser` | Categorical | Numeric code for the visitor’s browser. |
| `Region` | Categorical | Numeric code for the visitor’s region. |
| `TrafficType` | Categorical | Numeric code for how the visit reached the website. |
| `VisitorType` | Categorical | `New_Visitor`, `Returning_Visitor`, or `Other`. |
| `Weekend` | Logical | `TRUE` for a weekend visit and `FALSE` for a weekday visit. |
| `Revenue` | Logical | `TRUE` if the session ended in a purchase and `FALSE` otherwise. |