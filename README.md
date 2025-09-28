# Job-Satisfaction-Prediction-Project

📌 Project Overview

  This project aims to analyze and predict employee job satisfaction using workplace factors such as:

    Relationship with Supervisor

    Overall Quality of Work Environment
  
    Total Hours Worked per Week
  
    Opportunities for Advancement

The goal is to provide actionable insights for HR and management to improve employee satisfaction and retention.

🛠 Tools & Libraries

Python

Pandas, NumPy

Scikit-learn (Random Forest, XGBoost)

Matplotlib, Seaborn (for visualization)

📊 Dataset Description

The dataset contains the following columns:

| Feature                             | Description                                | Scale   |
| ----------------------------------- | ------------------------------------------ | ------- |
| Job Satisfaction                    | Employee satisfaction score                | 0–100   |
| Relationship with Supervisor        | Employee rating of supervisor relationship | 1–5     |
| Overall Quality of Work Environment | Employee rating of work environment        | 0–10    |
| Total Hours Worked per Week         | Weekly working hours                       | Numeric |
| Opportunities for Advancement       | Rating of advancement opportunities        | 1–5     |

💡 Key Insights

  Overall Quality of Work Environment is the most influential factor affecting job satisfaction.

  Employees with strong supervisor relationships and good advancement opportunities tend to report higher satisfaction.

  Total hours worked per week has a smaller but noticeable impact, with excessive hours slightly lowering satisfaction.

📈 Methodology

  Data Preprocessing

      Checked for missing values and duplicates

      Split features and target variable

  Modeling

      Random Forest Regressor to predict numeric job satisfaction

      Binned predictions into Low/Medium/High for classification insights

  Evaluation Metrics

      Regression: RMSE = 11.38, R² = 0.81

      Classification: Accuracy = 0.67

  Feature Importance

      Ranked factors influencing job satisfaction

      Overall work environment had the highest contribution

📊 Results

  The model explains ~81% of the variance in job satisfaction.

  Predicted scores closely align with actual satisfaction levels.

  Feature importance ranking (descending):

    Overall Quality of Work Environment

    Relationship with Supervisor

    Opportunities for Advancement

    Total Hours Worked per Week

✅ Recommendations

Focus on improving work environment (facilities, culture, ergonomics) to maximize employee satisfaction.

Strengthen supervisor-employee relationships through training and feedback.

Provide clear opportunities for career advancement to retain talent.

Monitor work hours to prevent burnout, which can negatively impact satisfaction.

