# 📊 HR Data Analytics

## 📌 Project Overview

This project focuses on analyzing Human Resources (HR) data using **Python and Power BI**. The main objective is to clean, process, analyze, and visualize employee data to identify meaningful insights that support data-driven HR decision-making.

The project uses a detailed HR dataset containing employee information, performance, engagement, satisfaction, training, and employment status.

Python was used for data cleaning, preprocessing, exploratory data analysis, statistical analysis, and visualization. Power BI was used to develop an interactive HR Analytics Dashboard to present key workforce insights through visualizations and performance indicators.

## 🎯 Project Objectives

- Clean and prepare raw HR data.
- Identify and handle duplicate records.
- Explore employee demographics and employment status.
- Analyze employee performance and engagement.
- Examine employee satisfaction and training outcomes.
- Analyze employee joining trends.
- Perform statistical analysis to identify relationships among numerical variables.
- Develop an interactive HR Analytics Dashboard using Power BI.
- Generate meaningful insights and practical recommendations.

## 📁 Dataset Information

**Original Dataset:** `Messy_HR_Dataset_Detailed.csv`

**Cleaned Dataset:** `HR_Data_Analytics_Cleaned.csv`

- Original dataset: 3,150 rows and 39 columns.
- Removed 150 duplicate records.
- Removed 14 unnecessary columns.
- Final cleaned dataset: 3,000 rows and 25 columns.

## 🛠️ Tools and Technologies

**Programming and Data Analysis**
- Python
- Jupyter Notebook
- Pandas
- NumPy

**Data Visualization**
- Matplotlib
- Seaborn

**Business Intelligence**
- Microsoft Power BI

## ⚙️ Project Workflow

### 1. 📥 Data Loading

Imported the required Python libraries and loaded the original HR dataset using Pandas.

### 2. 🔍 Data Exploration

Explored the dataset using:

- `head()`
- `tail()`
- `shape`
- `info()`
- `describe()`
- `isnull().sum()`

### 3. 🧹 Data Cleaning

- Checked for missing values.
- Identified and removed duplicate records.
- Removed unnecessary columns.
- Checked data types and data consistency.
- Prepared the dataset for analysis.

### 4. 📊 Exploratory Data Analysis (EDA)

Analyzed employee information, including:

- Employee status
- Department distribution
- Performance scores
- Employee engagement
- Employee satisfaction
- Work-life balance
- Training outcomes
- Training costs and duration
- Employee joining trends

### 5. 📈 Statistical Analysis and Data Visualization

Performed statistical analysis, including Spearman correlation analysis, to explore relationships among selected numerical HR variables.

Created visualizations using Matplotlib and Seaborn to understand patterns and trends in the dataset.

### 6. 📊 Power BI Dashboard Development

Developed an interactive HR Analytics Dashboard using Microsoft Power BI to present workforce insights through KPI cards, charts, and interactive slicers.

The dashboard includes six pages:

1. **Project Cover** – Introduces the HR Data Analytics project and its technologies.
2. **Executive Overview** – Presents key workforce KPIs, employee status, department distribution, and hiring trends.
3. **Workforce Analysis** – Explores employee type, pay zone, business unit, employee classification, and geographical distribution.
4. **Performance & Experience** – Examines employee performance, ratings, satisfaction, engagement, and work-life balance.
5. **Training & Development** – Analyzes training participation, training outcomes, training types, costs, and duration.
6. **Insights & Recommendations** – Summarizes key findings, practical HR recommendations, and the overall project conclusion.

The dashboard includes interactive navigation and Business Unit and Department slicers to support workforce analysis.

## 📊 Python Data Visualizations

### 1. Employee Status Distribution

![Employee Status Distribution](charts/Chart-01-Employee-Status.png)

### 2. Employee Distribution by Department

![Employee Distribution by Department](charts/Chart-02-Department-Distribution.png)

### 3. Performance Score Distribution

![Performance Score Distribution](charts/Chart-03-Performance-Score.png)

