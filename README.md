# Employee attrition in Power BI

**237 of 1,470 employees** in this dataset are marked as having left. The overall rate of **16.12%** hides a large difference between employees who recorded overtime and those who did not.

[Power BI file](HR_Attrition_Dashboard/HR_Dashboard.pbix) · [Source CSV](HR_Attrition_Dashboard/HR-Employee-Attrition.csv) · [Report](docs/attrition-report.pdf) · [Slides](docs/attrition-presentation.pptx)

![Power BI dashboard with workforce and attrition breakdowns](assets/hr-attrition-dashboard.png)

## A closer look at overtime

| Recorded overtime | Employees | Departures | Attrition rate |
| --- | ---: | ---: | ---: |
| Yes | 416 | 127 | 30.53% |
| No | 1,054 | 110 | 10.44% |
| All employees | 1,470 | 237 | 16.12% |

The difference is **20.09 percentage points**. These groups may also differ in job role, seniority or department. Compare employees in similar roles and tenure bands before drawing conclusions about overtime.

## Reproduce the comparison

From the repository root, run this with Python and pandas. The denominator is the number of records in each group.

```python
import pandas as pd

df = pd.read_csv("HR_Attrition_Dashboard/HR-Employee-Attrition.csv")
assert df["EmployeeNumber"].is_unique
summary = (df["Attrition"].eq("Yes").groupby(df["OverTime"])
           .agg(employees="size", departures="sum", rate="mean"))
summary["rate"] = (100 * summary["rate"]).round(2)
print(summary)
```

## Explore the dashboard

Open the PBIX in Power BI Desktop. If a refresh asks for a source location, point it to the bundled CSV. Clear all filters before comparing totals with the table above.

[Additional screenshots](HR_Attrition_Dashboard/Dashboard_Images) · [Editable report](docs/attrition-report.docx)
