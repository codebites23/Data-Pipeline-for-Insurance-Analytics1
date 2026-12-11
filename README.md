# 🚀 End-to-End Data Pipeline for Insurance Analytics

### Python · PySpark · Airflow · PostgreSQL · Docker

## 📌 Overview

This project implements a **production-ready end-to-end data engineering pipeline** for insurance analytics. Using a dataset of insurance customers, the system **ingests, processes, and transforms data** to support downstream analytics and reporting.

The solution combines:

* **PySpark** for scalable data processing
* **Airflow** for workflow orchestration
* **PostgreSQL** for structured storage
* **Docker** for containerized deployment

---


## 🎯 Objective

Build a **fully automated, deployable data pipeline** that:

* Ingests raw insurance data from multiple sources
* Cleans, transforms, and aggregates datasets
* Loads processed data into a database for analytics
* Orchestrates tasks using Airflow
* Supports containerized deployment for reproducibility

---

## 🛠️ Technical Highlights

* ⚡ **PySpark** for distributed data processing
* 📊 **PostgreSQL** as a data warehouse for structured storage
* 🚀 **Airflow** for scheduling and orchestrating data workflows
* 🐳 **Dockerized services** for easy deployment and reproducibility
* 🗂️ **Modular pipeline design** for easy maintenance

---

## ⚙️ Pipeline Architecture

| Stage                  | Description                                |
| ---------------------- | ------------------------------------------ |
| Data Ingestion         | Load raw data from CSV/JSON sources        |
| Data Cleaning          | Handle missing values, standardize formats |
| Data Transformation    | Feature engineering and aggregation        |
| Data Loading           | Store processed data in PostgreSQL tables  |
| Workflow Orchestration | Airflow DAGs to schedule and monitor tasks |

---


## 🚀 How to Run

### 🔧 Local Setup

```bash
# Install dependencies
pip install -r requirements.txt

# Start Airflow
airflow db init
airflow scheduler &
airflow webserver --port 8080
```

### 🐳 Docker Deployment

```bash
# Build Docker image
docker build -t insurance-data-pipeline .

# Run container
docker run -d -p 8080:8080 insurance-data-pipeline
```

Airflow UI available at:

```
http://localhost:8080
```

---

## ✅ What This Project Demonstrates

✔ End-to-end data pipeline architecture
✔ Scalable ETL using PySpark
✔ Workflow orchestration with Airflow
✔ Data storage in PostgreSQL for analytics
✔ Deployment-ready infrastructure with Docker
✔ Modular and maintainable design

