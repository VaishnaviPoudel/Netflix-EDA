# Netflix Movies and TV Shows: Exploratory Data Analysis

## Overview

This project explores the Netflix Movies and TV Shows dataset through data cleaning and exploratory data analysis (EDA). The objective is to understand the composition of Netflix's content library by examining its content types, ratings, countries, release years, durations, and content categories.

The project is being developed incrementally, with additional analyses added as the study progresses.

## Dataset

* **Dataset:** Netflix Movies and TV Shows
* **Format:** CSV
* **Primary Library:** pandas

## Project Structure

```
├── netflix_eda.ipynb          # Jupyter notebook
├── cleaned_netflix.csv        # Cleaned dataset
├── netflix_titles.csv         # Original dataset
└── README.md
```

## Work Completed

### Data Cleaning

* Examined missing values and duplicate records.
* Preprocessed the `date_added` column and extracted `year_added` and `month_added`.
* Handled missing values in categorical features.
* Corrected misplaced duration values in the `rating` column.
* Standardized text fields.
* Exported the cleaned dataset.

### Exploratory Data Analysis

#### Univariate Analysis

**Categorical Features**

* Content Type
* Content Rating Distribution
* Country Distribution
* Director Distribution
* Cast Distribution
* Content Category Distribution

**Numerical Features**

* Release Year Distribution
* Content Added by Year
* Content Added by Month
* Movie Duration Distribution
* TV Show Seasons Distribution

## Planned Analysis

The following analyses are planned as the project progresses:

* **Bivariate Analysis**

  * Relationships between content type, ratings, countries, release years, and other features.
* **Multivariate Analysis**

  * Exploration of interactions among multiple variables to uncover deeper patterns within the dataset.

## Tools and Libraries

* Python
* pandas
* NumPy
* Matplotlib

## Status

**Current Progress:** Data Cleaning and Univariate Analysis completed.

Bivariate analysis, multivariate analysis, and the final project summary will be added in future updates.