### 4. Employee Engagement Distribution

![Employee Engagement Distribution](charts/Chart-04-Employee-Engagement.png)

### 5. Satisfaction by Department

![Satisfaction by Department](charts/Chart-05-Employee-Satisfaction.png)

### 6. Training Outcome Distribution

![Training Outcome Distribution](charts/Chart-06-Training-Outcome.png)

### 7. Training Cost by Training Type

![Training Cost by Training Type](charts/Chart-07-Training-Cost.png)

### 8. Performance by Department Heatmap

![Performance by Department Heatmap](charts/Chart-08-Department-Performance.png)

### 9. Engagement vs Satisfaction Bubble Chart

![Engagement vs Satisfaction Bubble Chart](charts/Chart-09-Engagement-vs-Satisfaction.png)

### 10. Employee Joining Trend

![Employee Joining Trend](charts/Chart-10-Employee-Joining-Trend.png)

## 📊 Power BI Dashboard Preview

The following screenshots showcase the six pages of the completed interactive HR Analytics Dashboard.

### 1. Project Cover

![Project Cover](powerbi-dashboard/01-Project-Cover.png)

### 2. Executive Overview

![Executive Overview](powerbi-dashboard/02-Executive-Overview.png)

### 3. Workforce Analysis

![Workforce Analysis](powerbi-dashboard/03-Workforce-Analysis.png)

### 4. Performance & Experience

![Performance and Experience](powerbi-dashboard/04-Performance-Experience.png)

### 5. Training & Development

![Training and Development](powerbi-dashboard/05-Training-Development.png)

### 6. Insights & Recommendations

![Insights and Recommendations](powerbi-dashboard/06-Insights-Recommendations.png)

📥 **Download the Power BI Dashboard:**
[HR Data Analytics Dashboard (.pbix)](powerbi-dashboard/HR-Data-Analytics-Dashboard.pbix)

## 💡 Key Insights

### 👥 Employee Insights

- The cleaned dataset contains 3,000 unique employee records.
- Approximately 81.9% of employees are active.
- Voluntary terminations account for approximately 10.7% of the workforce.
- Production has the largest workforce, with 2,020 employees (67.3%).

### 📊 Performance Insights

- A total of 2,361 employees fully meet performance expectations.
- 270 employees fall under Needs Improvement or Performance Improvement Plan (PIP).
- Employees terminated for cause have the highest average rating (3.09), while future-start employees have the lowest (2.84).

### 💬 Engagement and Satisfaction Insights

- Engagement scores range from 1 to 5, with score 1 being the most frequent.
- Admin Offices has the lowest average satisfaction score of approximately 2.51.
- The Executive Office has the highest average engagement score of approximately 3.38.
- The Executive Office also has the highest average work-life balance score of approximately 3.29.
- Spearman correlation analysis indicates very weak relationships among the selected numerical HR variables.

### 🎓 Training Insights

- Incomplete training is the largest outcome group, with 775 records (25.8%).
- Internal training has a higher completion rate (27.24%) than external training (24.08%).
- External training has higher incomplete and failure rates.
- Average training costs and durations are relatively similar across training outcomes.

### 📅 Hiring Insights

- Employee joining trends were highest in 2022, with approximately 620 records.
- Employee joining numbers decreased in 2023.
- The available joining dates cover only part of 2018 and 2023, so these years require careful interpretation.

## 🚀 Recommendations

Based on the analysis:

- **Employee Retention:** Investigate voluntary employee exits and strengthen employee retention strategies.
- **Workforce Planning:** Ensure appropriate staffing and resource allocation in the Production department.
- **Performance Development:** Provide targeted training and support for employees needing performance improvement.
- **Employee Engagement:** Introduce suitable initiatives to improve employee participation and motivation.
- **Employee Satisfaction:** Investigate factors contributing to lower satisfaction in Admin Offices.
- **Training Completion:** Identify reasons for incomplete training and improve programme completion rates.
- **Training Evaluation:** Regularly compare internal and external training outcomes.
- **Training Budget Management:** Monitor training costs and outcomes to support effective budget allocation.
- **Employee Well-being:** Develop initiatives to improve engagement, satisfaction, and work-life balance.
- **Hiring and Workforce Planning:** Use historical joining trends to support future recruitment planning.

