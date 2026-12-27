# 🍔 Food Sales, Delivery and Payment Analysis

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/MS%20Excel-Data-217346?logo=microsoftexcel&logoColor=white)

> An interactive Power BI dashboard built on 30,000 food orders (2022 to 2025) from 20 restaurants in 7 cities.

## 📖 Introduction

Food delivery businesses need to know what sells, which restaurants earn the most, how long deliveries take and how customers pay. This project turns raw order records in Excel into two Power BI dashboard pages that answer those questions.

## 🎯 Objectives

- Measure revenue, order volume, average order value and success rate.
- Compare revenue by food category and restaurant.
- Study how traffic and vehicle type relate to delivery time.
- Understand which payment methods bring in revenue.

## 🗂️ Dataset

`Food_sales_analysis.xlsx` has **30,000 rows and 20 columns**, one row per order.

| Group | Columns |
|---|---|
| Order | Order_ID, User_ID, Order_Date, Order_Status |
| Restaurant and food | Restaurant_ID, Restaurant_Name, Item_Name, Food_Category |
| Sales | Quantity, Total_Price, Payment_Method |
| Delivery | Delivery_Time, Delivery_Duration_Minutes, Delivery_Distance_km, City, Traffic_Level |
| Driver | Driver_ID, Driver_Vehicle, Driver_Availability, Rating |

`Delivery_Time` is blank for the 1,546 cancelled orders.

## 🧰 Tools used

- **Microsoft Excel:** data storage
- **Microsoft Power BI:** measures, visuals, slicers and dashboard design

## 📊 Dashboard 1: Restaurant and revenue

![Restaurant and revenue dashboard](images/revenue_dashboard.png)

This screenshot is filtered to **Assiut**, using the City slicer.

| KPI (Assiut) | Value |
|---|---:|
| Success rate (delivered orders) | 88.86% |
| Average order value | 448.52 |
| Total orders | 2,092 |
| Total revenue (all order statuses) | 938.31K |

- **Fast Food** earns the most (322.95K, 34.4%), followed by **Italian** (195.59K).
- **Domino's** is the top restaurant, followed by KFC, McDonald's and Pizza Hut.
- Delivered orders alone account for 835.96K of the revenue.

## 🚚 Dashboard 2: Delivery and payment

![Delivery and payment dashboard](images/delivery_payment_dashboard.png)

| KPI (all cities) | Value |
|---|---:|
| Average delivery duration (all orders) | 37.00 minutes |
| Drivers in the data | 999 |
| Average rating | 3.86 |
| Online payments (Wallet and Credit Card) | 10.20M |
| Cash payments | 3.33M |

> **Note:** in the screenshot, the values on four cards are assigned to the wrong titles. The table above gives the correct values.

- High traffic averages **57.7 minutes**, compared with 35.3 for medium and 22.7 for low.
- Bicycles average 33.9 minutes, motorbikes 37.6 and cars 37.7. This does not show that bicycles are faster, since distance and traffic were not controlled.
- By revenue, Wallet leads (39.4%), then Credit Card (36.0%) and Cash (24.6%).

## 💡 Recommendations

- Allow longer delivery estimates during high traffic.
- Keep popular categories and top restaurants well supported.
- Track cancelled orders (1,546, about 5%) and find their causes.

## ▶️ How to explore

The screenshots are shown above. The data is in `Food_sales_analysis.xlsx`, which can be loaded with **Get data → Excel workbook** in Power BI Desktop.

## 📁 Project structure

```text
.
├── README.md
├── Food_sales_analysis.xlsx
└── images/
    ├── revenue_dashboard.png
    └── delivery_payment_dashboard.png
```

## 🔮 Future scope

- Monthly and yearly revenue trends
- Cancellation analysis by city and restaurant
