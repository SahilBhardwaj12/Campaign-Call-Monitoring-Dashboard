# Campaign Call Monitoring Dashboard

## Project Overview
The Campaign Call Monitoring Dashboard is an interactive Power BI project designed to monitor and analyze call performance across three campaigns over a 30-day period.

It helps users track call volume, connectivity rates, failed calls, and campaign-level performance to identify trends and potential operational issues.

## Tools & Technologies
- Microsoft Power BI
- Power Query
- DAX
- CSV Dataset

## Key Features
- Interactive KPI cards for Total Calls, Connected Calls, Failed Calls, and Connectivity Rate.
- Campaign-level filtering using slicers.
- Campaign performance comparison.
- Daily connectivity and failed-call trend analysis.
- Business insights to identify unusual changes in campaign performance.

## Key KPIs
- Total Calls
- Connected Calls
- Failed Calls
- Connectivity Percentage
- Failure Percentage

## DAX Measures
```dax
Total Calls = COUNT(CallData[Call_ID])

Connected Calls =
CALCULATE(
    COUNT(CallData[Call_ID]),
    CallData[Call_Status] = "Connected"
)

Failed Calls =
CALCULATE(
    COUNT(CallData[Call_ID]),
    CallData[Call_Status] = "Failed"
)

Connectivity % =
DIVIDE([Connected Calls], [Total Calls], 0)

Failure % =
DIVIDE([Failed Calls], [Total Calls], 0)
```

## Key Business Insight
The sample dataset includes a significant connectivity decline in Campaign B during November 15–16, 2026, accompanied by an increase in failed calls.

This highlights how daily trend analysis can help identify campaign-level performance issues that may not be obvious from overall performance figures.

## Project Files
- `.pbix` – Power BI dashboard file.
- `.csv` – Sample call monitoring dataset.
- `screenshots/` – Dashboard screenshots.

## Objective
To demonstrate data cleaning, data modeling, DAX calculations, interactive visualization, and business-oriented data analysis using Power BI.