# HR Analytics: Employee Attrition Analysis

Analysis of the IBM HR Analytics Employee Attrition dataset using Python (EDA) and Power BI (dashboard).

**Dataset:** [IBM HR Analytics Employee Attrition (Kaggle)](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset), 1,470 employees, 35 columns, no missing values.

## Dashboard

![Dashboard](dashboard.png.png)

![Correlation heatmap](heatmap.png)

## Key findings

| Factor | Finding |
|---|---|
| Overall | 237 of 1,470 employees left (16.1%) |
| Overtime | 30.5% attrition with overtime vs 10.4% without (about 3x) |
| Department | Sales 20.6%, Human Resources 19.0%, Research & Development 13.8% |
| Age | Highest at 18-25 (35.8%), lowest at 36-40 (9.1%) |
| Job satisfaction | Level 1: 22.8%, level 4: 11.3% |

## Top 3 attrition drivers

1. **Low salary:** the lowest income quartile has 29.3% attrition vs 10.3% in the highest quartile.
2. **Long distance from home:** attrition rises from 12.9% (1-2 km) to 20.6% (15-29 km).
3. **Low job involvement:** 33.7% at level 1 vs 9.0% at level 4.

## Recommendations

- **Salary revision for the 30-40 age group,** focused on lower earners. Within this group, the lowest-paid third has 20.3% attrition vs 9.7% for the highest-paid third.
- **Work-from-home policy,** starting with employees who live far from the office.

## Project steps

1. **Python EDA** (`HR_Attrition_EDA.ipynb`): attrition rate by age, department, job satisfaction and overtime; analysis of the top drivers.
2. **Power BI dashboard** (`HR_ATTRITION_DASHBOARD.pbix`): attrition by department (bar), age vs salary (scatter), correlation heatmap.
3. **Final report:** findings and recommendations above.

## Files

- `HR_Attrition_EDA.ipynb`: Python EDA notebook
- `HR_ATTRITION_DASHBOARD.pbix`: Power BI dashboard
- `WA_Fn-UseC_-HR-Employee-Attrition.csv`: dataset
- `dashboard.png`, `heatmap.png`: dashboard screenshot and correlation heatmap

## How to run

1. Download the files into one folder.
2. Open `HR_Attrition_EDA.ipynb` in Jupyter Notebook (Anaconda) and run all cells.
3. Open the `.pbix` file in Power BI Desktop to view the dashboard.

## Tools

Python (pandas, matplotlib, seaborn), Jupyter Notebook, Power BI

## Limitations

This is a sample dataset. The findings show association, not proof of cause. Ages 30-40 have lower attrition overall (13.8%), so the salary recommendation targets lower earners within that group.
