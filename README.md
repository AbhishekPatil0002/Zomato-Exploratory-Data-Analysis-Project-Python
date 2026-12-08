# Zomato Restaurant Data Analysis -- EDA

## Project Overview

This project performs Exploratory Data Analysis (EDA) on a Zomato
restaurant dataset using Python. It explores restaurant categories,
customer votes, ratings, online-order availability, table-booking
availability, and approximate cost for two people.

The analysis is conducted at the restaurant-record level using Pandas
for data preparation and analysis, and Matplotlib and Seaborn for
visualizations.

## Objectives

-   Inspect the dataset structure and summary statistics.
-   Clean and prepare rating values and column names.
-   Check for missing values and duplicate records.
-   Compare restaurant categories by record count, customer votes,
    average rating, and approximate cost.
-   Explore the relationship between ratings, votes, and online-order
    availability.
-   Visualize patterns in the dataset to communicate key findings.

## Tools and Technologies

-   **Python**
-   **Jupyter Notebook**
-   **Pandas** -- data loading, cleaning, grouping, and analysis
-   **NumPy** -- numerical operations
-   **Matplotlib** -- charts and plots
-   **Seaborn** -- statistical visualizations

## Dataset

The project uses the CSV file `zomato_data(1).csv`.

-   **Records:** 148
-   **Columns:** 7
-   **Analysis level:** Restaurant records

  Original column                 Description
  ------------------------------- ------------------------------------------------------
  `Restaurant Name`               Name of the restaurant
  `Online_Order`                  Whether online ordering is available
  `Book_Table`                    Whether table booking is available
  `Rate`                          Restaurant rating, originally stored in `x/5` format
  `Votes`                         Number of customer votes
  `Approx_Cost(For Two People)`   Approximate cost for two people
  `Listed_In(Type)`               Restaurant category

The dataset contains four restaurant categories: Dining, Cafes, Buffet,
and Other.

## Data Cleaning and Preparation

The following preparation steps were performed:

1.  Loaded the CSV file into a Pandas DataFrame.
2.  Inspected the first records, dataset dimensions, data types, and
    descriptive statistics.
3.  Converted the `Rate` column from text values such as `4.1/5` to
    numeric values by extracting the value before `/` and converting it
    to a float.
4.  Converted column names to lowercase.
5.  Renamed `approx_cost(for two people)` to `approx_cost` for easier
    access.
6.  Checked missing values using `isnull().sum()`.
7.  Checked fully duplicated records using `duplicated().sum()`.

**Data-quality result:** The report records 148 rows and 7 columns, with
no missing values and no fully duplicated rows.

## Exploratory Data Analysis Questions

The project investigates the following questions:

1.  How many customer votes has each restaurant type received?
2.  How many restaurants offer table booking?
3.  Which five restaurant records have the highest number of votes?
4.  Is there a relationship between restaurant ratings and customer
    votes?
5.  What is the average rating for each restaurant type?
6.  Which restaurant type is most common in the dataset?
7.  What ratings do restaurants most commonly receive?
8.  Which restaurant type has the highest average cost for two people?
9.  Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

### Visualizations Used

The report includes:

-   Bar chart of total votes by restaurant type
-   Pie chart of table-booking availability
-   Horizontal bar chart of the five highest-vote restaurant records
-   Scatter plot of ratings versus votes
-   Bar chart of average rating by restaurant type
-   Count plot of restaurant records by type
-   Histogram of restaurant ratings
-   Box plot comparing ratings by online-order availability
-   Heatmap of restaurant type versus online-order availability

## Key Findings

The findings below are based on the 148 records analyzed in the report.

  -----------------------------------------------------------------------
  Area                                Finding
  ----------------------------------- -----------------------------------
  Most common category                Dining accounts for 110 records
                                      (74.3%).

  Votes by category                   Dining has the highest total, with
                                      20,363 votes.

  Table booking                       8 records (5.4%) offer table
                                      booking; 140 (94.6%) do not.

  Highest-vote restaurant record      Empire Restaurant has 4,884 votes,
                                      followed by Meghana Foods with
                                      4,401.

  Ratings and votes                   Ratings and votes have a moderate
                                      positive correlation (approximately
                                      0.49).

  Highest average rating              Other has the highest mean rating
                                      (3.91), followed by Buffet (3.84),
                                      Cafes (3.77), and Dining (3.57).

  Overall ratings                     Mean rating is 3.63, median is 3.7,
                                      and mode is 3.8. Ratings range from
                                      2.6 to 4.6.

  Highest average cost                Buffet has the highest average
                                      approximate cost for two (671.43),
                                      followed by Other (668.75), Cafes
                                      (545.65), and Dining (357.27).

  Online ordering and ratings         Records with online ordering
                                      average 3.86 (median 3.9), compared
                                      with 3.49 (median 3.4) for records
                                      without it.

  No online ordering                  Dining has the largest number of
                                      records without online ordering,
                                      with 77 records.
  -----------------------------------------------------------------------

## Conclusion

The analysis shows that Dining is the largest restaurant category in
this sample and has the highest total customer votes. Buffet has the
highest average approximate cost for two people, while the Other
category has the highest average rating. Table booking is uncommon in
the dataset.

Restaurants marked as offering online ordering have higher average
ratings than those without online ordering in this sample. Ratings and
customer votes also show a moderate positive association. These are
observed patterns, not evidence of causation.

# Author
ABHISHEK PATIL
