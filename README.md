# Power BI for Data Analysts

This repository contains three end-to-end Microsoft Power BI portfolio projects. Each project includes a PBIX report, source data or source attribution, Power Query documentation, data-model documentation, DAX measures, dashboard screenshots, and business insights.

## Projects

| Project | Business area | Key capabilities |
|---|---|---|
| [HR Workforce & Attrition Analytics](./HR_Workforce_Attrition_Analytics/) | Human resources | Workforce composition, compensation, tenure, employee attrition, satisfaction, performance, and employee-level analysis |
| [Banking Risk, Fraud & Credit Intelligence](./Banking_Risk_Fraud_Credit_Intelligence/) | Banking and risk management | Credit-risk defaults, loan portfolio profiles, fraud transaction patterns, and record-level investigation |
| [Supply Chain & Logistics Intelligence](./Supply%20Chain%20%26%20Logistics%20Intelligence/) | Supply chain and logistics | Order sales, delivery performance, shipping delays, product analysis, markets, regions, and delay-threshold scenarios |

## Dashboards

### HR Workforce & Attrition Analytics

Analyzes workforce and employee attrition using the IBM HR Analytics Employee Attrition & Performance-style dataset.

- Total employees, exits, and attrition rate
- Attrition by department, job role, age group, overtime, and tenure
- Job level, income, compensation, and tenure analysis
- Employee satisfaction and performance
- Interactive slicers and employee drill-through

Open: [HR Workforce Attrition Analytics PBIX](./HR_Workforce_Attrition_Analytics/05_Dashboards/HR_Workforce_Attrition_Analytics.pbix)

Project guide: [HR project README](./HR_Workforce_Attrition_Analytics/README.md)

### Banking Risk, Fraud & Credit Intelligence

Combines two independent datasets for credit-risk and transaction-fraud analysis. The credit and fraud fact tables remain deliberately separate because they do not share a valid customer or transaction key.

- Executive risk overview
- Credit default and loan portfolio analysis
- Fraud frequency and transaction amount analysis
- Elapsed-time fraud patterns
- Drill-through investigation views

Open: [Banking Risk & Fraud Intelligence PBIX](./Banking_Risk_Fraud_Credit_Intelligence/05_Dashboards/Banking_Risk_Fraud_Credit_Intelligence.pbix)

Project guide: [Banking project README](./Banking_Risk_Fraud_Credit_Intelligence/README.md)

### Supply Chain & Logistics Intelligence

Analyzes DataCo supply-chain records covering orders, sales, products, customers, shipping modes, markets, regions, and delivery risk.

- Executive order and sales overview
- Actual versus scheduled shipping days
- Late-delivery risk and delay analysis
- Product and category performance
- Geographic market and region comparisons
- Product drill-through, tooltip, and what-if delay analysis

Open: [Supply Chain & Logistics PBIX](./Supply%20Chain%20%26%20Logistics%20Intelligence/05_Dashboards/Supply%20Chain%20%26%20Logistics%20Intelligence.pbix)

Project guide: [Supply chain project README](./Supply%20Chain%20%26%20Logistics%20Intelligence/README.md)

## Tools and Techniques

- Microsoft Power BI Desktop
- Power Query for loading, cleaning, transforming, and validating data
- DAX for KPIs, ratios, averages, filtering, and dynamic analysis
- Dimensional and independent-fact data models
- Interactive slicers, drill-through, tooltips, and navigation
- Data-quality checks and performance optimization
- Business insight and recommendation documentation

## Repository Structure

```text
Power BI/
├── HR_Workforce_Attrition_Analytics/
│   ├── 01_Raw_Data/
│   ├── 02_Power_Query/
│   ├── 03_Data_Model/
│   ├── 04_DAX_Measures/
│   ├── 05_Dashboards/
│   ├── 06_Insights/
│   ├── 07_Documentation/
│   └── README.md
├── Banking_Risk_Fraud_Credit_Intelligence/
│   ├── 01_Raw_Data/
│   ├── 02_Power_Query/
│   ├── 03_Data_Model/
│   ├── 04_DAX_Measures/
│   ├── 05_Dashboards/
│   ├── 06_Insights/
│   ├── 07_Documentation/
│   └── README.md
└── Supply Chain & Logistics Intelligence/
    ├── 01_Raw_Data/
    ├── 02_Power_Query/
    ├── 03_Data_Model/
    ├── 04_DAX_Measures/
    ├── 05_Dashboards/
    ├── 06_Insights/
    ├── 07_Documentation/
    └── README.md
```

## How to Use

1. Install Microsoft Power BI Desktop.
2. Open the `.pbix` file for the project you want to review.
3. Update or refresh the configured data source paths if Power BI cannot locate the included CSV files.
4. Use report tabs, slicers, filters, drill-through actions, and tooltips to explore the analysis.
5. Review the project-specific README and documentation folders for metric definitions and modeling decisions.

## Responsible Interpretation

- HR associations in the attrition report describe patterns in a snapshot-style dataset and do not establish causation.
- The banking credit and fraud datasets are independent and must not be interpreted as a unified customer-level view.
- Fraud elapsed time is not a calendar timestamp.
- Supply-chain late-delivery risk is a dataset indicator, not necessarily a confirmed actual delivery outcome.
- Validate final PBIX measures against the source data before using results for operational decisions.
- Dataset licensing and redistribution terms should be checked before publishing or distributing source files.

## Author

Abhinav
