# Real-Time Data Engineering Pipeline with Kafka, CDC, Spark & Power BI

## 📌 Project Overview

This project demonstrates an end-to-end real-time data engineering pipeline using modern data streaming technologies. Data is generated using Faker, captured through Change Data Capture (CDC), streamed via Apache Kafka, processed using Spark Structured Streaming, and finally visualized in Power BI.

The project simulates a production-style architecture where transactional data continuously flows through the pipeline and is transformed into business-ready analytics.

---

## 🏗️ Architecture

```text
Faker Data Generator
        │
        ▼
Source PostgreSQL Database
        │
        ▼
Debezium CDC Connector
        │
        ▼
Apache Kafka Topics
        │
        ▼
Schema Registry (Avro)
        │
        ▼
Spark Structured Streaming
        │
        ▼
Data Transformations
        │
        ▼
Sink PostgreSQL Database
        │
        ▼
Power BI Dashboard
```

---

## 🚀 Tech Stack

| Component | Technology |
|------------|------------|
| Data Generation | Python Faker |
| Source Database | PostgreSQL |
| CDC | Debezium |
| Message Broker | Apache Kafka |
| Schema Management | Confluent Schema Registry |
| Stream Processing | Apache Spark Structured Streaming |
| Monitoring | Kafka UI |
| Containerization | Docker & Docker Compose |
| Destination Database | PostgreSQL |
| Visualization | Power BI |

---

## 📂 Project Workflow

### 1. Generate Data
Synthetic transaction records are generated using the Faker Python library and inserted into the source PostgreSQL database.

### 2. Capture Changes
Debezium monitors the source database and captures INSERT, UPDATE, and DELETE operations in real time.

### 3. Publish Events
Captured database changes are published as Kafka events to dedicated Kafka topics.

### 4. Manage Schemas
Schema Registry stores and manages Avro schemas, ensuring schema compatibility and data consistency.

### 5. Stream Processing
Spark Structured Streaming consumes Kafka topics and performs:

- Data validation
- Data cleansing
- Aggregations
- Business transformations
- Revenue calculations

### 6. Store Processed Data
The transformed data is written to a destination PostgreSQL database.

### 7. Visualize Insights
Power BI connects to the destination database and displays real-time business metrics and dashboards.

---

## 📊 Sample Use Cases

- Real-time sales analytics
- Customer transaction monitoring
- Event-driven data pipelines
- CDC implementation learning
- Kafka ecosystem practice
- Stream processing demonstrations

## ⚙️ Prerequisites

Before running the project, ensure the following are installed:

- Docker
- Docker Compose
- Python 3.x
- Apache Spark
- PostgreSQL Client
- Power BI Desktop

---

## 🐳 Running the Project

### Clone the Repository

```bash
git clone https://github.com/<your-username>/realtime-data-pipeline.git

cd realtime-data-pipeline
```

### Start Infrastructure

```bash
docker-compose up -d
```

### Verify Services

Ensure the following services are running:

- PostgreSQL
- Apache Kafka
- Schema Registry
- Kafka Connect
- Kafka UI

### Generate Sample Data

```bash
python faker_producer.py
```

### Run Spark Streaming Job

```bash
spark-submit streaming_job.py
```

### Connect Power BI

Connect Power BI to the sink PostgreSQL database and create dashboards using the processed tables.

---

## 🎯 Learning Outcomes

This project demonstrates:

- Change Data Capture (CDC)
- Event-Driven Architecture
- Apache Kafka Fundamentals
- Schema Evolution
- Stream Processing
- Real-Time ETL Pipelines
- Docker-Based Infrastructure
- Data Visualization

---

## 🔮 Future Enhancements

- Deploy on AWS/GCP/Azure
- Add Apache Airflow orchestration
- Implement Data Quality checks
- Add monitoring with Prometheus and Grafana
- Store data in a Data Lake
- CI/CD pipeline integration
- Real-time alerting system

---

## 📈 Skills Demonstrated

- Data Engineering
- Kafka Ecosystem
- CDC Implementation
- Spark Structured Streaming
- PostgreSQL
- Docker
- Data Modeling
- Business Intelligence
- Real-Time Analytics

---

## 👨‍💻 Author

**Tejeswar Mangala**

Aspiring Data Engineer | Kafka Enthusiast | Real-Time Data Processing Learner

- LinkedIn: https://www.linkedin.com/in/tejeswar-mangala-06a905195/
- GitHub: https://github.com/Teja798
