# 📊 E-Commerce Data Pipeline (S3 → MySQL with CDC)

## 🚀 Overview
This project implements an end-to-end data pipeline that:

- Extracts CSV data from AWS S3  
- Cleans and preprocesses the data using Pandas  
- Loads data into a MySQL database  
- Performs Change Data Capture (CDC) (Insert, Update, Delete detection)  
- Stores processed and historical snapshots back to S3  

---

## 🛠️ Tech Stack
- Python  
- AWS S3 (boto3)  
- Pandas  
- MySQL (SQLAlchemy + mysql-connector)  
- CDC Logic (custom implementation)  

---
## 📁 Project Structure

```
S3 Bucket (ecom-data-417)
│
├── Raw-data/           # Input CSV files
├── cleaned-data/       # Cleaned CSV output
└── hiatorical-data/    # Snapshot + CDC history
```

---


---

## ⚙️ Features

### ✅ Data Extraction
- Reads all CSV files from S3 (`Raw-data/`)  
- Uses pagination for large datasets  

### 🧹 Data Cleaning
- Standardizes column names  
- Removes duplicates  
- Converts all values to string (for CDC consistency)  

### 🗄️ Database Handling
- Automatically creates database if not exists  
- Dynamically creates tables based on schema  
- Supports full overwrite and incremental updates  

### 🔄 Change Data Capture (CDC)

**Detects:**
- Insert → New records  
- Update → Modified records  
- Delete → Missing records  

**Adds:**
- `operation` column → insert/update/delete/latest  
- `timestamp` column → execution time  

---

## 📦 Data Storage
- Cleaned data → `cleaned-data/`  
- Latest snapshot → `hiatorical-data/`  
- Old archive → automatically removed before new snapshot  

---

## 🔁 Pipeline Flow
```
S3 (Raw CSV)
↓
Load into Pandas
↓
Data Cleaning
↓
Upload Cleaned Data to S3
↓
Check MySQL Table
↓
Initial Load OR CDC Logic
↓
Update Database
↓
Store Snapshot in S3

```
