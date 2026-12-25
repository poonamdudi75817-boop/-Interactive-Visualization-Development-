# -Interactive-Visualization-Development-
# Activity 4.1 – Interactive Visualization Development

## 1. Project Overview

This project focuses on interactive data visualization using the Netflix Prize ratings dataset. The main objective is to analyze movie ratings, understand customer rating patterns, and identify changes in average ratings over time through different types of graphs.

The project uses Python and Plotly to create interactive and customized visualizations.

## 2. Objectives

- Understand and explore a large Netflix ratings dataset.
- Perform basic data cleaning and preprocessing.
- Select suitable charts for different types of analysis.
- Create customized and interactive visualizations.
- Analyze rating distributions and yearly trends.
- Interpret the results using graphs.

## 3. Dataset Information

**Dataset:** Netflix Prize Ratings Dataset

**Columns used:**
- `Movie_ID` – Unique movie identifier.
- `Customer_ID` – Unique customer identifier.
- `Rating` – Customer rating from 1 to 5.
- `Date` – Date when the rating was submitted.
- `Year` – Year extracted from the date column.

**Recorded dataset statistics:**
- Total ratings: 24,053,764
- Total movies: 4,499
- Total customers: 470,758
- Average rating: Approximately 3.60
- Most common rating: 4

## 4. Technologies and Libraries

- Python
- Pandas
- NumPy
- Plotly
- Google Colab / Jupyter Notebook
- ipywidgets

## 5. Data Preprocessing

The following preprocessing operations were performed:

1. Loaded the Netflix dataset from the text file.
2. Extracted movie IDs, customer IDs, ratings and dates.
3. Created a DataFrame using Pandas.
4. Checked missing values.
5. Identified and removed duplicate records.
6. Converted the Date column into date format.
7. Created a Year column from the Date column.
8. Checked rating statistics.

## 6. Visualizations Created

The notebook contains six visualizations:

| Graph | Visualization | Purpose |
|---|---|---|
| 1 | Histogram | Shows the distribution of ratings. |
| 2 | Scatter Plot | Compares Movie_ID and Rating. |
| 3 | Box Plot | Compares rating distributions across years. |
| 4 | Line Chart | Displays yearly average ratings. |
| 5 | Customized Bar Chart | Shows rating frequency with improved formatting. |
| 6 | Interactive Scatter Plot | Explores ratings by date with hover details and a range slider. |

### Interactive Features

- Hover information displays additional details.
- Date range slider helps filter the displayed time period.
- Year dropdown allows users to select a particular year.
- Interactive charts make data exploration easier.

## 7. Key Analytical Findings

- The average movie rating is approximately 3.60.
- Rating 4 is the most frequently occurring rating.
- The histogram indicates that customers generally gave moderate to high ratings.
- The scatter plot shows rating variations across different movie IDs.
- The box plot helps compare rating distributions across years.
- The recorded yearly average increased from approximately 3.11 in 1999 to 3.67 in 2005.
- Interactive visualizations make it easier to explore large amounts of rating data.

These findings describe the dataset and do not establish the reasons behind customer ratings.

## 8. How to Run the Project

1. Download or upload the project notebook to Google Colab.
2. Upload the Netflix dataset file (`combined_data_1.txt`).
3. Install the required libraries:

   `!pip install pandas numpy plotly ipywidgets`

4. Run the notebook cells in order.
5. View the generated charts and analytical results.
6. Explore the interactive charts using the available controls.
7. Download the generated HTML charts and CSV output files.

## 9. Expected Output Files

The notebook creates a `Netflix_Charts` folder containing output files such as:

- `netflix_interactive_chart.html`
- `netflix_cleaned_sample.csv`

Additional Task 5 analysis files, if generated:

- `task5_yearly_analysis.csv`
- `task5_rating_summary.csv`

## 10. Conclusion

This project demonstrates how interactive visualization techniques can be used to understand a large dataset. Different charts help identify rating distributions, compare yearly patterns and explore customer ratings. Plotly interaction features improve data exploration and make the results easier to understand.

The activity helped develop practical knowledge of Python, data preprocessing, chart selection, interactive visualization and analytical interpretation.

## 11. Project Submission

The submission includes:

- Original Jupyter Notebook with Task 5 analysis.
- Python code used for visualization.
- Generated interactive HTML chart.
- Cleaned dataset and analytical CSV files.
- 400-word analytical reflection.
- Screenshots of the generated graphs.