## ⚠️ Limitations

- The `ExitDate` column contains 1,467 missing values.
- These missing records are associated with active employees; however, some active employees also have recorded exit dates. The reason for this inconsistency is not confirmed.
- The analysis is based on 3,000 unique employee records and may not represent all workforce situations.
- The dataset does not provide detailed explanations for employee turnover, low engagement, or satisfaction.
- Spearman correlation identifies monotonic relationships but does not establish cause-and-effect relationships.
- The dataset does not fully measure the long-term impact of training on employee performance.
- Joining dates cover only part of 2018 and 2023, limiting direct annual comparisons.
- Numerical employee feedback scores are available, but detailed employee comments are not included.

## 🔮 Future Scope

- Develop employee attrition prediction models using machine learning techniques.
- Conduct deeper analysis to identify factors associated with employee turnover.
- Include employee comments and feedback to better understand engagement and satisfaction.
- Examine the long-term relationship between training programmes and employee performance.
- Apply workforce forecasting techniques to support future recruitment planning.
- Integrate regularly updated HR records to monitor workforce trends over time.
- Explore additional statistical and predictive analytical techniques to generate deeper HR insights.

## 🗂️ Repository Structure

```text
HR-Data-Analytics/
│
├── HR_Data_Analytics_project.ipynb
├── Messy_HR_Dataset_Detailed.csv
├── HR_Data_Analytics_Cleaned.csv
├── README.md
│
├── charts/
│   ├── Chart-01-Employee-Status.png
│   ├── Chart-02-Department-Distribution.png
│   ├── Chart-03-Performance-Score.png
│   ├── Chart-04-Employee-Engagement.png
│   ├── Chart-05-Employee-Satisfaction.png
│   ├── Chart-06-Training-Outcome.png
│   ├── Chart-07-Training-Cost.png
│   ├── Chart-08-Department-Performance.png
│   ├── Chart-09-Engagement-vs-Satisfaction.png
│   └── Chart-10-Employee-Joining-Trend.png
│
└── powerbi-dashboard/
├── 01-Project-Cover.png
├── 02-Executive-Overview.png
├── 03-Workforce-Analysis.png
├── 04-Performance-Experience.png
├── 05-Training-Development.png
├── 06-Insights-Recommendations.png
└── HR-Data-Analytics-Dashboard.pbix
```

## ▶️ How to Run This Project

### Python Analysis

1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn`

4. Open `HR_Data_Analytics_project.ipynb` in Jupyter Notebook.
5. Make sure the CSV files are in the same project directory.
6. Run the notebook cells step by step.

### Power BI Dashboard

1. Open Microsoft Power BI Desktop.
2. Open the HR Analytics Power BI report file, if included in the repository.
3. Explore the dashboard pages using the navigation bar.
4. Use the Business Unit and Department slicers to interact with the report.

## 📝 Conclusion

This HR Data Analytics project demonstrates how Python and Power BI can be used together to transform raw Human Resources data into meaningful insights.

Python was used for data cleaning, preprocessing, exploratory data analysis, statistical analysis, and data visualization. Power BI was used to develop an interactive dashboard presenting key workforce metrics and analytical findings.

The project provided insights into employee status, workforce distribution, performance, engagement, satisfaction, work-life balance, training outcomes, training costs, and employee joining trends.

The findings highlighted areas requiring further attention, particularly employee retention, performance development, employee engagement, satisfaction, and training completion.

Overall, this project demonstrates the practical application of Python-based data analytics and Power BI dashboard development to support informed, data-driven HR decision-making.

## 👩‍💻 Author

**Deepthi D**

🎓BSc Computer Science Graduate

   Aspiring Data Analyst
