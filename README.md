📊 Customer Churn Analysis 🧠 Overview

This project focuses on analyzing customer churn behavior for a telecom company using Python. The goal is to identify the key factors that lead to customer attrition and provide actionable insights that can help improve customer retention and business decision-making.

The analysis includes data cleaning, exploratory data analysis (EDA), and visualization using powerful Python libraries — NumPy, Pandas, Seaborn, and Matplotlib.

🗂️ Dataset

The dataset used is 50k+ records Customer Churn.csv, which contains customer-level information such as demographics, account details, service subscriptions, and churn status.

Key Columns

CustomerID – Unique identifier for each customer

Gender – Male or Female

SeniorCitizen – Indicates if the customer is a senior citizen

Tenure – Number of months the customer has stayed with the company

Contract – Type of contract (Month-to-month, One year, Two year)

TotalCharges – Total amount charged to the customer

Churn – Indicates whether the customer has churned or not

🧩 Tools and Libraries Used

NumPy – For numerical operations and handling arrays

Pandas – For data cleaning, manipulation, and exploration

Seaborn – For advanced statistical data visualization

Matplotlib – For creating charts and plots

🔍 Data Cleaning and Preparation

Replaced blank entries in TotalCharges with 0 and converted data type from object to float.

Removed duplicate entries using CustomerID.

Converted binary SeniorCitizen values (0/1) into categorical labels ("Yes"/"No") for better readability.

📈 Exploratory Data Analysis (EDA) The following analyses and visualizations were performed:

Overall Churn Rate

About 26.54% of total customers have churned, highlighting a significant retention challenge.

Churn by Gender

Churn rate is almost evenly distributed between male and female customers, showing gender has minimal influence.

Churn by Senior Citizen Status

Around 42–45% of senior citizens churned, compared to 23–25% among younger customers.

Indicates senior customers are more likely to leave, possibly due to usability or cost concerns.

Churn by Tenure

Customers with short tenures (1–2 months) have a much higher churn rate.

Long-term customers (2+ years) show strong loyalty, with churn below 10%.

Churn by Contract Type

Month-to-month customers have the highest churn rate (40–45%).

Customers with one- or two-year contracts churn much less (10–15%).

📊 Visualizations

Pie chart showing the overall churn percentage.

Countplots comparing churn with demographic and service factors.

Histogram of tenure showing churn tendency over time.

Stacked bar chart visualizing churn percentage among senior citizens.

These visuals effectively highlight which customer groups are at higher churn risk and how contract type and tenure impact retention.

💡 Key Insights

26.54% of customers have churned.

Senior citizens are more likely to churn.

Short-term customers tend to leave early.

Month-to-month contracts are strongly linked to high churn.

Gender does not significantly impact churn.

🧭 Conclusion

The analysis concludes that contract type, tenure length, and senior citizen status are the most influential factors driving churn. To reduce churn, the telecom company should focus on:

Improving the onboarding experience for new users.

Offering discounts or benefits for long-term contracts.

Providing senior-friendly plans and support services.

🚀 How to Run the Notebook

Clone this repository:

git clone https://github.com//Customer-Churn-Analysis.git cd Customer-Churn-Analysis

Install the required libraries:

pip install numpy pandas seaborn matplotlib

Run the Jupyter Notebook:

Jupyter Notebook TCA.ipynb

📂 Project Structure Customer-Churn-Analysis/ │ ├── Customer Churn.csv # Dataset ├── TCA.ipynb # Jupyter Notebook file ├── README.md # Project documentation └── requirements.txt # (Optional) List of dependencies
