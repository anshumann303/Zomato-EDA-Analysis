# Zomato Restaurant Exploratory Data Analysis (EDA)

An exploratory data analysis project that investigates restaurant data to understand ratings, pricing, restaurant distribution, online delivery, table booking, voting patterns, and cuisine performance. The project uses Python to clean, analyze, and visualize the dataset, then exports a cleaned dataset for further analysis in Power BI or machine learning workflows.

## Project Overview

The notebook follows a data analyst's workflow:

- Load and inspect the dataset.
- Assess data quality, missing values, duplicates, and categorical consistency.
- Explore individual variables and relationships between variables.
- Compare ratings across price ranges, cities, and online delivery availability.
- Identify potential outliers using IQR and Z-score methods.
- Summarize useful metrics and create a cleaned dataset.

## Objectives

- Understand the structure and quality of the Zomato restaurant dataset.
- Explore restaurant ratings, votes, average cost for two, and price range.
- Identify cities with the highest restaurant counts.
- Compare ratings by price range and online delivery availability.
- Examine cuisine ratings where enough observations are available.
- Prepare a cleaned dataset for downstream reporting and analysis.

## Tools & Technologies

- **Python**
- **Pandas** — data loading, cleaning, grouping, and summary statistics
- **Matplotlib** — charts and plots
- **Seaborn** — correlation heatmaps and pair plots
- **Jupyter Notebook** — interactive analysis

## Dataset

The notebook loads a CSV file named `zomato.csv` using Latin-1 encoding. Place the dataset in the same directory as the notebook before running it.

The analysis uses fields including:

| Column | Purpose |
|---|---|
| `Restaurant ID` | Restaurant identifier |
| `Restaurant Name` | Restaurant name |
| `Country Code` | Country identifier |
| `City` | Restaurant city |
| `Cuisines` | Cuisine information |
| `Aggregate rating` | Overall restaurant rating |
| `Rating text` | Text-based rating category |
| `Votes` | Number of votes |
| `Average Cost for two` | Average cost for two people |
| `Price range` | Price-range category |
| `Has Table booking` | Table-booking availability |
| `Has Online delivery` | Online-delivery availability |
| `Is delivering now` | Current delivery status |

The source dataset is not included automatically with the notebook. Make sure you have permission to redistribute it before uploading it to a public repository.

## Project Workflow

### 1. Data Loading and Inspection

- Load `zomato.csv` into a Pandas DataFrame.
- Review the number of rows and columns, column names, data types, and dataset information.
- Generate descriptive statistics for numerical fields.

### 2. Data Quality Assessment

- Count missing values and visualize missingness.
- Check duplicate rows.
- Inspect Yes/No values in booking and delivery columns.
- Fill missing values in `Cuisines` with `Unknown`.
- Calculate overall data completeness.

### 3. Univariate Analysis

- Examine aggregate rating distributions and rating categories.
- Explore vote and average-cost distributions with box plots.
- Analyze the distribution of restaurant price ranges.
- Identify cities with the largest restaurant counts.

### 4. Bivariate Analysis

- Explore the relationship between aggregate ratings and votes.
- Compare ratings across price ranges.
- Compare table-booking and online-delivery availability.
- Calculate correlations between numerical variables.

### 5. Multivariate Analysis

- Use pair plots to explore numerical relationships.
- Compare average ratings by city and online-delivery availability.
- Create pivot tables for grouped comparisons.
- Explore cost-versus-rating patterns.

### 6. Outlier Analysis

- Detect potential outliers in votes using the Interquartile Range (IQR) method.
- Apply the Z-score method to examine extreme vote counts.
- Consider the business context before removing outliers; highly voted restaurants may represent genuine popular businesses.

### 7. Insights and KPI Summary

The notebook calculates summary metrics and explores:

- Restaurant count.
- Average rating among restaurants with ratings greater than zero.
- Online-delivery availability.
- Rating category distribution.
- Average rating by price range.
- Top cities by restaurant count.
- Cuisine ratings for cuisines meeting the notebook's minimum observation threshold.

### 8. Data Preparation and Export

A copy of the dataset is prepared for downstream use:

- Convert `Has Online delivery`, `Has Table booking`, and `Is delivering now` from Yes/No values to 1/0.
- Add an `Is Rated` indicator based on whether `Aggregate rating` is greater than zero.
- Export the result as `zomato_clean.csv`.

## How to Run the Project

1. Clone or download this repository.
2. Ensure Python 3 is installed.
3. Install the required libraries:

   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

4. Put `zomato.csv` in the project directory.
5. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

6. Open `Project_Zomato_EDA_Analysis.ipynb`.
7. Run the notebook cells in order.
8. After the final export cell runs successfully, look for `zomato_clean.csv` in the notebook's working directory.

## Project Files

```text
.
├── Project_Zomato_EDA_Analysis.ipynb
├── zomato.csv          # Input dataset; provide separately
├── zomato_clean.csv    # Generated after running the notebook
└── README.md
```

`zomato.csv` and `zomato_clean.csv` may not exist in the repository until you add the source dataset and run the notebook.

## Output

The main generated output is **`zomato_clean.csv`**, a cleaned and feature-enhanced CSV file intended for further analysis, Power BI reporting, or machine learning experimentation.

## Key Notes

- Restaurants with an aggregate rating of `0` are excluded from some rating comparisons in the notebook.
- Outliers are investigated rather than automatically removed, since extreme values may be valid.
- The notebook contains analysis code and visualizations; exact findings depend on the version of `zomato.csv` used and the results produced when the notebook is run.
- Review missing-value handling and the Yes/No-to-numeric conversions if the source dataset contains unexpected category values.

## Future Improvements

- Add a concise, evidence-based summary of the main findings after running the notebook.
- Build an interactive Power BI dashboard using `zomato_clean.csv`.
- Add automated data-quality checks and validation.
- Compare restaurant performance across countries as well as cities.
- Explore cuisine-level performance and delivery availability in more depth.

## Author

**Anshuman Lawankar**

Aspiring Data Analyst | Python | SQL | Power BI | Data Visualization

---

If you found this project useful, consider giving the repository a ⭐.
