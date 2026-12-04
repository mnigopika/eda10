# 🏡 King County House Sales --- Exploratory Data Analysis (EDA)


------------------------------------------------------------------------

## 📌 Project Overview

This project explores the **King County House Sales** dataset through
data inspection, date-based feature engineering, and visualization. The
goal is to understand the distribution of house prices and explore how
property characteristics relate to selling prices.

The work is carried out using **Python, Pandas, NumPy, Matplotlib, and
Seaborn** in a Jupyter Notebook.

## 🎯 Objectives

-   Inspect the dataset and understand its structure.
-   Check for missing values and review descriptive statistics.
-   Convert the sale date into a proper datetime format.
-   Create useful time-based and property-related features.
-   Visualize house-price patterns and relationships between numerical
    variables.

## 📂 Project Files

  -------------------------------------------------------------------------
  File                                  Description
  ------------------------------------- -----------------------------------
  `kc_house_data - kc_house_data.csv`   Original King County house-sales
                                        dataset

  `EDA_task_10.ipynb`                   Jupyter Notebook containing the EDA
                                        workflow
  -------------------------------------------------------------------------

## 🧰 Tools & Libraries

  Tool / Library     Purpose
  ------------------ --------------------------------------------------
  Python             Core programming language
  Pandas             Data loading, inspection, and transformation
  NumPy              Numerical operations and handling invalid values
  Matplotlib         Plot creation and customization
  Seaborn            Statistical data visualization
  Jupyter Notebook   Interactive analysis environment

## 📊 Dataset at a Glance

The dataset contains **21,613 records and 21 original columns**
describing house sales and property characteristics.

Some important columns include:

  Column           Description
  ---------------- ---------------------------------------
  `price`          House sale price
  `bedrooms`       Number of bedrooms
  `bathrooms`      Number of bathrooms
  `sqft_living`    Interior living area in square feet
  `sqft_lot`       Lot area in square feet
  `floors`         Number of floors
  `waterfront`     Indicates waterfront property
  `view`           Property view rating
  `condition`      Property condition
  `grade`          Overall construction and design grade
  `yr_built`       Year the house was built
  `yr_renovated`   Year the house was renovated
  `zipcode`        Property ZIP code

## 🧹 Data Cleaning & Preparation

The notebook begins by loading and inspecting the dataset using
`head()`, `shape`, `describe()`, and `info()`.

### 1. Dataset inspection

-   Viewed sample records.
-   Checked the number of rows and columns.
-   Reviewed data types and descriptive statistics.
-   Checked missing-value counts using `isnull().sum()`.

### 2. Date conversion

The original `date` column was converted into Pandas datetime format.
This makes it easier to perform time-based analysis.

### 3. Feature engineering

New features were created to enrich the dataset:

  New Feature               Description
  ------------------------- ----------------------------------------------------
  `Sale_Year`               Year in which the house was sold
  `Sale_Month`              Month in which the house was sold
  `Sale_Quarter`            Quarter in which the house was sold
  `House_Age`               Difference between sale year and construction year
  `Renovation_Age`          Difference between sale year and renovation year
  `Price_Per_Sqft_Living`   Sale price divided by living area
  `Price_Per_Sqft_Lot`      Sale price divided by lot area

Invalid negative age values were replaced with `NaN`. For price-per-area
calculations, zero area values were treated as missing to avoid division
by zero. Properties without a recorded renovation year were assigned
`NaN` for `Renovation_Age`.

## 📈 Data Visualization

The notebook includes the following visualizations:

### 1. Distribution of House Prices

A histogram with a KDE curve is used to understand how house sale prices
are distributed.
<img width="857" height="465" alt="Screenshot 2026-12-04 131146" src="https://github.com/user-attachments/assets/c5b1a776-5b9a-4f1f-af28-00da19df455f" />

### 2. Average House Price by Bedrooms

A bar chart compares the average sale price across different bedroom
counts.
<img width="842" height="461" alt="Screenshot 2026-12-04 131205" src="https://github.com/user-attachments/assets/8a5f4710-38a8-4e36-b324-0834da9a48f2" />

### 3. Correlation Heatmap

A correlation heatmap displays relationships between numerical variables
and helps identify variables that move together.
<img width="924" height="669" alt="Screenshot 2026-12-04 131500" src="https://github.com/user-attachments/assets/1eb7c302-c5fe-45cc-bebb-1132d5a906cc" />

## 🔍 Key Analysis Questions

-   How are house sale prices distributed?
-   How does the average house price vary with the number of bedrooms?
-   Which numerical features show stronger relationships with house
    price?
-   How can sale dates and property history be transformed into useful
    analytical features?

## 💡 Skills Demonstrated

-   Data loading and inspection
-   Data type conversion
-   Missing-value inspection
-   Feature engineering with Pandas
-   Conditional data handling with `.loc`
-   Creating derived columns with `np.where()`
-   Grouping and aggregation with `groupby()`
-   Data visualization using Matplotlib and Seaborn
-   Correlation analysis

## ▶️ How to Run the Project

1.  Download or clone this repository.

2.  Keep the CSV dataset and notebook in the same folder.

3.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn jupyter
    ```

4.  Open Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

5.  Open `EDA_task_10.ipynb` and run the cells in order.

> **Note:** Update the CSV file path in the notebook if your dataset is
> stored in a different location.

## 🏁 Conclusion

This EDA task demonstrates how raw house-sales data can be inspected,
transformed, and visualized to support better understanding of the
housing market. Date-based features, property-age calculations,
price-per-square-foot metrics, and visual analysis provide a useful
foundation for further analysis or predictive modeling.

------------------------------------------------------------------------


