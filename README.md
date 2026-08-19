# Government Citizen Service Analytics Dashboard

An interactive **Power BI dashboard** designed to monitor and understand government citizen service requests, service demand, geographical patterns, request status, and resolution performance.

The project combines **Excel, MySQL/SQL, Power Query, DAX, and Power BI** to transform structured government datasets into an interactive reporting solution.

---

## 📌 Problem Statement

Government organisations handle a large number of citizen service requests related to areas such as waste management, roads, parking, public spaces, graffiti, and other municipal services.

When these requests are stored as raw records, it can be difficult to identify:

* High-demand service categories
* Frequently reported locations
* Open and ongoing requests
* Long-running requests
* Resolution performance
* Service trends over time
* Data-quality issues

This project addresses these challenges by creating an integrated dashboard that presents important service information through **KPIs, charts, filters, comparisons, and interactive report pages**.

---

## 🎯 Objectives

* Prepare and organise government datasets
* Clean and validate data using Excel and SQL
* Store and manage structured data using MySQL
* Build appropriate Power BI relationships
* Create KPI measures using DAX
* Analyse service-request volume and status
* Monitor resolution performance
* Identify high-demand categories and locations
* Present population and social-indicator information
* Build a professional interactive Power BI dashboard

---

## 🛠️ Technologies Used

| Technology      | Purpose                            |
| --------------- | ---------------------------------- |
| **Excel**       | Data preprocessing                 |
| **MySQL / SQL** | Data storage, cleaning and queries |
| **Power Query** | Data transformation                |
| **DAX**         | KPI and calculated measures        |
| **Power BI**    | Data modelling and dashboard       |
| **GitHub**      | Version control and documentation  |

---

## 📂 Datasets

### Service Requests

Contains citizen service-request information including:

* Category
* Service description
* Suburb
* Request status
* Date received/completed
* Days to complete
* Data-quality fields

**Total records: 46,479**

### Population Forecast

Contains population information by:

* Geography
* Year
* Gender
* Age

**Forecast period: 2023–2043**

### Street Addresses

Contains:

* Street information
* Suburb
* Address records
* Latitude / Longitude
* Geographic identifiers

**Approximately 63,721 records**

### Social Indicators

Contains social-indicator information for:

* **2020 — 664 records**
* **2022 — 666 records**

The two datasets are combined into a SQL view called:

`social_comparison`

**Total: 1,330 records**

---

## 🔄 Project Workflow

```text
Government Datasets
       ↓
Excel Preprocessing
       ↓
MySQL / SQL
       ↓
Cleaning & Transformation
       ↓
Power Query
       ↓
Data Modelling
       ↓
DAX Measures
       ↓
Power BI Dashboard
```

---

## 📊 Dashboard Pages

### 1. Executive Overview

Provides a high-level view using KPI cards and summary visuals.

### 2. Service Request Analysis

Explores request volume, categories, suburbs, statuses, and service descriptions.

### 3. Service Performance

Focuses on resolution time, long-running requests, service status, and performance comparisons.

### 4. Population Forecast

Displays population trends by year, geography, gender, and age group.

### 5. Street Address & Geography

Provides street, suburb, address, and geographical information.

### 6. Social Indicators

Compares social-indicator information across **2020 and 2022**.

### 7. Executive Summary

Combines the most important KPIs and visuals into a management-level summary.

---

## 📈 Key KPIs

| KPI                     |       Value |
| ----------------------- | ----------: |
| Total Service Requests  |  **46,479** |
| Open / Ongoing Requests |     **848** |
| Average Resolution Days |   **15.07** |
| Long Running Requests   |     **161** |
| Street Address Records  | **~63,721** |
| Social Survey Records   |   **1,330** |

---

## 🎨 Dashboard Features

* KPI Cards
* Interactive Charts
* Slicers and Filters
* Data Model & Relationships
* DAX Measures
* Page Navigator
* Executive Summary
* Service Performance Analysis
* Population Forecast Visualisation
* 2020 vs 2022 Social Comparison

---

## 🚀 Outcome

The final **Government Citizen Service Analytics Dashboard** provides a consolidated and interactive view of government service information.

It helps stakeholders understand **service demand, request status, resolution performance, geographical patterns, population trends, social indicators, and data quality** through a single Power BI reporting solution.

---

## 📌 Project Deliverable

**Power BI Report:** `milestoneproject.pbix`

**Tools:** Excel • MySQL • SQL • Power Query • DAX • Power BI • GitHub
