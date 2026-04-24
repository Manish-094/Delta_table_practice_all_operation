# 🚀 Delta Lake Hands-on Project (End-to-End)

## 📌 Overview
This project demonstrates end-to-end data operations using Delta Lake, including file-level behavior and transaction log analysis. It covers how Delta Lake handles immutable data, ACID transactions, and performance optimizations in a real-world scenario.

---

## 🧰 Tech Stack
- Apache Spark (PySpark)
- Delta Lake
- Databricks
- Git (Version Control)

---

## 🎯 Objectives
- Understand Delta Lake internals (`_delta_log`)
- Perform CRUD operations (INSERT, UPDATE, DELETE)
- Implement MERGE (Upsert)
- Explore Deletion Vectors (DV)
- Optimize data using OPTIMIZE and Z-ORDER
- Manage stale files using VACUUM
- Analyze versioning and time travel

---

## 📂 Project Workflow

### 🔹 Step 1: Initial Data Load
- Created a Delta table with initial records
- Observed `_delta_log` for `add` actions

**Result:**
- Single Parquet file created  
- Version 0 initialized  

---

### 🔹 Step 2: Append Operation
- Added new records using append mode

**Result:**
- New Parquet file added  
- No changes to existing files  
- Version incremented  

---

### 🔹 Step 3: Update Operation
- Updated specific records using conditions

**Internal Behavior:**
- New file created with updated rows  
- Old data marked invalid using Deletion Vectors (DV)  

**Result:**
- No full file rewrite  
- Efficient partial updates  

---

### 🔹 Step 4: Delete Operation
- Deleted records based on condition

**Internal Behavior:**
- Rows marked as deleted using DV  
- No new file created (in most cases)  

---

### 🔹 Step 5: MERGE (Upsert)
- Performed UPSERT using source DataFrame

**Logic:**
- Matched → UPDATE  
- Not matched → INSERT  

**Result:**
- Combined behavior of update + insert  
- New files created for modified data  

---

### 🔹 Step 6: OPTIMIZE
- Compacted multiple small files into fewer large files

**Result:**
- Improved query performance  
- Removed small file problem  
- Deletion Vectors cleaned up  

---

### 🔹 Step 7: VACUUM
- Removed stale (obsolete) files

**Notes:**
- Retention period (default: 7 days)  
- DRY RUN used to preview deletion  

---

## 🧠 Key Concepts Learned

### 🔸 Immutable Data
- Delta never updates files in place  
- Always creates new files  

---

### 🔸 Transaction Log (`_delta_log`)
- Maintains add/remove actions  
- Source of truth for table state  

---

### 🔸 Deletion Vectors (DV)
- Efficient row-level updates/deletes  
- Avoid full file rewrites  

---

### 🔸 Time Travel
```sql
SELECT * FROM table VERSION AS OF X;

🔸 ACID Transactions
Atomicity
Consistency
Isolation
Durability

📊 Version Evolution
Version	Operation	Description
v0	Initial Load	Base table created
v1	Append	New records added
v2	Update	Rows updated using DV
v3	Optimize	Files compacted
v4	Delete	Rows logically deleted
v5	Optimize	DV removed, clean file

⚡ Performance Optimization
OPTIMIZE → File compaction
Z-ORDER → Data clustering
Partitioning → Faster pruning
Data Skipping → Metadata-based filtering

⚠️ Important Notes
Serverless compute restricts low retention VACUUM
Avoid RETAIN 0 HOURS in production
Always validate before running VACUUM

🔍 How to Run
Create a Delta table
Perform append/update/delete operations
Inspect _delta_log
Run OPTIMIZE
Run VACUUM (DRY RUN recommended)

📌 Conclusion

This project provides a deep understanding of Delta Lake internals, including how data is stored, updated, and optimized. It bridges the gap between theoretical concepts and practical implementation.

⭐ Author

Manish Patel

🔗 Future Enhancements
Implement SCD Type 2 using MERGE
Add streaming pipeline with Delta
Integrate with Airflow / orchestration
Performance benchmarking
