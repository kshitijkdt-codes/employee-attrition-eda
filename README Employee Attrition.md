# Employee Attrition & Workforce Analytics using Python

## Problem
A company is facing employee turnover and wants to understand which factors are linked to employees leaving, so it can improve retention.

## Dataset
IBM HR Analytics Employee Attrition & Performance: https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset
(1,470 employees, 35 columns. File: `WA_Fn-UseC_-HR-Employee-Attrition.csv`)

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Steps
1. **Data understanding:** checked shape, data types and summary statistics, and wrote a data dictionary
2. **Data cleaning:**
   - No missing values and no duplicate rows were found
   - Dropped 4 columns that carried no information: `EmployeeCount`, `StandardHours` and `Over18` (the same value for every employee) and `EmployeeNumber` (only an ID)
   - Created `AttritionFlag` (1 = left, 0 = stayed) and `AgeGroup`
3. **Outlier check** with the IQR rule: 114 in `MonthlyIncome`, 104 in `YearsAtCompany`, none in `Age` or `DistanceFromHome`. They were kept, as they are real employees (for example, senior staff with high pay and long service)
4. **Analysis** of attrition by department, job role, age group, overtime, income, distance, job satisfaction, work-life balance, business travel, marital status and gender
5. **16 visualisations:** 3 histograms, 3 box plots, 3 bar charts, 2 count plots, 2 scatter plots, 1 correlation heatmap and 2 additional bar charts, each with its purpose and insight
6. **Insights, recommendations and limitations**

## Key Insights
- **Overall:** 237 of 1,470 employees left, an attrition rate of **16.12%**.
- **Overtime:** about **30.5%** of employees who work overtime left, against **10.4%** of those who don't, almost 3 times higher.
- **Pay, age and experience:** employees who left earned less on average (4,787 against 6,833), were younger (33.6 against 37.6 years) and had fewer total working years (8.2 against 11.9). The 18 to 25 age group had the highest attrition (about 36%).
- **Departments and roles:** Sales had the highest attrition among departments (about 21%) and Sales Representative among job roles (about 40%). Senior roles like Manager and Research Director were below 7%.
- **Satisfaction and work-life balance:** about 23% of employees with the lowest job satisfaction (rating 1) left, against about 11% with the highest (rating 4). About 31% of those with the worst work-life balance (rating 1) left.
- **Travel and marital status:** employees who travel frequently left more (24.9%, against 8.0% for non-travellers), and single employees left more (25.5%, against 10.1% for divorced and 12.5% for married employees).
- **Gender:** a small difference (14.8% for female and 17.0% for male employees).
- **Distance from home:** a small link only (average 10.6 for those who left, against 8.9 for those who stayed).
- **Correlation:** no single numeric variable explains attrition strongly. Its correlations with age, income, job level and working years are all weak (about -0.16 to -0.17).

## Recommendations
1. Track attrition regularly and set a target to bring it below the current 16%.
2. Reduce overtime by spreading the workload, hiring extra help in busy periods and paying fairly for any overtime that remains.
3. Review pay for junior and young employees, and give early-career staff clear growth paths, training and mentoring.
4. Look closely at the Sales team, find out why Sales Representatives leave, and improve targets, pay and support there.
5. Run regular satisfaction surveys, act on low scores, and offer flexible working to those with poor work-life balance.

## Limitations
- The dataset is a sample of 1,470 employees and is widely known as a fictional dataset created by IBM, so results may not match a real company.
- Only 237 employees left, so some groups (for example, Sales Representatives and Human Resources) are small and their percentages can change a lot.
- Relationships do not prove cause. For example, overtime is linked with leaving, but it may not be the only reason.
- There is no date column, so trends over time cannot be studied.

## Repository Structure
```
Employee-Attrition-Analysis/
├── Employee_Attrition_EDA.ipynb
├── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── README.md
├── Employee_Attrition_EDA_Report.pdf
└── Employee_Attrition_Presentation.pptx
```

## How to Run
1. Get the dataset file `WA_Fn-UseC_-HR-Employee-Attrition.csv` from this repository, or download it from the Kaggle link above.
2. Open `Employee_Attrition_EDA.ipynb` in Google Colab.
3. Upload the CSV file using the folder icon on the left.
4. Check that the path in the `read_csv` line matches the uploaded file, then run all cells.
