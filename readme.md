# India Trade Dataset - Data Dictionary

This document explains the structure and contents of the India Trade Dataset based on the sample provided. This dataset tracks the flow of goods between India and various partner countries over time.

# Made By:

# Yashashvi Yadav 202410101360018 Bca ds ai 4A

# Alnashit Ahmad 202410101360019 Bca ds ai 4A

# Sanya Srivastava 202410101360020 Bca ds ai 4A

# Abhishek Kashyap 202410101360037 Bca ds ai 4A

## Dataset Structure

The dataset consists of **5 columns**, each representing a specific attribute of a trade transaction.

### 1. `HSCode` (Harmonized System Code)

- **Data Type:** Text / String (often represented as two or more digits, e.g., '02', '85')
- **Description:** The HS Code is an internationally standardized system of names and numbers to classify traded products. In this dataset, it appears to represent the 2-digit chapter level of the HS code system, which groups commodities into broad categories.

### 2. `Commodity`

- **Data Type:** Text / String
- **Description:** The detailed description of the goods being traded. This corresponds directly to the `HSCode`.
- _Examples:_ "MEAT AND EDIBLE MEAT OFFAL.", "CEREALS.", "PHARMACEUTICAL PRODUCTS"

### 3. `value`

- **Data Type:** Numeric (Float)
- **Description:** The monetary value of the trade transaction. While the exact currency unit (e.g., Millions of US Dollars, Crores of Indian Rupees) isn't explicitly stated in the headers, it represents the volume of trade for that specific commodity, country, and year.
- _Note:_ This column contains missing/null values for certain transactions, meaning no trade was recorded or the data is unavailable for that specific combination.

### 4. `country`

- **Data Type:** Text / String
- **Description:** The name of the partner country involved in the trade with India.
- _Examples:_ "AFGHANISTAN", "ALBANIA", "ALGERIA"

### 5. `year`

- **Data Type:** Numeric (Integer)
- **Description:** The calendar year in which the trade data was recorded.
- _Examples:_ 2010

---

## Summary of Data Types

- **Categorical Data:** `HSCode`, `Commodity`, `country`
- **Quantitative Data:** `value`
- **Temporal Data:** `year`

## Data Quality Notes

- **Missing Data:** The `value` column has empty fields (NaN/Nulls). When performing calculations (like total trade volume) or plotting charts, these missing values should be dropped or filled with 0 to prevent errors in analysis.
