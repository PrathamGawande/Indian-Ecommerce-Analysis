# Indian E-Commerce Data Exploration & Statistical Study

## 1. Project Introduction

This project focuses on exploring transaction-level data from the Indian e-commerce sector to understand customer purchasing behaviour, order fulfilment, product returns, and business performance.

**Academic Context:** PG-DBDA – Statistics and Data Insights  
**Institution:** C-DAC, Kharghar, Navi Mumbai

## 2. Dataset Description

The study uses a sample extracted from a larger e-commerce transaction dataset.

- **Total source data:** Approximately 2 million records
- **Records selected for analysis:** 20,000
- **Data coverage:** 2022–2024
- **Data type:** E-commerce orders and transaction information

The analysis is based on the selected sample rather than the complete source dataset.

## 3. Tools and Libraries

The project was developed using Python and the following data analysis libraries:

- **Pandas:** Data manipulation and preparation
- **NumPy:** Numerical operations
- **Matplotlib:** Data visualization
- **Seaborn:** Statistical charts and graphical exploration
- **SciPy:** Statistical calculations and analysis

## 4. Areas of Investigation

The analysis examines several aspects of e-commerce operations:

- **Product Returns:** Examining return patterns and identifying categories with higher return activity.
- **Order Delivery:** Studying delivery durations and fulfilment performance.
- **Payment Behaviour:** Comparing customer preferences across different payment methods.
- **Geographical Trends:** Identifying regions contributing significantly to sales.
- **Product Categories:** Evaluating category-wise transaction and revenue patterns.
- **Customer Analysis:** Exploring customer groups and their purchasing behaviour.
- **Time-Based Trends:** Investigating monthly patterns, seasonal variations, and transaction trends.
- **Data Quality Assessment:** Detecting unusual values, outliers, and potential inconsistencies.

## 5. Important Observations

The analysis produced the following results from the selected dataset:

| Metric | Observed Result |
|---|---:|
| Overall Return Rate | 14.99% |
| Leading Revenue-Contributing State | Maharashtra (MH) |
| Category with Highest Returns | Electronics |
| Mean Delivery Duration | 8.97 days |

These observations provide an overview of the business patterns identified in the analysed sample.

## 6. Project Setup and Execution

Follow these steps to reproduce the analysis on your system:

1. Download or clone this repository.
2. Install the required Python packages:

   ```bash
   pip install -r requirements.txt
   ```

3. Obtain the source CSV dataset and place it in the project's `data` directory.
4. Open the analysis notebook and update the `ROOT` variable to match your local project directory.
5. Launch Jupyter Notebook or JupyterLab.
6. Open `notebooks/capstone-eda.ipynb`.
7. Execute the notebook cells in sequence to reproduce the analysis and visualizations.

## 7. Study Constraints

A few factors should be considered when interpreting the results:

- The analysis uses 20,000 observations from a much larger dataset, so the findings may not represent every transaction.
- Delivery performance is evaluated using an assumed service-level benchmark.
- Product cost information is unavailable, limiting detailed profit and margin calculations.
- Some financial impacts are estimates rather than verified accounting figures.
- The original raw data and processed datasets are not included in this repository.

## 8. Conclusion

This study demonstrates how statistical methods and exploratory data analysis can be applied to e-commerce transaction data. The findings highlight patterns in returns, delivery efficiency, regional sales, payment preferences, and customer activity.

The project also provides a foundation for further investigation through predictive modelling, improved customer segmentation, and more detailed business performance analysis.
