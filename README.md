# Exploratory Data Analysis on Zomato Restaurants in Bangalore

## Project Overview

This project explores restaurant data from Bangalore to understand patterns in restaurant ratings, pricing, online ordering, restaurant types, cuisines, and other customer-facing characteristics.

The analysis was performed using Python, Pandas, NumPy, Matplotlib, and Seaborn.

## Dataset Overview

The dataset contains:

- 51,155 restaurant records
- 17 original columns
- Restaurant details such as name, location, restaurant type, cuisines, ratings, votes, online ordering, table booking, and approximate cost for two people
- 43,380 non-null rating records before cleaning
- 41,105 records retained after removing rows without a usable rating

## Objectives

The analysis focuses on:

- Understanding the structure and quality of the dataset
- Auditing missing values
- Cleaning restaurant ratings and cost information
- Analyzing rating and price distributions
- Understanding online order availability
- Identifying common restaurant types and cuisines
- Studying the relationship between ratings, votes, and cost
- Comparing ratings across service options and locations

## Data Cleaning and Preparation

The project includes:

1. Loading the Zomato dataset using Pandas.
2. Auditing missing values across columns.
3. Converting the `rate` column into a numeric `rating` column.
4. Treating `NEW` and `-` rating values as missing.
5. Converting the approximate cost for two people into a numeric `cost_for_two` column.
6. Creating a rated dataset by removing records without a usable rating.
7. Creating additional features such as cuisine count and primary cuisine.

## Exploratory Analysis

### Rating Distribution

A histogram with KDE was used to understand how restaurant ratings are distributed across the rated restaurants.

### Cost Distribution

The approximate cost for two people was analyzed to understand the distribution of restaurant pricing.

### Online Order Availability

The analysis examines the proportion of restaurants that provide online ordering.

### Restaurant Types

The most frequently occurring restaurant types were identified using value counts.

### Service and Rating Analysis

Ratings were compared across:

- Online order availability
- Table booking availability

The analysis found that the mean rating was approximately 3.72 for restaurants with online ordering and 3.65 for those without it.

For table booking, the mean rating was approximately 4.13 for restaurants offering table booking and 3.62 for those without it.

These are descriptive observations from this dataset and should not be interpreted as evidence that one service directly causes higher ratings.

### Cost and Rating Relationship

A sample of 200 rated restaurants was used to visualize the relationship between approximate cost for two people and restaurant rating.

### Correlation Analysis

A correlation heatmap was created using:

- Rating
- Votes
- Cost for two

This provides a quick view of the linear relationships among these numerical variables.

## Key Findings

- The dataset contains 51,155 restaurant records across 17 original columns.
- Rating information required cleaning because the original rating field contained values such as `NEW`, `-`, and ratings stored as text.
- 41,105 records remained after filtering for usable ratings.
- North Indian was the most frequent primary cuisine in the analyzed data, followed by Cafe and South Indian.
- Online ordering and table booking were analyzed against restaurant ratings to identify descriptive differences.
- Cost, votes, and ratings were compared using scatter plots and correlation analysis.

## Results

Selected visualizations from the analysis are available in the `results_images` folder.

| Analysis | Visualization |
|---|---|
| Rating distribution | `rating_distribution.png` |
| Online order availability | `online_order_availability.png` |
| Top restaurant types | `top_restaurant_types.png` |
| Cost vs rating | `cost_vs_rating.png` |
| Correlation analysis | `correlation_heatmap.png` |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
EDA-on-zomato-restaurants-in-banglore/
│
├── EDA_workshop (1).ipynb
├── README.md
│
└── results_images/
    ├── rating_distribution.png
    ├── online_order_availability.png
    ├── top_restaurant_types.png
    ├── cost_vs_rating.png
    └── correlation_heatmap.png
```

## Learning Outcome

This project provided practical experience in data cleaning, missing-value analysis, feature creation, univariate analysis, bivariate analysis, visualization, and interpreting patterns in real-world restaurant data.

## Author

Surendra J
