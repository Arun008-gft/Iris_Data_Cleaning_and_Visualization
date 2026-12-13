# Iris Dataset – Data Cleaning and Visualization

## Project Overview
This project focuses on loading, cleaning, analyzing, and visualizing the Iris Flower Dataset using Python in Google Colab.

The main objective is to identify and fix data quality issues such as missing values, duplicate records, incorrect data types, extra spaces, and inconsistent spellings.

## Dataset Details

- **Dataset Name:** Iris Flower Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris
- **Total Records:** 150
- **Total Columns:** 5

### Dataset Columns

| Column Name | Description |
|---|---|
| sepal_length | Length of the sepal |
| sepal_width | Width of the sepal |
| petal_length | Length of the petal |
| petal_width | Width of the petal |
| species | Type of Iris flower |

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Tasks Performed

### 1. Dataset Loading
- Loaded the Iris dataset using Pandas.
- Displayed the first five records using `df.head()`.
- Checked dataset dimensions using `df.shape`.

### 2. Data Cleaning
Performed the following cleaning operations:

- Identified and handled missing values.
- Removed duplicate records.
- Converted incorrect data types into numeric values.
- Removed unnecessary spaces.
- Corrected inconsistent species names.

### 3. Data Cleaning Results

Sample data-quality issues were introduced into a copy of the original dataset to demonstrate the cleaning process.

| Description | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 152 | 150 |
| Missing Values | 3 | 0 |
| Duplicate Rows | 2 | 0 |
| Incorrect Data Types | Present | Fixed |
| Extra Spaces | Present | Removed |
| Inconsistent Spellings | Present | Corrected |

### 4. Data Visualization

Created two charts using Matplotlib and Seaborn.

**Bar Chart:**
- Displays the number of flowers in each Iris species.
- Compares Iris-setosa, Iris-versicolor, and Iris-virginica.

**Scatter Plot:**
- Shows the relationship between sepal length and petal length.
- Uses different colors to represent each flower species.

## Findings

1. The Iris dataset contains 150 records and 5 columns.
2. Data cleaning helped identify and fix different data quality issues.
3. After cleaning, the dataset contains 150 rows without missing or duplicate values.
4. Each Iris species has 50 flower records.
5. The scatter plot shows differences in sepal and petal measurements among the three species.

## Project Files

- `Iris_Data_Cleaning_and_Visualization.ipynb` – Google Colab notebook containing Python programs, data cleaning and visualizations.
- `README.md` – Project documentation.

## Conclusion

This project demonstrates how Python can be used for data cleaning and visualization. Pandas was used to clean and process the dataset, while Matplotlib and Seaborn were used to create meaningful charts. This task helped improve understanding of data preprocessing and exploratory data analysis.

## Author
**Arun**
