# Brazilian E-Commerce Analysis

Exploratory data analysis and customer segmentation of the Brazilian Olist e-commerce dataset.  
This project examines delivery performance, product logistics, seller behavior, and customer purchasing patterns using Python, Pandas, and clustering techniques.

---

## Project Overview

The goal of this project is to analyze operational and customer behavior patterns in an e-commerce platform.  
The analysis focuses on understanding:

- Delivery performance and delays
- Product category differences in shipping times
- Seller performance variation
- Customer purchasing behavior
- Customer segmentation using RFM analysis and clustering

These insights can help businesses improve logistics efficiency, optimize operations, and develop targeted marketing strategies.

---

## Key Analysis Areas

### Delivery Performance
The majority of orders are delivered within a reasonable timeframe, indicating generally efficient logistics operations. However, the distribution of delivery times shows that some orders experience significantly longer delays, suggesting opportunities to improve delivery consistency.

### Product Characteristics and Delivery
Product attributes such as category and weight appear to influence delivery times. Certain product types require longer shipping durations, likely due to handling complexity or logistics requirements.

### Seller Performance
Delivery times vary across sellers, indicating differences in fulfillment efficiency or geographic distribution. Identifying high-performing sellers may help improve overall platform performance.

### Customer Purchasing Behavior
Most customers in the dataset appear to be one-time buyers, suggesting that improving customer retention could increase repeat purchases and overall revenue.

### Customer Segmentation
Customer segmentation was performed using **RFM analysis (Recency, Frequency, Monetary value)** combined with **K-Means clustering**.  
The clustering revealed four distinct customer groups with different purchasing behaviors, providing a foundation for targeted marketing strategies.

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn (K-Means clustering)  
- Jupyter Notebook  

---

## Key Visualizations

The project includes several visualizations to explore operational and customer insights:

- Distribution of delivery times  
- Product categories with longest delivery times  
- Customer segmentation scatter plots  
- Customer segment profile heatmaps  

These visualizations help highlight patterns in logistics performance and customer behavior.

---

## Dataset

The dataset used in this project is the **Brazilian Olist E-Commerce Dataset**, available on Kaggle:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The dataset contains information about:

- Orders  
- Customers  
- Products  
- Sellers  
- Payments  
- Reviews  
- Geolocation data  

---

## Project Structure

