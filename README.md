# Project 2 – Streaming Finance Data with AWS Lambda

**Student:** Tanjila Tabassum  
**Course:** CIS 9760 – Big Data Technologies

## Project Overview

This project implements a near real-time financial data pipeline using AWS cloud services. Historical daily stock data is collected from the Alpha Vantage API for 66 companies, with 100 trading days of data per company.

AWS Lambda transforms the data into individual JSON records and streams them into Amazon Kinesis Data Streams. Amazon Data Firehose delivers the records to Amazon S3 for storage.

AWS Glue is used to catalog the stored data, and Amazon Athena calculates the average daily percentage change for each company at the monthly level.

The Athena query results are analyzed and visualized using Python in Google Colab.

## Technologies Used

- Alpha Vantage API
- AWS Lambda
- Amazon Kinesis Data Streams
- Amazon Data Firehose
- Amazon S3
- AWS Glue
- Amazon Athena
- SQL
- Python
- Pandas
- Matplotlib
- Google Colab

## Data Analysis

The daily percentage change is calculated by subtracting the opening stock price from the closing stock price, dividing the result by the opening price, and multiplying by 100.

The daily percentage changes are then averaged for each company and month using Amazon Athena.

## Visualization 1: Monthly Stock Performance Trends

**Question:** How does monthly stock performance vary among selected technology companies over time?

**Answer:** The line chart compares AAPL, AMZN, MSFT, NVDA, and GOOGL across the observed months. The highest monthly average daily percentage change was recorded by AAPL in 2026-07, with a value of 0.67 %. The lowest was recorded by NVDA  in  2026-11, with a value of -1.5 %. The chart highlights differences in monthly stock price movements across the selected companies.

<img width="1190" height="590" alt="image" src="https://github.com/user-attachments/assets/4f0c44ad-44c3-4255-90cb-6f6be1524726" />


## Visualization 2: Top 10 Companies

**Question:** Which companies had the highest average of their monthly average daily percentage changes?

**Answer:** The horizontal bar chart ranks the ten companies with the highest average monthly values. IBM achieved the highest value of 0.4098 %, followed by V. The chart provides a comparison of stock performance across the observed months.

<img width="1089" height="590" alt="image" src="https://github.com/user-attachments/assets/c03f95a3-c41e-4755-966d-22eb95772974" />


## Conclusion

This project demonstrates the integration of serverless computing, data streaming, cloud storage, interactive SQL querying, and data visualization. The resulting pipeline provides a practical approach to analyzing financial data using AWS services and Python.
