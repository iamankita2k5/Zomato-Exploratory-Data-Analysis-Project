# Zomato Exploratory Data Analysis (EDA) | Python

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of a Zomato restaurant dataset using Python. The analysis explores restaurant categories, customer votes, ratings, online ordering, table booking availability, and approximate cost for two people.

Pandas is used for data preparation and analysis, while Matplotlib and Seaborn are used for data visualization.

## Objectives
- Understand the dataset structure and summary statistics.
- Clean and prepare data for analysis.
- Identify missing values and duplicate records.
- Analyze restaurant categories based on votes, ratings, and cost.
- Explore relationships between ratings, votes, and online ordering.

## Tools & Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Overview
The dataset contains **148 records and 7 columns**, with each row representing a restaurant.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## Data Cleaning
The following data-cleaning steps were performed:

- Converted restaurant ratings from text format (e.g., 4.1/5) into numeric values.
- Standardized column names to lowercase.
- Renamed the approximate cost column to `approx_cost`.
- Checked for missing values.
- Checked for duplicate records.

**Result:** No missing values or fully duplicated records were found.

## Exploratory Data Analysis (EDA)

The project addresses the following 10 business questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

### Key Findings

1. **Most Common Restaurant Type:** Dining accounts for 110 out of 148 records (74.3%).
2. **Highest Customer Votes:** Dining received the highest total votes (20,363).
3. **Table Booking:** Only 8 restaurants (5.4%) offer table booking.
4. **Most Voted Restaurant:** Empire Restaurant leads with 4,884 votes, followed by Meghana Foods with 4,401 votes.
5. **Rating and Votes:** Restaurant ratings and customer votes have a moderate positive correlation (approximately 0.49).
6. **Highest Average Rating:** The Other category has the highest average rating of 3.91/5.
7. **Rating Distribution:** The overall average rating is 3.63, with 3.8 as the most frequently occurring rating.
8. **Highest Average Cost:** Buffet restaurants have the highest average approximate cost for two people (671.43).
9. **Online Ordering and Ratings:** Restaurants offering online ordering have a higher average rating (3.86) compared to those without online ordering (3.49).
10. **Online Ordering Availability:** Dining has the highest number of records without online ordering (77).

## Conclusion
The analysis highlights Dining as the largest restaurant category and the category with the highest customer votes. Buffet restaurants have the highest average approximate cost for two people, while the Other category has the highest average rating.

Additionally, table booking is uncommon in the dataset, and restaurants offering online ordering show higher average ratings.

This project provided practical experience in data cleaning, exploratory data analysis, statistical summaries, and data visualization using Python.

**Note:** These findings represent the 148 records in the supplied dataset and should not be generalized to all Zomato restaurants.
