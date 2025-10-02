# 📊 UPI Transactions Dashboard (Power BI)

This repository contains an **interactive Power BI dashboard** for analyzing UPI transactions across different cities in India.  
It helps visualize transaction amounts, balances, and trends over time using filters and charts.

---

## 🚀 Features

- **Filters (Slicers):**

  - Bank Name (Sent & Received)
  - City
  - Device Type
  - Gender
  - Age Groups
  - Merchant Name
  - Payment Method
  - Purpose
  - Transaction Type

- **Visualizations:**

  - 📅 Monthly transaction trends (line chart & column chart)
  - 🏙️ City-wise transaction details (Bangalore, Delhi, Hyderabad, Mumbai)
  - 💰 Amounts & Remaining Balances in multiple currencies (EUR, USD, GBP, INR)
  - Interactive dashboard with dynamic filters

- **Insights:**
  - Track peak and low transaction months
  - Compare balances across different cities
  - Analyze city & currency-specific transaction behavior

---

## 📂 Repository Structure

PowerBI-UPI-Dashboard/
│── data/
│ └── UPI_Transactions_sample.xlsx # Sample/Anonymized dataset
│── dashboard/
│ └── UPI_Dashboard.pbix # Power BI file
│── images/
│ ├── dashboard_overview.png
│ ├── line_chart.png
│ └── table_view.png
│── README.md # Project documentation

---

## 🖼️ Dashboard Preview

### 1. Monthly Transaction Trend

![Line Chart](images/T1.png)

### 2. Amount Transactions Table

![Table View](images/T2.png)

---

## 📊 Dataset

- **File:** `UPI_Transactions_sample.xlsx`
- **Columns:**
  - `BankNameSent`, `BankNameReceived`
  - `City`, `DeviceType`, `Gender`, `AgeGroup`
  - `MerchantName`, `PaymentMethod`, `Purpose`, `TransactionType`
  - `Month`, `Currency`, `Amount`, `Remaining Balance`

---

## 🛠️ How to Use

1. Clone this repository:
   ```bash
   git clone https://github.com/techykunj/PowerBI-UPI-Dashboard.git
   ```
2. Open UPI_Dashboard.pbix in Power BI Desktop.
3. Connect to the dataset (UPI_Transactions_sample.xlsx).
4. Explore the interactive dashboard with filters & charts.

📌 Future Enhancements

- Add more advanced visuals (maps, heatmaps).
- Automate dataset refresh (using Power BI Service).
- Integrate Python/R scripts for deeper analytics.

👨‍💻 Author

- techykunj
