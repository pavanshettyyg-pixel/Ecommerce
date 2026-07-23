# 🛒 E-Commerce Sales Insights & Performance Analytics (Power BI)

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Data Analytics](https://img.shields.io/badge/Data_Analytics-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://microsoft.com)
[![Status](https://img.shields.io/badge/Project_Status-Completed-success?style=for-the-badge)]()

---

## 📌 Project Overview

This repository contains an end-to-end **E-Commerce Sales Insights & Performance Analytics** project developed using **Microsoft Power BI**. 

The goal of this project is to analyze transaction data, track business growth across key performance indicators (KPIs), evaluate product category profitability, monitor geographic customer trends across the United States, and diagnose logistics and delivery performance.

The interactive Power BI dashboard (`Ecommerce_Sales_Insights.pbix`) enables business stakeholders, executive managers, and supply chain analysts to identify revenue drivers, spot margin leaks, and optimize delivery schedules.

---

## 📊 Key Executive Summary & Business Metrics

Based on the core dataset analysis of **113,270 transaction records** (January 2021 – December 2022):

| Metric | Value | Description |
| :--- | :--- | :--- |
| 💰 **Total Sales Revenue** | **$23,163,662.56** | Combined sales across all product categories |
| 📈 **Total Net Profit** | **$2,613,068.89** | Overall bottom-line net profit |
| 🏷️ **Profit Margin** | **11.28%** | Aggregate net margin across all sales |
| 📦 **Total Quantity Sold** | **222,866 units** | Total product units shipped |
| 🛒 **Total Orders** | **113,270 orders** | Total completed transactions |
| 👥 **Unique Customers** | **42,047 customers** | Distinct customer base |
| 💳 **Average Order Value (AOV)** | **$204.50** | Average sales value per order |
| 🚚 **Late Delivery Rate** | **54.78%** | Percentage of shipments exceeding scheduled delivery days |

---

## 🔍 In-Depth Analytical Breakdown

### 1. 📦 Category & Product Performance

Office Supplies drives the majority of transaction volume and overall revenue, while Furniture and Technology represent high-ticket product segments.

* **Office Supplies**: **$13.92M Sales** (60.1%) | **$1.58M Profit** | 68,111 Orders
* **Furniture**: **$5.01M Sales** (21.6%) | **$556.5K Profit** | 24,443 Orders
* **Technology**: **$4.23M Sales** (18.3%) | **$479.2K Profit** | 20,716 Orders

**Top Performing Products by Sales & Profit:**
1. *Staples* — $113,516 Sales | $11,858 Profit
2. *Staple envelope* — $112,117 Sales | $11,903 Profit
3. *Easy-staple paper* — $99,214 Sales | $11,299 Profit

---

### 2. 👥 Customer Segment Insights

The customer base is categorized into three main segments:

* **Consumer Segment**: Accounts for **$11.99M Sales** (51.8%) and **$1.37M Profit** (58,714 orders).
* **Corporate Segment**: Accounts for **$7.02M Sales** (30.3%) and **$789.7K Profit** (34,322 orders).
* **Home Office Segment**: Accounts for **$4.16M Sales** (17.9%) and **$451.1K Profit** (20,234 orders).

---

### 3. 🗺️ Regional Distribution

Sales are distributed across four main US geographic regions covering **49 States & 531 Cities**:

* **West Region**: **$7.42M Sales** | **$863.0K Profit** (36,295 orders)
* **East Region**: **$6.59M Sales** | **$751.8K Profit** (32,260 orders)
* **Central Region**: **$5.39M Sales** | **$584.9K Profit** (26,314 orders)
* **South Region**: **$3.76M Sales** | **$413.4K Profit** (18,401 orders)

---

### 4. 🚚 Logistics & Fulfillment Diagnosis

Shipping efficiency analysis reveals significant operational bottlenecks:

| Delivery Status | Order Count | Percentage (%) | Impact & Observation |
| :--- | :---: | :---: | :--- |
| ⚠️ **Late delivery** | **62,051** | **54.78%** | Over half of orders suffer from delivery delays |
| ⚡ **Advance shipping** | **25,930** | **22.89%** | Delivered ahead of schedule |
| ✅ **Shipping on time** | **20,393** | **18.00%** | Delivered on scheduled date |
| ❌ **Shipping canceled** | **4,896** | **4.32%** | Canceled orders |

**Shipping Class Mix:**
* **Standard Class**: 67,627 orders (59.70%)
* **Second Class**: 22,053 orders (19.47%)
* **First Class**: 17,404 orders (15.37%)
* **Same Day**: 6,186 orders (5.46%)

---

## 📂 Repository File Structure

```plain
Ecommerce/
├── Ecommerce_Sales_Insights.pbix    # Main Power BI Report File (Data Models, Visuals, DAX)
├── Ecommerce_data.csv               # Primary transactional dataset (113,270 records)
├── Longitude&Latitude_data.csv     # Geospatial reference table for US State coordinates
├── Background_Image.jpg             # Custom background theme canvas for Power BI canvas design
└── README.md                        # Documentation & Project Guide
```

---

## 📑 Data Dictionary

### `Ecommerce_data.csv`
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `customer_id` | String | Unique identifier for the customer |
| `customer_first_name` | String | Customer's first name |
| `customer_last_name` | String | Customer's last name |
| `category_name` | String | Broad product category (*Office Supplies, Furniture, Technology*) |
| `product_name` | String | Name of the specific product purchased |
| `customer_segment` | String | Target market segment (*Consumer, Corporate, Home Office*) |
| `customer_city` | String | Customer city location |
| `customer_state` | String | Customer state location |
| `customer_country` | String | Customer country location |
| `customer_region` | String | Geographic sales region (*West, East, Central, South*) |
| `delivery_status` | String | Shipment status (*Late delivery, Advance shipping, Shipping on time, Canceled*) |
| `order_date` | Date | Date when the order was placed (`DD-MM-YYYY`) |
| `order_id` | String | Unique identifier for the order transaction |
| `ship_date` | Date | Date when the order was shipped |
| `shipping_type` | String | Class of shipping (*Standard Class, Second Class, First Class, Same Day*) |
| `days_for_shipment_scheduled` | Integer | Target shipping timeline in days |
| `days_for_shipment_real` | Integer | Actual shipping timeline taken in days |
| `order_item_discount` | Float | Discount applied per order item |
| `sales_per_order` | Float | Total sales revenue per order item |
| `order_quantity` | Integer | Number of units ordered |
| `profit_per_order` | Float | Net profit generated per order item |

### `Longitude&Latitude_data.csv`
| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `state` | String | Two-letter US state abbreviation (e.g., `CA`, `NY`) |
| `latitude` | Float | Geographic latitude coordinate |
| `longitude` | Float | Geographic longitude coordinate |
| `name` | String | Full name of the state |

---

## 💡 Strategic Recommendations for Business Growth

1. **Address Fulfillment Delays**:
   - **54.78% of orders are delivered late**. Optimizing third-party logistics (3PL) contracts, establishing regional warehouse hubs in high-volume regions (West & East), and improving shipment scheduling algorithms will significantly improve customer satisfaction and reduce cancellations.

2. **Capitalize on Top Categories & High-Margin Items**:
   - *Office Supplies* drives 60% of revenue and overall profit. Bundle high-margin office supplies with slower-moving tech items to increase cart value.

3. **Re-evaluate Underperforming & Loss-Making Products**:
   - Certain products (such as select conference tables and high-end gaming accessories) exhibit negative net margins due to heavy discounts or high shipping/returns cost. Review product pricing strategies or vendor contracts for these items.

4. **Expand Corporate & Home Office Segment Loyalty**:
   - While the Consumer segment represents 51.8% of sales, Corporate and Home Office segments offer higher Average Order Value (AOV). Tailor bulk-purchasing incentives and subscription supply programs for corporate accounts.

---

## 🛠️ How to Open and View the Project

1. **Prerequisites**: Download and install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. **Clone / Download**: Clone or download this repository to your local directory.
3. **Launch Report**: Open `Ecommerce_Sales_Insights.pbix` in Power BI Desktop.
4. **Data Connections**: If prompted to update data source paths:
   - Go to `Transform Data` -> `Data Source Settings`.
   - Update file paths pointing to `Ecommerce_data.csv` and `Longitude&Latitude_data.csv` in your local directory.
