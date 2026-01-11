# Demographic Distribution Analysis Project

## 📋 Project Overview
This project analyzes age and gender distributions using the UCI Adult Census Income Dataset (1994 data). The goal was to create comprehensive visualizations and derive insights about population demographics.

**Internship Task**: Create bar charts/histograms to visualize distribution of categorical or continuous variables in a population.

## 🎯 Project Objectives
- Analyze age distribution (continuous variable) using histograms and statistical measures
- Visualize gender distribution (categorical variable) using bar and pie charts
- Create combined analysis (age by gender) for deeper insights
- Build interactive Power BI dashboard for business intelligence
- Extract meaningful demographic insights from census data


## 🔧 Technologies Used
- **Python 3.x**: Primary analysis language
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn
- **Google Colab**: Cloud-based Jupyter environment
- **Power BI Desktop**: Business intelligence dashboard
- **DAX Formulas**: For Power BI measures and calculations

## 📊 Dataset Information
**Source**: UCI Machine Learning Repository - Adult Census Income Dataset  
**Records**: 32,561 individuals (after cleaning)  
**Time Period**: 1994 US Census data  
**Key Variables**: Age, Gender, Income, Education, Occupation, Hours-per-week

### Data Cleaning Steps:
1. Removed missing values (represented as '?')
2. Standardized gender values ('Male', 'Female')
3. Created age groups for categorical analysis
4. Processed income into binary classification

## 📈 Key Visualizations Created

### 1. Age Distribution Analysis
- **Histogram with KDE**: Shows frequency distribution of ages
- **Box Plot**: Displays statistical measures (mean, median, quartiles)
- **Insights**: Most common age range, outliers, central tendencies

### 2. Gender Distribution Analysis
- **Bar Chart**: Count of males vs females with percentages
- **Pie Chart**: Proportional representation of genders
- **Insights**: Gender ratio, population proportions

### 3. Combined Analysis
- **Age by Gender Comparison**: Box plots showing age distribution for each gender
- **Age Group Breakdown**: Population distribution across predefined age brackets
- **Interactive Features**: Cross-filtering between visuals

## 📋 Key Findings

### Demographic Insights:
- **Most Common Age Group**: 25-34 years (32% of population)
- **Gender Distribution**: 67% Male, 33% Female (≈2:1 ratio)
- **Age Range**: 17-90 years, Average age: 38.6 years
- **Working Population**: Peak in 35-44 age group

### Statistical Summary:
- **Total Records Analyzed**: 32,561
- **Age Statistics**: 
  - Minimum: 17 years
  - Maximum: 90 years  
  - Mean: 38.6 years
  - Median: 37.0 years
  - Standard Deviation: 13.6 years

## 🚀 How to Run This Project

### Option 1: Google Colab (Recommended)
1. Upload `demographic_analysis.ipynb` to Google Colab
2. Run cells sequentially
3. Visualizations will auto-generate
4. Download generated PNG files

### Option 2: Local Python Environment
```bash
# Clone repository
git clone [repository-url]

# Install dependencies
pip install -r requirements.txt

# Run Jupyter notebook
jupyter notebook demographic_analysis.ipynb

### Option 3: Power BI Dashboard
Open Demographic_Dashboard.pbix in Power BI Desktop
Ensure powerbi_main_data.csv is in same folder
Refresh data connection if needed
Interact with slicers and visualizations

📝 Project Requirements Met
✅ Task Requirement: Create bar chart/histogram for age distribution
✅ Enhanced Delivery: Multiple visualization types (histogram, box plot, pie chart, bar chart)
✅ Statistical Analysis: Mean, median, standard deviation calculations
✅ Interactive Component: Power BI dashboard with filters
✅ Professional Documentation: Complete README and project report


💡 Skills Demonstrated
Data Cleaning & Preprocessing: Handling missing values, standardization
Data Visualization: Creating effective charts with Matplotlib/Seaborn
Statistical Analysis: Calculating and interpreting demographic statistics
Business Intelligence: Building interactive Power BI dashboards
DAX Programming: Creating measures and calculations in Power BI
Project Documentation: Professional reporting and presentation

🎯 Business Applications
This analysis can help:
HR Departments: Understand workforce demographics
Marketing Teams: Target specific age/gender segments
Policy Makers: Design age-appropriate programs
Business Strategy: Identify market opportunities based on demographics