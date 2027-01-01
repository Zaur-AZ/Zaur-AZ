# Zaur

**Drilling & Workover Engineer · Data Analytics**

I have over 13 years of experience in drilling, well construction and workovers. My work includes planning sidetracks, designing bottomhole assemblies and modelling hydraulics, torque and drag. I use Python and SQL to explore engineering and operational data.

## How accurately can we estimate drilling speed?

In a single-well study, I compared seven regression models for estimating rate of penetration (ROP). After filtering the data for active drilling, I used 42,036 records and 14 features, including weight on bit, pump pressure and top drive torque.

| Model | Mean absolute error | R² |
| --- | ---: | ---: |
| Linear regression | 3.08 m/h | 0.62 |
| **Random forest** | **1.50 m/h** | **0.87** |

**[View Full Drilling ROP Prediction Project →](https://github.com/Zaur-AZ/drilling-rop-prediction)**

The random forest cut the average absolute error by about half. I used a random 70/30 split from one well, so the results describe performance on held-out measurements from that well. Testing on later drilling intervals and other wells would show how well the model generalizes.

## Other work

- **[SQL | Customer Order Analysis](https://github.com/Zaur-AZ/data-analytics-portfolio/blob/main/customer_orders.sql)**  
  Customer behavior analysis using joins, aggregations and window functions.

- **[Python | NYC Airbnb Data Analysis](https://github.com/Zaur-AZ/data-analytics-portfolio/blob/main/nyc_airbnb.ipynb)**  
  Exploratory data analysis, missing values, outlier detection and price comparison.

- **[Machine Learning | Principal Component Analysis](https://github.com/Zaur-AZ/data-analytics-portfolio/blob/main/pca_digits.ipynb)**  
  Dimensionality reduction and image reconstruction using PCA and Scikit-learn.

[Connect with me on LinkedIn](https://www.linkedin.com/in/zaur-musaev-753a0b135/)
