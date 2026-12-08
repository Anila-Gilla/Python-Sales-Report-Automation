\# Python Sales Report Automation



\## Project Overview

This project automates a weekly e-commerce sales report using Python. It processes sales data, performs data cleaning and analysis, generates a product sales chart, and sends an automated email report.



\## Project Objectives

\- Clean and prepare sales data.

\- Calculate total revenue and profit.

\- Identify top-performing products based on total sales.

\- Analyse sales by region and customer segment.

\- Calculate profit margins by product category.

\- Generate a sales chart.

\- Send the weekly sales report through email automatically.



\## Tools and Technologies

\- Python

\- Jupyter Notebook

\- Pandas – Data cleaning and analysis

\- Matplotlib – Data visualization

\- Yagmail – Automated email reporting

\- Python-dotenv – Secure email configuration



\## Dataset

The project uses three datasets:



1\. \*\*Sales Data:\*\* Contains order details, customer IDs, product IDs, quantities, prices and dates.

2\. \*\*Customer Data:\*\* Contains customer details, regions and segments.

3\. \*\*Product Data:\*\* Contains product names, categories and cost prices.



\## Project Workflow

1\. Imported sales, customer and product datasets.

2\. Explored dataset structure and checked missing and duplicate values.

3\. Cleaned date formats and handled missing selling prices.

4\. Merged sales data with customer and product information.

5\. Calculated total sales and profit.

6\. Analysed weekly sales performance.

7\. Identified top-performing products by total sales.

8\. Analysed regional sales and customer segments.

9\. Calculated profit margins by product category.

10\. Created a product sales chart using Matplotlib.

11\. Generated and sent an automated email report.



\## Key Findings

\- Total Revenue: $1,850.00

\- Total Profit: $590.00

\- Top-performing Product: Gadget

\- Top Product Sales: $1,000.00

\- Highest Revenue Customer Segment: Consumer

\- Highest Profit Margin: 40% (Gadgets and Tools)



\## Project Files

\- `Real\_World\_Sales\_Report\_Notebook.ipynb` – Main Python notebook.

\- `sales\_data.xlsx` – Sales dataset.

\- `customers.csv` – Customer dataset.

\- `products.csv` – Product dataset.

\- `top\_products\_chart.png` – Generated sales chart.



\## How to Run the Project

1\. Download or clone this repository.

2\. Install the required Python libraries:



&#x20;  `pip install pandas matplotlib yagmail python-dotenv openpyxl`



3\. Configure email credentials using a local `.env` file with the following variables:



&#x20;  `EMAIL\_USER`



&#x20;  `EMAIL\_PASS`



&#x20;  `EMAIL\_RECEIVER`



4\. Open the Jupyter Notebook.

5\. Run all cells from top to bottom.



\*\*Note:\*\* The `.env` file is not included in this repository. Never upload email passwords or other sensitive credentials.



\## Conclusion

This project demonstrates how Python can be used to automate data cleaning, sales analysis, visualization and email reporting, reducing manual reporting work and improving reporting efficiency.

