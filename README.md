# HR Analytics: Employee Attrition & Workforce Intelligence

## Objective
A mid-sized organisation is experiencing rising employee attrition, impacting productivity and increasing hiring costs. This project analyses workforce data to identify the root causes of attrition, segment high-risk employee groups, and provide actionable recommendations to reduce turnover and improve retention.

## Dataset
IBM HR Analytics | 1,470 employees | 35 variables | Source: Kaggle

## Tools Used
Microsoft Excel (data cleaning, EDA, pivot tables) | Tableau Public (interactive dashboard)

## Live Dashboard
[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/ram.d.patel/viz/HR_Attrition_Dashboard_17965823805500/ExecutiveOverview)

## Methodology
- Removed 3 single-value columns (EmployeeCount, Over18, StandardHours); checked for missing values, duplicates and logical errors (none found).
- Added helper columns: Attrition Flag, Income Band (Low under 3,000; Mid 3,000-5,999; High 6,000-9,999; Very High 10,000+), Tenure Band (0-2, 3-5, 6-10, 10+ years) and Age Group (18-25, 26-35, 36-45, 46+).
- Built 10 KPI pivot tables in Excel, then an interactive two-page dashboard in Tableau Public.
  
## Key Findings
- Overall attrition is **16.1%** (237 of 1,470 employees); 1,233 remain active.
- **Sales** has the highest department attrition rate (20.6%, 92 of 446) vs 13.8% in R&D. R&D loses the most people (133) only because it is 65% of staff.
- **Sales Representatives** have the highest role attrition at **39.8%** (33 of 83), about 2.5x the company average.
- Employees working **overtime** leave at **30.5%** vs 10.4% without overtime, nearly 3x. They are 28% of staff but 54% of leavers, and the gap appears in every age group.
- Employees aged **18-25** leave most often at 35.8% (44 of 123); ages 18-35 are half the workforce but 68% of leavers.
- **Early-tenure** employees (0-2 years) leave at **29.8%** vs 8.1% for those with 10+ years.
- The **Low income band** (under 3,000/month) has 28.6% attrition vs 8.9% for Very High earners; the effect is a cliff at the bottom, not a steady slope.
- **Frequent travellers** leave at 24.9% vs 8.0% for non-travellers (3x).
- **Low satisfaction** flags risk: Job Satisfaction 1 shows 22.8% attrition vs 11.3% for score 4; Work-Life Balance 1 shows 31.3% (small group, 80 employees).
- **No clear link** between years since last promotion and attrition.

## Recommendations
1. **Reduce travel load for frequent travellers:** audit trips, move some to virtual meetings, cap travel days per quarter. Track the Travel_Frequently attrition rate against the 24.9% baseline.
2. **Control overtime:** audit overtime by team, require approval above a threshold, rebalance workloads. Track the attrition rate of overtime workers against 30.5%.
3. **Build an onboarding and early-career programme:** 30-60-90 day plans, mentors, and stay interviews at 3, 6 and 12 months. Track 12-month and 24-month retention of new hires.
4. **Review pay and career paths in entry-level roles:** benchmark pay for Sales Representatives and Laboratory Technicians, and define clear promotion paths. Validate with exit interviews before committing budget.
5. **Use low satisfaction scores as an early-warning flag:** run pulse surveys and follow up within 30 days with anyone scoring 1.

## Limitations
- The data is a single snapshot, so results show association, not proven cause.
- Several groups are small (for example HR roles, ages 18-25, and HR employees with satisfaction 1), so their rates are less stable.
- The dataset has no exit-interview data, so the reasons behind each pattern are hypotheses to test.
- Factors overlap (young, low-paid, short-tenure and overtime often coincide), so no single factor should be read in isolation.

## Files
- [HR_Attrition_Analysis.xlsx](HR_Attrition_Analysis.xlsx): cleaned dataset, data dictionary, data checks and pivot analysis
- [HR Attrition Dashboard.twbx](HR%20Attrition%20Dashboard.twbx): Tableau workbook
- [HR_Attrition_Executive_Summary.pdf](HR_Attrition_Executive_Summary.pdf): two-page summary of the findings and recommendations

## Author
Ram D Patel | https://www.linkedin.com/in/ram-d-patel-6b269330b/
