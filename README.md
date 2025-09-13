# IMDB Movies Clustering 

## Overview
From 2021 to 2025, movie releases rose significantly due to streaming adoption, post-pandemic recovery, and evolving distribution strategies. Using Python with K-Means clustering and PCA, five distinct film clusters were identified, providing insights into budgets, revenues, ratings, and genres to support strategic decision-making in the film industry.

## Problem
Although film releases surged between 2021 and 2025, many productions struggle to balance budget, profitability, and audience reception. Clustering reveals clear differences—some segments achieve strong ROI and recognition, while others underperform—highlighting the need for better insights to guide production and distribution strategies.

## Objectives
This project aims to analyze and cluster films released between 2021 and 2025 using K-Means and PCA to identify distinct film profiles. The goal is to uncover patterns in budget, profitability, ratings, and genres that can support production houses and distributors in making data-driven decisions for future film strategies.

## Dataset 
- The dataset was scraped from IMDb, focusing on top-grossing movies from 1920–2025 (source: [Kaggle](https://www.kaggle.com/datasets/raedaddala/top-500-600-movies-of-each-year-from-1960-to-2024)).

- From 60,000+ movies, this project focuses only on 500+ films released between 2021–2025.

- After data cleaning and feature engineering, the dataset consists of 26 columns.

- Data cleaning included handling missing values, converting numeric and financial columns, transforming categorical columns into lists, and formatting release dates.

- The selected features include movie attributes (duration, MPA, rating, votes, meta_score, budget, gross, etc.) and engineered columns (release_year, roi, number_of_stars, awards, total_achievement, etc.).

## Data Preprocessing 
- Categorical variables were transformed into numeric form using label encoding.

- Feature values were standardized through the application of the standard scaler.

- Dimensionality reduction was performed to three components, enabling clearer visualization and facilitating clustering while retaining essential information.

## Clustering
- The optimal number of clusters (k) was determined using the KElbowVisualizer and KMeans, resulting in k = 5 with a score of 1831.053.

- Clustering was then performed using the Agglomerative Clustering method with k = 5.

- After clustering, an analysis was conducted to identify the characteristics of each cluster.
## Clusters Profilling
**Cluster 0**

- Budget: Low (median near 0, few outliers >100M USD).
- Meta score: High (65–95).
- Rating: Consistently high (6–8.5).
- ROI: Stable around 1–4 (fairly efficient).
- Achievements: Highest among all clusters.
- Genres: Mainly Drama, followed by Comedy, Adventure, Romance, Period Drama.

➡️ Low-budget, high-quality films that are often acclaimed and reasonably profitable.

**Cluster 1**

- Budget: Low (<100M USD), most common category.
- Meta score: Variable (20–85).
- Rating: Very diverse (1–9.5).
- ROI: Low (median 0.5–1), often break-even or slightly profitable; some outliers ROI 5–10.
- Genres: Mainly Drama, followed by Thriller, Comedy, Action, Horror.

➡️ Mainstream low-budget films, high-risk high-reward: most fail, but some become big hits.

**Cluster 2**

- Budget: High (100–250M USD, with outliers >400M USD).
- Meta score: Moderate (35–85).
- Rating: Consistently good (7–8.5).
- ROI: Highest (median ~4.5), strongly profitable.
- Genres: Mainly Adventure, Action, Sci-Fi, with Superhero, Epic, Fantasy.

➡️ Big-budget blockbusters in action–adventure genres, highly profitable.

**Cluster 3**

- Budget: Very low (similar to Cluster 0).
- Meta score: 50–95 (fairly high).
- Rating: 5–8.5.
- ROI: Lowest (median <1), many financial failures.
- Genres: Mainly Drama, followed by Action, Thriller, Comedy, Romance.

➡️ Indie/low-budget films with decent quality but rarely financially successful.

**Cluster 4**

- Budget: High (many outliers >300M USD).
- Meta score: 35–85.
- Rating: Mixed — lower-budget films (6–8) vs. higher-budget films (often <6).
- ROI: Moderate (median ~2.5), financially safe.
- Achievements: Fewer compared to other clusters despite high budgets.
- Genres: Mainly Adventure, Action, Sci-Fi, Comedy, Fantasy.

➡️ High-budget films with safe financial returns but limited critical acclaim.