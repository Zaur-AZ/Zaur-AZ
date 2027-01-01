# Zaur

**Drilling & Workover Engineer · Data Analytics**

I have over 13 years of experience in drilling, well construction and workovers. My work includes planning sidetracks, designing bottomhole assemblies and modelling hydraulics, torque and drag. I use Python and SQL to explore engineering and operational data.

## How accurately can we estimate drilling speed?

In a single-well study, I compared seven regression models for estimating rate of penetration (ROP). After filtering the data for active drilling, I used 42,036 records and 14 features, including weight on bit, pump pressure and top drive torque.

| Model | Mean absolute error | R² |
| --- | ---: | ---: |
| Linear regression | 3.08 m/h | 0.62 |
| **Random forest** | **1.50 m/h** | **0.87** |

The random forest cut the average absolute error by about half. I used a random 70/30 split from one well, so the results describe performance on held-out measurements from that well. Testing on later drilling intervals and other wells would show how well the model generalizes.

## Other work

- **SQL** · Comparing consecutive orders with window functions and analyzing customer activity.
- **Python** · Exploring how missing values and outliers affect comparisons of New York City rental prices.
- **Machine learning** · Evaluating regression models and exploring feature selection and dimensionality reduction.

[Connect with me on LinkedIn](https://www.linkedin.com/in/zaur-musaev-753a0b135/)
