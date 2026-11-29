
# 📊 HR Data Analytics 

## 📌 Project Overview

This project focuses on analyzing Human Resources (HR) data using Python. The main objective is to clean, process, analyze, and visualize employee data to identify useful insights that can support HR decision-making.

The project uses a detailed HR dataset containing employee information, performance, engagement, satisfaction, training, and employment status.

## 🎯 Project Objectives

- Clean and prepare raw HR data.
- Identify and handle duplicate records.
- Explore employee demographics and employment status.
- Analyze employee performance and engagement.
- Examine employee satisfaction and training outcomes.
- Visualize important HR metrics using charts.
- Generate meaningful insights and recommendations.

## 📁 Dataset Information

**Original Dataset:** `Messy_HR_Dataset_Detailed.csv`

**Cleaned Dataset:** `HR_Data_Analytics_Cleaned.csv`

- Original dataset: 3,150 rows and 39 columns.
- Removed 150 duplicate records.
- Removed 14 unnecessary columns.
- Final cleaned dataset: 3,000 rows and 25 columns.

## 🛠️ Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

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
- Training outcomes
- Joining trends

### 5. 📈 Data Visualization

Created charts using Matplotlib and Seaborn to understand patterns and relationships in the HR dataset.

## 📊 Data Visualizations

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

## 💡 Key Insights

### 👥 Employee Insights

- The cleaned dataset contains 3,000 employee records.
- Approximately 81.9% of employees are active.
- The Production department has the highest employee count, with 2,020 employees.

### 📊 Performance Insights

- "Fully Meets" is the most common employee performance category.
- Performance patterns vary across departments.

### 💬 Engagement and Satisfaction Insights

- Engagement scores show differences among employees.
- The Admin Offices department has the lowest average satisfaction score of approximately 2.51.
- The Executive Office has the highest average work-life balance score of approximately 3.29.
- Engagement and satisfaction show relatively weak correlation in the dataset.

### 🎓 Training Insights

- Approximately 25.8% of training records have incomplete outcomes.
- Internal training completion rate is approximately 27.24%.
- External training completion rate is approximately 24.08%.

### 📅 Hiring Insights

- Employee joining trends vary across years.
- The highest hiring activity was observed around 2022.

## 🚀 Recommendations

Based on the analysis:

- Improve employee engagement through regular feedback and recognition.
- Focus on departments with lower satisfaction scores.
- Encourage employees to complete training programs.
- Monitor employee performance regularly.
- Improve work-life balance and employee support.
- Use HR analytics to support better workforce planning.

## ⚠️ Limitations

- Some missing values remain in the ExitDate column.
- The dataset may contain inconsistencies in employee exit information.
- The analysis is based on the available dataset and does not establish cause-and-effect relationships.

## 🔮 Future Scope

- Build an interactive HR dashboard using Power BI.
- Develop employee attrition prediction models.
- Perform deeper analysis of employee retention.
- Apply machine learning techniques to HR data.
- Explore additional factors affecting employee satisfaction and performance.

## 🗂️ Repository Structure

HR-Data-Analytics-Python-Project/

├── HR_Data_Analytics_Project.ipynb

├── Messy_HR_Dataset_Detailed.csv

├── HR_Data_Analytics_Cleaned.csv

├── README.md

└── charts/

    ├── Chart-01-Employee-Status.png

    ├── Chart-02-Department-Distribution.png

    ├── Chart-03-Performance-Score.png

    ├── Chart-04-Employee-Engagement.png

    ├── Chart-05-Employee-Satisfaction.png

    ├── Chart-06-Training-Outcome.png

    ├── Chart-07-Training-Cost.png

    ├── Chart-08-Department-Performance.png

    ├── Chart-09-Engagement-vs-Satisfaction.png

    └── Chart-10-Employee-Joining-Trend.png

## ▶️ How to Run This Project

1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

   `pip install pandas numpy matplotlib seaborn`

4. Open `HR_Data_Analytics_Project.ipynb` in Jupyter Notebook.
5. Make sure the CSV files are in the same project directory.
6. Run the notebook cells step by step.

## 📝 Conclusion

This HR Data Analytics project demonstrates how Python can be used to clean, analyze, and visualize Human Resources data.

The analysis provides insights into employee distribution, performance, engagement, satisfaction, training, and hiring trends.

This project helped develop practical skills in Python programming, data cleaning, exploratory data analysis, and data visualization.

## 👩‍💻 Author

**Deepthi D**

BSc Computer Science Graduate  
Aspiring Data Analyst
