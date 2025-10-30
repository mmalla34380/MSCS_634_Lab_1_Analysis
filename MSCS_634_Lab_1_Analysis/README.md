MSCS 634 - Lab 1: Data Visualization, Data Preprocessing, and Statistical Analysis Using Python

Student Name:  Mohan Malla
Course: MSCS 634 – Data Science
Instructor: 
Date: October 30, 2025

📘 Lab Overview

This lab demonstrates the complete process of data visualization, data preprocessing, and statistical analysis using Python in Jupyter Notebook.
The goal is to understand data cleaning, detect outliers, visualize patterns, and perform basic descriptive statistics to extract meaningful insights from raw data.

By completing this lab, I developed practical skills in:

Handling and cleaning datasets using Pandas

Visualizing data using Matplotlib and Seaborn

Performing statistical analysis for better understanding of data structure and relationships

💾 Dataset Description

The dataset used in this lab represents sales transaction data collected from various regions and products.
It contains sales-related information such as revenue, cost, quantity, and discounts.

Source: Kaggle – Sales Data Repository
Number of Records: 1000
Number of Columns: 14

Key Columns:

Column Name	Description
Product_Id	Unique identifier for each product
Sale_Date	Date when the sale occurred
Sales_Rep	Name of the sales representative
Region	Sales region (e.g., North, West, East, South)
Sales_Amount	Total sale amount for the transaction
Quantity_Sold	Number of units sold
Product_Category	Type/category of product sold
Unit_Cost	Cost per product unit
Unit_Price	Selling price per product unit
Discount	Discount applied on sale
Customer_Type	Type of customer (New/Returning)
Payment_Method	Mode of payment used
⚙️ Steps Performed and Results
Step 1: Data Collection

Loaded the dataset using Pandas and displayed the first few records with .head().

Verified data structure, column names, and data types.
📸 Screenshot: step1_head.png

Step 2: Data Visualization

Created multiple plots to understand data patterns and relationships:

Scatter Plot: Sales_Amount vs Unit_Price by Region

Bar Chart: Average Sales_Amount by Product_Category

Histogram: Distribution of Sales_Amount

Box Plot: Profit spread across regions

Pie Chart: Regional sales contribution

Key Insights:

Higher sales generally correspond to higher profit.

The West region contributed the most to total sales.

Laptops and Tablets had the highest average sales performance.
📸 Screenshot: step2_visualizations.png

Step 3: Data Preprocessing

Performed data cleaning and preparation for analysis:

Missing Values: Detected and filled missing values using mean or mode.

Outlier Detection: Applied IQR method to remove extreme values.

Data Reduction: Removed less relevant columns and used random sampling for efficiency.

Scaling: Applied Min-Max normalization to standardize numeric features.

Result: A clean, consistent dataset ready for analysis.
📸 Screenshot: step3_preprocessing.png

Step 4: Statistical Analysis

Conducted descriptive and inferential statistical analysis.

A. General Overview:
Used .info() and .describe() to summarize data types and key statistics.

B. Central Tendency Measures:
Calculated Minimum, Maximum, Mean, Median, and Mode for numeric columns.

C. Dispersion Measures:
Computed Range, Quartiles, IQR, Variance, and Standard Deviation.

D. Correlation Analysis:
Generated a correlation matrix and visualized it with a heatmap to understand relationships between numerical variables.
📸 Screenshot: step4_statistics.png

Key Findings:

Strong positive correlation between Unit_Price and Sales_Amount.

Moderate relationship between Quantity_Sold and Profit.

Low variance in cost across regions, indicating consistent pricing strategies.

📈 Key Insights

Regions with higher average sales also show better profit margins.

Product categories like Laptops and Accessories drive significant revenue.

Data preprocessing (outlier removal and scaling) improved overall data reliability.

Visualization highlighted sales trends that support decision-making for business strategy.

🧰 Tools and Libraries Used

Python 3.9

Jupyter Notebook

Pandas – Data cleaning and manipulation

NumPy – Statistical operations

Matplotlib – Visualization

Seaborn – Advanced statistical graphics

⚠️ Challenges and Decisions

Some numeric columns had missing data, which were replaced using the column mean.

Outliers in Sales_Amount were detected and removed using the IQR method.

Min-Max scaling was chosen to normalize numerical columns for uniform comparison.

Categorical variables like Region were retained for visualization but excluded from numeric computations.

MSCS_634_Lab_1/
│
├── Lab1_DataVisualization_Analysis.ipynb      # Main Jupyter Notebook
├── sales_data.csv                             # Dataset used
├── /screenshots/                              # Folder containing required screenshots
│     ├── step1_head.png
│     ├── step2_visualizations.png
│     ├── step3_preprocessing.png
│     └── step4_statistics.png
└── README.md                                  # Lab report and documentation

Conclusion

This lab successfully demonstrated the end-to-end process of exploring, cleaning, visualizing, and analyzing data using Python.
Through visualization and statistical analysis, meaningful insights were drawn about sales performance across regions and products.
The experience strengthened understanding of how preprocessing improves data quality and how visual analytics supports decision-making.