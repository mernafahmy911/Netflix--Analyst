# 🎬 Netflix Movies & TV Shows Analysis

## 📊 Project Overview

This project presents a comprehensive Exploratory Data Analysis (EDA) of Netflix's content library using Python. The analysis explores movies and TV shows across multiple dimensions, including content types, release years, ratings, countries, genres, durations, and TV show seasons to uncover meaningful trends and insights.

---

## 🎯 Objectives

* Clean and preprocess the Netflix dataset.
* Explore the distribution of Movies and TV Shows.
* Analyze content trends over time.
* Identify the most popular countries, ratings, genres, and directors.
* Investigate TV show season patterns and characteristics.
* Create visualizations to support data-driven insights.

---

## 📁 Dataset

**Source:** `netflix_titles.csv`

**Records:** 8,809

**Features:** 26 columns

### Key Columns

* show_id
* type
* title
* director
* cast
* country
* date_added
* release_year
* rating
* duration
* listed_in
* description

---

## 🛠️ Technologies & Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Datetime

---

## 📋 Project Workflow

### 1. Data Loading

* Imported the dataset using Pandas.
* Resolved encoding issues using:

```python
encoding='iso-8859-1'
```

---

### 2. Data Exploration

* Examined dataset structure and dimensions.
* Reviewed data types and summary statistics.
* Identified missing values and duplicate records.

---

### 3. Data Cleaning

* Removed unnecessary columns (`Unnamed: 12` to `Unnamed: 25`).
* Removed duplicate records.
* Handled missing values.
* Converted `date_added` into datetime format.
* Extracted:

  * Year
  * Month
  * Day

from the `date_added` column.

---

### 4. Feature Engineering

#### Content Categories

Created a new `category` feature by extracting the primary genre from `listed_in`.

Standardized category names for consistency:

| Original    | Standardized |
| ----------- | ------------ |
| Stand       | Stand-Up     |
| Dramas      | Drama        |
| TV Dramas   | Drama        |
| TV Comedies | Comedies     |
| TV Sci-Fi   | Sci-Fi       |

#### Duration Processing

* Extracted numerical duration values from the `duration` column.
* Created a `Season` feature for TV Shows.

---

## 🔍 Exploratory Data Analysis

### Content Distribution

* Movies vs TV Shows
* Content Ratings
* Genre Categories

### Temporal Analysis

* Release Year Trends
* Content Added by Year, Month, and Day
* Duration Distribution
* Content Growth Over Time

### Geographic Analysis

* Top Producing Countries
* Country-wise Content Distribution

### Director Analysis

* Top Directors by Number of Titles

### TV Show Season Analysis

* Distribution of Shows by Number of Seasons
* Comparison of:

  * Ratings
  * Countries
  * Categories
  * Directors
  * Release Years

---

## 📊 Visualizations

| Visualization             | Purpose                               |
| ------------------------- | ------------------------------------- |
| Pie Charts                | Movies vs TV Shows Distribution       |
| Bar Charts                | Countries, Ratings, Genres, Directors |
| Line Charts               | Release Year Trends                   |
| Boxplots                  | Duration & Date Analysis              |
| Distribution Plots        | Release Year Density                  |
| Interactive Plotly Charts | Countries & Ratings Analysis          |
| Grouped Bar Charts        | TV Show Season Analysis               |

---

## 📈 Key Insights

### Content Distribution

* Movies dominate Netflix's catalog.
* TV Shows represent a smaller portion of the platform's content.

### Top Producing Countries

1. United States
2. India
3. United Kingdom
4. Canada
5. Spain

### Most Common Ratings

* TV-MA
* TV-14
* R
* PG-13
* TV-PG

### Most Popular Categories

* Drama
* Comedies
* Action & Adventure
* Children & Family
* Documentaries

### Content Growth

* Significant growth in content additions since 2015.
* Peak production occurred around 2018.

### Top Directors

* Raúl Campos & Jan Suter
* Marcus Raboy
* Jay Karas
* Cathy Garcia-Molina
* Jay Chapman

### TV Show Season Insights

* Single-season shows are the most common.
* One-season shows have the greatest diversity in countries, genres, and directors.
* Multi-season shows indicate higher audience retention and long-term success.
* Long-running shows (10+ seasons) are relatively rare.

---

## 💡 Recommendations

### Content Strategy

* Continue investing in Drama and Comedy genres due to their popularity.

### Regional Expansion

* Focus on high-performing markets such as the United States and India.

### Audience Preferences

* TV-MA content dominates the platform, indicating strong demand for mature content.

### Growth Opportunities

* Maintain content expansion strategies that have driven growth since 2015.

### Director Collaboration

* Strengthen partnerships with directors who consistently produce successful content.

### TV Show Planning

* Use single-season productions to diversify content offerings.
* Develop selected multi-season series to improve audience retention and engagement.

---

## 🚀 Project Highlights

✅ Data Cleaning & Preprocessing

✅ Feature Engineering

✅ Exploratory Data Analysis (EDA)

✅ Interactive & Static Visualizations

✅ Trend Analysis

✅ Geographic Analysis

✅ TV Show Season Analysis

✅ Data-Driven Recommendations

---

## 📌 Conclusion

This analysis provides valuable insights into Netflix's content portfolio, highlighting trends in content production, audience preferences, regional contributions, and TV show performance. The findings can support strategic decision-making for content acquisition, production planning, and audience engagement initiatives.
