```markdown
# Titanic Dataset EDA: Key Insights

This document summarizes the core findings from the Exploratory Data Analysis (EDA) of the Titanic passenger dataset.

## 📊 Summary of Insights

### 1. Gender Disparity
* **Finding**: Females had a significantly higher survival rate (**~74.2%**) compared to males (**~18.9%**).
* **Context**: This is highly visible in the groupby outputs and the "Survival Rate by Sex" bar charts, reflecting the historic 'women and children first' evacuation protocol.

### 2. Class Privilege
* **Finding**: Passengers in First Class (*1st class*) achieved a survival rate of **~62.9%**.
* **Context**: Conversely, Third Class (*3rd class*) passengers saw a survival rate of only **~24.2%**, showing a strong socioeconomic gradient in survival odds.

### 3. Age & Class Correlation
* **Finding**: Higher class passengers tended to be significantly older on average.
* **Context**: The median age of 1st class passengers was around **37 years**, whereas the median age of 3rd class passengers was around **24 years**.

### 4. Fare Skewness
* **Finding**: Ticket fares exhibited an extremely skewed distribution.
* **Context**: The vast majority of passengers paid under **50 units** for their tickets, while a small, elite group paid premium fares scaling up to **500+ units**.

### 5. Embarkation Port Effect
* **Finding**: Port of embarkation heavily correlated with survival rates.
* **Context**: Passengers who boarded at **Cherbourg** had the highest survival rate (**~55.3%**), whereas those who boarded at **Queenstown (~38.9%)** and **Southampton (~33.6%)** had lower overall survival odds.
```
