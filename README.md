# 🌦️ Saudi Weather Data Pipeline — Airflow, Docker & PostgreSQL

An end-to-end data engineering project that builds a fully automated ETL pipeline to collect weather data for major Saudi cities using the OpenWeather API, process it with Apache Airflow, store it in PostgreSQL, and visualize the results.

---

## 🛠️ Tech Stack

- Apache Airflow — Workflow orchestration  
- PostgreSQL — Data storage  
- Docker & Docker Compose — Containerized environment  
- Python — Data extraction & transformation  
- OpenWeather API — Data source  
- pgAdmin — Database management  

---

## 🔎 Project Overview

This pipeline automatically:

- Fetches real-time weather data (temperature, humidity, description)
- Covers multiple Saudi cities (Riyadh, Jeddah, Mecca, etc.)
- Transforms and cleans the data
- Loads the data into PostgreSQL
- Runs automatically using Airflow DAG
- Enables data visualization

---

## 🧱 Architecture Overview

ETL Flow:
OpenWeather API → Airflow (ETL) → PostgreSQL → Visualization


---

## 📊 Visualization

The processed data can be visualized to show:

- Temperature trends  
- Humidity levels  
- Weather conditions per city  

## ✨ Project Visualization (Metabase Dashboard)
The final output is visualized in a Metabase dashboard 

<p align="center">
  <img src="images/image.png" width="800"/>
</p>

---
## 🧪 Setup Instructions
1. Clone the repository
git clone https://github.com/AymanAl-Rashidi/weather-data-pipeline.git
cd weather-data-pipeline

2. Create your .env file
cp .env.example .env
Then open .env and update the passwords of your choice and replace with your API key.

3. Sign in/Create account on open weather website and copy your API key. You can get your API key from here.

Start the services
docker compose up --build
Access the tools
Airflow: http://localhost:8080
pgAdmin: http://localhost:5050
Metabase: http://localhost:3000