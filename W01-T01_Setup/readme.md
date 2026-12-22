## Project: Titanic Dataset Exploratory Data Analysis (EDA)

### 🛠️ What Has Been  Done

1. **Data Loading:** Read the dataset using `pandas` and checked the dimensions.
2. **Initial Preview:** Displayed the first  records to understand the columns and feature formats.
3. **Data Quality Audit:** Used structural metadata inspection to map missing values across all features.
4. **Statistical Summarization:** Generated descriptive statistics (mean, standard deviation, percentiles) for all numerical features to capture baseline distributions.

###  3 Things Learned
* **Dataset Scale & Demographics:** The dataset profiles **891 passengers** across 12 distinct attributes. The average passenger age in this sample was **~29.7 years**, and only about **38.3% survived**.
* **Significant Data Gaps (Missing Values):** There are critical missing values across three key columns that require preprocessing: `Age` (177 missing entries), `Cabin` (687 missing entries, making it highly incomplete), and `Embarked` (2 missing entries).
* **Economic Disparity in Fares:** The ticket fares vary heavily, with a mean price of **$32.20** but an extreme maximum fare of **$512.32**, indicating a highly skewed distribution and the presence of high-paying outliers.


