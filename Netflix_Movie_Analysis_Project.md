# Netflix Movie Data Analysis Project

## Overview

This project performs data cleaning, preprocessing, and exploratory data
analysis (EDA) on a Netflix movie dataset containing 9,827 records and 9
attributes. The goal is to understand trends in genres, popularity,
ratings, and release patterns.

## Key Steps Performed

### 1. Data Loading & Initial Exploration

-   Loaded the dataset using **pandas** and reviewed structure with
    `df.info()` and `df.describe()`.
-   Verified dataset quality:
    -   No missing or duplicate values.
    -   Good overall consistency.

### 2. Data Cleaning & Preprocessing

-   Converted `Release_Date` to **datetime**, then extracted **year**
    for analysis.
-   Dropped irrelevant columns:
    -   `Overview`
    -   `Original_Language`
    -   `Poster_Url`
-   Identified outliers in the `Popularity` column for later
    interpretation.
-   Cleaned and prepared the `Genre` column:
    -   Split comma‑separated genres.
    -   Exploded rows so each movie is associated with a **single
        genre**.
    -   Converted `Genre` into a categorical column.

### 3. Categorizing Ratings

Used a custom function `categorize_col()` to convert the numeric
`Vote_Average` into 4 meaningful categories: - **Not_popular** -
**Below_Average** - **Average** - **Popular**

This helps segment the movies into rating-based groups for better
insights.

### 4. Visualization

Multiple visualizations were generated using **Matplotlib** and
**Seaborn**: - Distribution of genres on Netflix. - Rating category
counts. - Most and least popular movies. - Release year distribution.

These visualizations provide a clear view of content patterns on the
platform.

## Key Insights

-   Certain genres appear far more frequently on Netflix.
-   Popularity varies significantly, with identifiable outliers.
-   Movies categorized as *Popular* and *Average* dominate the dataset.
-   Release trends show changes in Netflix's content strategy over time.

## Final Notes

This processed and cleaned dataset is now ready for: - Deeper analysis -
Building dashboards - Machine learning models - Trend forecasting
