# Brazilian E-Commerce Analysis

This project explores the Brazilian Olist e-commerce dataset to understand operational performance and customer purchasing behavior. The analysis focuses on delivery efficiency, seller performance, product characteristics, and customer segmentation using Python-based data analysis and clustering techniques.

---

## Project Objectives

The main goals of this project are to:

- Analyze delivery performance and identify patterns in shipping times
- Examine how product characteristics (such as weight and price) affect delivery duration
- Evaluate seller performance and fulfillment efficiency
- Understand customer purchasing behavior
- Segment customers based on Recency, Frequency, and Monetary (RFM) metrics

---

## Dataset

The dataset used in this project is the **Brazilian Olist E-commerce dataset**.

Source:  
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The dataset contains transactional information from a Brazilian e-commerce platform, including:

- Orders
- Order items
- Products
- Customers
- Sellers
- Reviews
- Payments
- Geolocation data

---

## Tools and Technologies

The analysis was conducted using:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Analysis Overview

The project is structured in several stages:

### 1. Data Exploration
Initial exploration of the dataset to understand structure, relationships between tables, and data quality.

### 2. Delivery Performance Analysis
Evaluation of delivery times across orders to understand logistics efficiency and identify delays.

### 3. Product and Category Analysis
Investigation of how product characteristics such as weight, category, and price influence delivery duration.

### 4. Seller Performance Analysis
Assessment of delivery performance across different sellers to identify variations in fulfillment efficiency.

### 5. Customer Behavior Analysis
Examination of customer purchasing patterns and frequency of purchases.

### 6. Customer Segmentation
RFM analysis (Recency, Frequency, Monetary) was used to segment customers into behavioral groups using clustering techniques.

---

## Key Insights

- Most customers make only a single purchase, suggesting opportunities to improve customer retention.
- Delivery times vary across product categories and sellers, indicating differences in logistics complexity and operational efficiency.
- Some customers generate significantly higher spending, highlighting the importance of identifying and retaining high-value customers.
- Customer segmentation reveals distinct groups such as high-value customers, loyal repeat buyers, recent customers, and inactive customers.

---

## Project Notebook

The full analysis can be found in the Jupyter notebook:

`brazilian_ecommerce_delivery_and_customer_segmentation.ipynb`

---

## Conclusion

This analysis provides insights into both operational performance and customer behavior within the e-commerce platform. The findings can support data-driven decisions aimed at improving logistics efficiency, monitoring seller performance, and designing targeted marketing strategies to increase customer retention and long-term value.
