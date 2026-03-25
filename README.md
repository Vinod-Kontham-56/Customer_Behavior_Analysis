# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview
This project analyzes customer shopping behavior using transactional data from 3,900 purchases across multiple product categories.  
The goal is to uncover insights into spending patterns, customer segments, product preferences, and subscription behavior to support better business decisions.

---

## 📊 Dataset Summary
- Total Rows: 3,900  
- Total Columns: 18  

### Key Features
- Customer Demographics: Age, Gender, Location, Subscription Status  
- Purchase Details: Item Purchased, Category, Purchase Amount, Season, Size, Color  
- Shopping Behavior: Discount Applied, Promo Code Used, Previous Purchases, Frequency, Review Rating, Shipping Type  

- Missing Data: 37 values in Review Rating column  

---

## 🧹 Data Preprocessing (Python)
- Loaded dataset using pandas  
- Used df.info() and df.describe() for initial exploration  
- Handled missing values using median imputation by category  
- Renamed columns to snake_case  
- Created new features:
  - age_group  
  - purchase_frequency_days  
- Removed redundant column: promo_code_used  
- Loaded cleaned data into PostgreSQL  

---

## 🧠 SQL Analysis (Business Insights)

### Key Analysis Performed:
1. Revenue by Gender  
2. High-Spending Discount Users  
3. Top 5 Products by Rating  
4. Shipping Type Comparison  
5. Subscribers vs Non-Subscribers  
6. Discount-Dependent Products  
7. Customer Segmentation  
8. Top 3 Products per Category  
9. Repeat Buyers vs Subscription  
10. Revenue by Age Group  

---

## 📈 Key Insights
- Male customers generated higher revenue than female customers  
- Express shipping users spend slightly more than standard users  
- Non-subscribers contribute more total revenue, but average spend is similar  
- Loyal customers dominate the dataset  
- Young adults contribute the highest revenue  
- Certain products are highly dependent on discounts  

---

## 📊 Dashboard (Power BI)
An interactive dashboard was built to visualize:
- Customer count  
- Average purchase amount  
- Revenue by category  
- Sales distribution by age group  
- Subscription insights  

---

## 💡 Business Recommendations
- Boost subscriptions with exclusive benefits  
- Introduce customer loyalty programs  
- Optimize discount strategies  
- Promote top-rated and best-selling products  
- Focus marketing on high-value customer segments  

---

## 🛠️ Tech Stack
- Python (Pandas)  
- SQL (PostgreSQL)  
- Power BI  

---

## 📂 Project Structure
