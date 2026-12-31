Fraud Detection Analysis

Project Overview:

This project explores transaction data to identify fraud patterns and understand where fraudulent activity is more prominent. 
The main focus was on using SQL to analyze transaction records and building an interactive Power BI dashboard to present the findings.

The project uses the IEEE-CIS Fraud Detection dataset. SQL analysis was performed in Hex using DuckDB, while Power BI was used to build the final dashboard.

The goal was to look beyond the overall fraud rate and examine how fraud patterns vary across product categories, device types, card types, and transaction months.

Tools Used:

SQL (DuckDB)/Hex

Power BI Desktop

Python (Google Colab)

SQL Analysis:

SQL was the primary tool used for data exploration and analysis.
The analysis covered:

Total transaction volume and fraudulent transaction count

Overall fraud rate

Total monetary value associated with fraudulent transactions

Fraud rates across different product categories

Fraud rates by device type and card type

Monthly variations in fraud rates

Comparison of fraudulent transaction values across product categories

The transaction and identity datasets were also joined using TransactionID to bring together transaction-level and identity-related information.

Dashboard:

The Power BI dashboard presents the key findings through KPI cards and visualizations.

The dashboard includes:

Total Transactions

Total Fraud Transactions

Fraud Rate

Total Fraud Value

Fraud Rate by Transaction Month

Fraud Rate by Card Type

Fraud Rate by Product Category

Fraud Rate by Device Type

Total Fraud Value by Product Category

The dashboard focuses on both fraud frequency and monetary impact, making it easier to identify patterns that may not be visible when looking at transaction counts alone.

![Fraud Detection Analysis Dashboard](Dashboard/fraud%20detection%20analysis%20dashboard.png)

Key Findings

Some of the observations from the analysis include:

The overall fraud rate was approximately 3.50% across 590,540 transactions.

Fraudulent transactions accounted for approximately $3.08 million in transaction value.

Product category C had the highest fraud rate at 11.69%.

Product category W accounted for the highest fraudulent transaction value, approximately $2.05 million.

Mobile transactions had a higher fraud rate (10.17%) than desktop transactions (6.52%).

Credit card transactions had a higher fraud rate (6.68%) than debit card transactions (2.43%).

Fraud rates varied across the months represented in the dataset, with July showing the highest rate at approximately 4.39%.

These findings highlight differences in fraud patterns across transaction categories and provide areas that could be explored further.


Business Impact and Recommendations

The analysis highlights a few areas where businesses could focus their fraud monitoring efforts.

Product category C had the highest fraud rate at 11.69%. Businesses could consider applying closer monitoring and additional verification to transactions within this category.

Product category W accounted for approximately $2.05 million in fraudulent transaction value. Even though its fraud rate was lower, the monetary exposure makes it an important area for investigation and risk monitoring.

Mobile transactions showed a higher fraud rate than desktop transactions. Businesses could review mobile transaction activity and assess whether additional account or transaction verification measures are needed.

Credit card transactions had a higher observed fraud rate than debit card transactions. This could help inform risk-based monitoring strategies for different payment types.

Fraud rates varied across the months, with July showing the highest rate. Fraud teams could use these trends to review monitoring coverage and investigation capacity during periods with higher observed activity.

Overall, the analysis can help fraud prevention teams prioritize investigations, allocate monitoring resources, and identify transaction segments that may require closer attention. These recommendations should be validated against additional data before being used to change operational fraud policies.

Limitations:

Dataset availability: 
The original dataset files are not included in this GitHub repository. 
The dataset access and usage rules do not permit redistribution, so users will need to obtain the data through the original source and follow its terms of access.

Python data consistency: 
During the project, inconsistencies were encountered between the Python and SQL dataset imports. To avoid presenting conflicting results, the final analysis were based primarily on the SQL results.

No machine learning: 
This project focuses on exploratory analysis and business intelligence. No machine learning models or predictive fraud detection systems were developed.

Observational analysis: 
The findings show patterns and differences in the available data. They do not establish that a particular transaction characteristic causes fraud.

Dataset limitations: 
The analysis is limited to the information available in the provided dataset. It may not capture all factors involved in real-world fraud investigations.

Time interpretation: 
The monthly analysis uses a reference date to translate the dataset's relative transaction time into month labels. These labels should not be treated as verified calendar dates.


Project Takeaway

This project gave me an opportunity to work with a large transaction dataset, use SQL to investigate fraud patterns, and translate the results into a Power BI dashboard.

It also reinforced the importance of validating data before drawing conclusions, especially when working with multiple tools and data imports.

