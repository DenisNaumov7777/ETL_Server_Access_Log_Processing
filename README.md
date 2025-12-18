# ETL Server Access Log Processing (Apache Airflow)

This project demonstrates a simple ETL (Extract, Transform, Load) pipeline built using **Apache Airflow**.

The DAG downloads a web server access log file, extracts required fields, transforms the data, and loads the processed output into a final file.

---

## 📌 Project Description

The ETL pipeline performs the following steps:

1. **Download** the server access log file from a remote URL  
2. **Extract** the `timestamp` and `visitorid` fields  
3. **Transform** the data by capitalizing the `visitorid`  
4. **Load** the final output into `capitalized.txt`  
5. **Verify** the output by printing file contents  

---

## 🗂️ Dataset

**Source URL:**

https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBM-DB0250EN-SkillsNetwork/labs/Apache%20Airflow/Build%20a%20DAG%20using%20Airflow/web-server-access-log.txt 


**Fields in the log file:**

- timestamp (TIMESTAMP)
- latitude (FLOAT)
- longitude (FLOAT)
- visitorid (CHAR)
- accessed_from_mobile (BOOLEAN)
- browser_code (INT)

---

## ⚙️ DAG Overview

**DAG Name:** `ETL_Server_Access_Log_Processing`  
**Schedule:** Daily  
**Tasks:**

download → extract → transform → load → check


---

## 📁 Project Structure

```text
ETL_Server_Access_Log_Processing/
├── ETL_Server_Access_Log_Processing.py
├── README.md
├── .gitignore

````

---

## 🚀 How to Run

1. Copy the DAG file into Airflow DAGs directory:

   ```bash
   cp ETL_Server_Access_Log_Processing.py $AIRFLOW_HOME/dags
   ```

2. Verify DAG is detected:

   ```bash
   airflow dags list | grep ETL_Server_Access_Log_Processing
   ```

3. Trigger the DAG from Airflow UI or CLI:

   ```bash
   airflow dags trigger ETL_Server_Access_Log_Processing
   ```

---

## 🧪 Verification

After successful execution, the final output file will be:

```
capitalized.txt
```

Containing:

* timestamp
* VISITORID (capitalized)

---

## 🛠️ Technologies Used

* Python
* Apache Airflow
* Requests library
* Linux CLI

---

## 📚 Course Reference

IBM Data Engineering
Apache Airflow – Build a DAG using Airflow (Practice Exercise)

---

## ✅ Status

✔ DAG imported successfully
✔ Tasks executed without errors
✔ Output file generated

---
