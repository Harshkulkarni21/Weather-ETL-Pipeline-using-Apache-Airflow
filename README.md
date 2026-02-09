Overview
========

Welcome to Astronomer! This project was generated after you ran 'astro dev init' using the Astronomer CLI. This readme describes the contents of the project, as well as how to run Apache Airflow on your local machine.

Project Contents
================

Your Astro project contains the following files and folders:

- dags: This folder contains the Python files for your Airflow DAGs. By default, this directory includes one example DAG:
    - `example_astronauts`: This DAG shows a simple ETL pipeline example that queries the list of astronauts currently in space from the Open Notify API and prints a statement for each astronaut. The DAG uses the TaskFlow API to define tasks in Python, and dynamic task mapping to dynamically print a statement for each astronaut. For more on how this DAG works, see our [Getting started tutorial](https://www.astronomer.io/docs/learn/get-started-with-airflow).
- Dockerfile: This file contains a versioned Astro Runtime Docker image that provides a differentiated Airflow experience. If you want to execute other commands or overrides at runtime, specify them here.
- include: This folder contains any additional files that you want to include as part of your project. It is empty by default.
- packages.txt: Install OS-level packages needed for your project by adding them to this file. It is empty by default.
- requirements.txt: Install Python packages needed for your project by adding them to this file. It is empty by default.
- plugins: Add custom or community plugins for your project to this file. It is empty by default.
- airflow_settings.yaml: Use this local-only file to specify Airflow Connections, Variables, and Pools instead of entering them in the Airflow UI as you develop DAGs in this project.

Deploy Your Project Locally
===========================

Start Airflow on your local machine by running 'astro dev start'.

This command will spin up five Docker containers on your machine, each for a different Airflow component:

- Postgres: Airflow's Metadata Database
- Scheduler: The Airflow component responsible for monitoring and triggering tasks
- DAG Processor: The Airflow component responsible for parsing DAGs
- API Server: The Airflow component responsible for serving the Airflow UI and API
- Triggerer: The Airflow component responsible for triggering deferred tasks

When all five containers are ready the command will open the browser to the Airflow UI at http://localhost:8080/. You should also be able to access your Postgres Database at 'localhost:5432/postgres' with username 'postgres' and password 'postgres'.

Note: If you already have either of the above ports allocated, you can either [stop your existing Docker containers or change the port](https://www.astronomer.io/docs/astro/cli/troubleshoot-locally#ports-are-not-available-for-my-local-airflow-webserver).

Deploy Your Project to Astronomer
=================================

If you have an Astronomer account, pushing code to a Deployment on Astronomer is simple. For deploying instructions, refer to Astronomer documentation: https://www.astronomer.io/docs/astro/deploy-code/

Contact
=======

The Astronomer CLI is maintained with love by the Astronomer team. To report a bug or suggest a change, reach out to our support.


# Weather ETL Pipeline using Apache Airflow

## 📌 Project Overview

This project implements an **end-to-end ETL (Extract, Transform, Load) weather data pipeline** using **Apache Airflow**. The pipeline fetches real-time weather data from the **Open-Meteo API**, processes it, and stores the transformed data into a **PostgreSQL** database.

The DAG is scheduled to run **daily** and is designed using Airflow’s **TaskFlow API**, making the pipeline modular, readable, and production-ready.

---

## 🏗️ Architecture Overview

**Data Flow:**

1. **Extract** – Fetch current weather data for a given latitude and longitude using an HTTP API.
2. **Transform** – Clean and structure the raw API response into analytics-ready format.
3. **Load** – Persist the transformed data into a PostgreSQL table.

```
Open-Meteo API  →  Airflow (ETL DAG)  →  PostgreSQL
```

---

## 🧰 Tech Stack

* **Apache Airflow** – Workflow orchestration
* **Python** – Core programming language
* **Open-Meteo API** – Weather data source
* **PostgreSQL** – Data storage
* **Airflow Hooks** – HTTPHook & PostgresHook

---

## 📂 Project Structure

```
weather-etl-pipeline/
│
├── dags/
│   └── weather_etl_pipeline.py
│
├── README.md
└── requirements.txt
```

---

## ⚙️ Prerequisites

Before running this project, ensure you have:

* Apache Airflow installed and running
* PostgreSQL database available
* Python 3.8+
* Airflow Connections configured (see below)

---

## 🔑 Airflow Connections Setup

### 1️⃣ Open-Meteo API Connection

Create an Airflow **HTTP connection**:

* **Conn ID:** `open_metro_api`
* **Conn Type:** HTTP
* **Host:** `https://api.open-meteo.com`

No authentication is required.

---

### 2️⃣ PostgreSQL Connection

Create an Airflow **Postgres connection**:

* **Conn ID:** `postgres_default`
* **Conn Type:** Postgres
* **Host:** `localhost` (or your DB host)
* **Schema:** database_name
* **Login:** username
* **Password:** password
* **Port:** 5432

---

## 🧠 DAG Configuration

* **DAG ID:** `weather_etl_pipeline`
* **Schedule:** `@daily`
* **Catchup:** Disabled
* **Start Date:** 1 day before current UTC time

---

## 🔄 ETL Pipeline Breakdown

### 🟢 Extract Task – `extract_weather_data`

* Uses `HttpHook` to call the Open-Meteo API
* Fetches **current weather data** for a fixed latitude and longitude (London)
* Returns JSON response to downstream tasks

API Endpoint Used:

```
/v1/forecast?latitude=51.5074&longitude=-0.1278&current_weather=true
```

---

### 🟡 Transform Task – `transform_weather_data`

* Extracts relevant fields from the API response
* Selects only business-relevant attributes:

  * Temperature
  * Wind speed
  * Wind direction
  * Weather code
* Returns a clean Python dictionary

---

### 🔵 Load Task – `load_weather_data`

* Uses `PostgresHook` to connect to PostgreSQL
* Creates table if it does not exist
* Inserts transformed weather records

Table Schema:

```sql
weather_data (
    latitude FLOAT,
    longitude FLOAT,
    temperature FLOAT,
    windspeed FLOAT,
    winddirection FLOAT,
    weathercode INT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

---

## ▶️ How to Run the Project

1. Start Airflow services:

   ```bash
   airflow standalone
   ```

2. Copy the DAG file into your Airflow `dags/` directory

3. Configure Airflow connections (`open_metro_api`, `postgres_default`)

4. Enable the DAG from the Airflow UI

5. Trigger the DAG manually or wait for the scheduled run

---

## ✅ Expected Output

* A PostgreSQL table named `weather_data`
* A new row inserted daily with the latest weather data
* Fully automated ETL workflow

---

## 🚀 Future Enhancements

* Parameterize latitude & longitude
* Add historical weather ingestion
* Implement data quality checks
* Store data in cloud warehouses (Snowflake / BigQuery)
* Add alerting and monitoring

---

## 👤 Author

**Harsh Kulkarni**
ETL / Data Engineering Project

---
