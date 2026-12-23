# Zomato-_Expolatory_Data_Analysis---Project

## Overview
This project performs an **Exploratory Data Analysis (EDA)** on a Zomato restaurant dataset using Python. The analysis explores restaurant categories, customer votes, ratings, online ordering availability, table booking options, and approximate dining costs for two people.

## Objectives
- Inspect the dataset structure, data types, and summary statistics.
- Clean and standardize the dataset (convert ratings to numeric values and format column names).
- Check for missing values and duplicate records.
- Compare restaurant categories by total votes, record count, average rating, and estimated cost for two.
- Analyze relationships between customer votes, ratings, and online-ordering availability.

## Tools & Libraries
- **Python**
- **Jupyter Notebook**
- **Pandas** – Data manipulation and aggregation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical graphics and heatmaps

## Dataset Overview
The analysis uses the `zomato_data(1).csv` dataset, which contains **148 rows** and **7 columns**:

| Column Name | Description |
| :--- | :--- |
| `Restaurant Name` | Name of the restaurant |
| `Online_Order` | Indicates whether online ordering is available (`Yes`/`No`) |
| `Book_Table` | Indicates whether table booking is available (`Yes`/`No`) |
| `Rate` | Restaurant rating (originally formatted as `x/5`) |
| `Votes` | Total number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two diners |
| `Listed_In(Type)` | Category of the restaurant (`Dining`, `Cafes`, `Buffet`, `other`) |

## Data Cleaning & Preprocessing
1. **Rating Conversion:** Extracted the numeric score from the `x/5` string format in the `Rate` column and converted it to `float`.
2. **Column Standardization:** Converted all column names to lowercase and renamed `approx_cost(for two people)` to `approx_cost` for easier querying.
3. **Data Quality Checks:** Verified that the dataset contains **0 missing values** and **0 duplicate rows**.

## Key Insights
1. **Most Common Category:** `Dining` restaurants make up **74.3%** (110 out of 148) of the dataset.
2. **Total Votes by Category:** `Dining` received the highest total customer votes (**20,363**), followed by `other` (9,367), `Cafes` (6,434), and `Buffet` (3,028).
3. **Table Booking Availability:** Table booking is rare in this sample—only **8 restaurants (5.4%)** offer it, while **140 (94.6%)** do not.
4. **Top Voted Restaurants:** **Empire Restaurant** leads with **4,884 votes**, followed by **Meghana Foods** (4,401 votes), **Onesta** (2,556 votes, appearing twice in the top 5), and **Kabab Magic** (1,720 votes).
5. **Ratings vs. Votes:** There is a moderate positive correlation ($r \approx 0.49$) between restaurant ratings and vote counts.
6. **Highest Rated Category:** The `other` category has the highest average rating (**3.91**), followed by `Buffet` (3.84), `Cafes` (3.77), and `Dining` (3.57).
7. **Rating Distribution:** Ratings range from **2.6 to 4.6**, with a mean of **3.63**, median of **3.7**, and mode of **3.8**.
8. **Average Cost for Two:** `Buffet` restaurants have the highest average cost for two (**671.43**), followed by `other` (668.75), `Cafes` (545.65), and `Dining` (357.27).
9. **Online Ordering & Ratings:** Restaurants offering online ordering average higher ratings (**3.86**, median 3.9) compared to those without online ordering (**3.49**, median 3.4).
10. **Offline Dominance in Dining:** `Dining` has the highest number of restaurants without online ordering (**77** marked `No` vs. **33** marked `Yes`).

## Getting Started

### Prerequisites
Make sure you have Python installed along with the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Running the Project
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/zomato-eda-project.git
   cd zomato-eda-project
   ```
2. Place `zomato_data(1).csv` in the project root directory.
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open the analysis notebook and run all cells to reproduce the summaries and visualizations.

## Conclusion
In this sample of 148 Zomato restaurant records, **Dining** is the most common and most-voted category, while **Buffet** restaurants have the highest average cost for two. Table booking is uncommon, and restaurants that support online ordering tend to have higher ratings. Because these findings are based on a 148-record sample, they should not be generalized to all Zomato listings.
