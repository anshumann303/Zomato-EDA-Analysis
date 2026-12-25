# Zomato Exploratory Data Analysis

## Project Overview
An exploratory analysis of a Zomato restaurant dataset using Python. It looks at restaurant categories, customer votes, ratings, online ordering, table booking and approximate cost for two people.

## Objectives
- Inspect the dataset structure and summary statistics.
- Clean the rating field and standardise column names.
- Check for missing values and duplicate records.
- Compare restaurant types by votes, count, average rating and cost.
- Explore ratings against votes and online-ordering availability.

## Tools and Libraries
Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn

## Dataset
148 rows and 7 columns, with 145 unique restaurant names.

| Field | Meaning |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering available (Yes/No) |
| Book_Table | Table booking available (Yes/No) |
| Rate | Rating in x/5 format |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two |
| Listed_In(Type) | Restaurant category |

## Data Cleaning
- Lowercased and shortened column names.
- Converted ratings such as `4.1/5` to numbers.
- Found no missing values and no fully duplicated rows.
- Found three repeated names (CAFE NOVA, Onesta, San Churro Cafe), each listed under different types.
- Found 33 records with zero votes.

## EDA Questions
1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants with online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings

| Type | Records | Total votes | Median votes | Mean rating | Mean cost for two |
|---|---|---|---|---|---|
| Buffet | 7 | 3,028 | 286 | 3.84 | 671.43 |
| Cafes | 23 | 6,434 | 133 | 3.77 | 545.65 |
| Dining | 110 | 20,363 | 28 | 3.57 | 357.27 |
| Other | 8 | 9,367 | 384.5 | 3.91 | 668.75 |

- **Dining** makes up 74.3% of records and has the most total votes, but the lowest median votes.
- **Table booking** is offered by only 8 records (5.4%).
- **Top restaurants by votes:** Empire Restaurant (4,884), followed by Meghana Foods (4,401).
- **Ratings and votes** have a moderate positive correlation (r ≈ 0.49).
- **Most frequent rating** is 3.8, with ratings ranging from 2.6 to 4.6.
- **Online ordering** goes with a higher median rating (about 3.9 against 3.4). This is an association, not proof of cause.
- **Dining** is the only type with more records without online ordering (77) than with it (33).

## Conclusion
Dining dominates the sample in record count and total votes, yet its typical restaurant receives the fewest votes. Buffet is the costliest category on average, table booking is rare, and online ordering is associated with higher ratings.

## Limitations
The sample is small and category sizes are very uneven. There is no location, cuisine, date or order data. Ratings for records with zero votes should be treated with caution. These results should not be generalised to all Zomato restaurants.
