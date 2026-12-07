# 📱 Play Store App Review Analysis

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on Google Play Store applications and user reviews to uncover market trends, application performance, customer preferences and user sentiments.

The objective is to provide actionable business insights that help developers improve application quality, customer satisfaction and pricing strategies.

## 🎯 Business Objectives

- Identify popular application categories.
- Analyse application ratings and installation patterns.
- Compare free and paid applications.
- Understand application pricing strategies.
- Analyse customer sentiments and satisfaction.
- Identify factors associated with application popularity.
- Provide data-driven business recommendations.

## 🛠️ Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Exploratory Data Analysis (EDA)

## 📂 Dataset Description

| Dataset | Original Records | Cleaned Records |
|---|---:|---:|
| Play Store Data | 10,841 | 9,659 |
| User Reviews | 64,295 | 29,692 |

The datasets contain information about application categories, ratings, installations, reviews, pricing, content ratings and customer sentiments.

## 🧹 Data Cleaning and Preprocessing

- Removed duplicate records.
- Handled missing values.
- Removed invalid and inconsistent records.
- Converted columns into appropriate data types.
- Standardised application sizes, prices and installation counts.
- Performed feature engineering.
- Aggregated and merged application-level sentiment information.
- Validated cleaned datasets.

## 📊 Exploratory Data Analysis

The project includes 15 visualisations:

1. Top 10 App Categories by Number of Applications
2. Distribution of App Ratings
3. Distribution of Free and Paid Applications
4. Top 10 App Categories by Average Rating
5. Top 10 App Categories by Total Installations
6. Comparison of Free and Paid App Ratings
7. Relationship Between Installations and Reviews
8. Relationship Between App Size and Rating
9. Distribution of App Content Ratings
10. Price Distribution of Paid Applications
11. Distribution of User Sentiments
12. Sentiment Distribution Across App Categories
13. Distribution of Sentiment Polarity
14. Correlation Heatmap
15. Pair Plot of Numerical Variables

## 🔍 Key Findings

- The Family category contains the highest number of applications.
- Gaming, Communication and Tools lead in total reported installations.
- Free applications account for 92.2% of the dataset.
- Paid applications have an average rating of 4.26 compared to 4.17 for free applications.
- Installations and reviews have a strong positive correlation of 0.63.
- Application size has a very weak correlation of 0.063 with user ratings.
- Approximately 64% of user reviews are positive, 21.3% are negative and 14.7% are neutral.

## 💡 Business Recommendations

- Focus on application quality and user experience.
- Explore suitable freemium and subscription-based monetisation strategies.
- Monitor customer feedback and address negative reviews.
- Optimise application performance and storage requirements.
- Explore categories with strong download reach.
- Regularly track application performance metrics.

## ⚠️ Limitations

- Sentiment information is available for only 816 matching applications.
- Some applications have missing ratings and sizes.
- Installation counts represent reported minimum download figures.
- Revenue and active user information are unavailable.
- Correlation does not imply causation.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab.
3. Upload the required datasets to the Colab environment.
4. Install the required Python libraries if necessary.
5. Run all notebook cells sequentially.

## 📝 Conclusion

This project demonstrates how exploratory data analysis can transform raw application data and customer feedback into meaningful business insights. The findings can support better decision-making, improved customer satisfaction and effective application development strategies.

## 👩‍💻 Author

**Yashi Gill**

B.Tech – Computer Science and Engineering

Skills: Python | SQL | Excel | Power BI | Data Analytics
