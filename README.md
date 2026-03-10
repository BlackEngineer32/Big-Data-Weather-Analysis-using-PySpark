# 🌦 Big Data Weather Analysis using PySpark

This project performs **large-scale weather data analysis using Apache Spark (PySpark)** on the **NCEI Global Surface Summary of the Day dataset**.

The goal is to process and analyze **10 years of historical weather data (2015–2024)** for two locations:

* **Cincinnati Weather Station**
* **Florida Weather Station**

Using **PySpark and Jupyter Notebook**, the project demonstrates **big data processing, distributed analytics, and weather data insights extraction**.

---

# 📊 Dataset Information

| Attribute            | Description                            |
| -------------------- | -------------------------------------- |
| Dataset Source       | NCEI Global Surface Summary of the Day |
| Years Covered        | 2015 – 2024                            |
| Locations            | Cincinnati, Florida                    |
| File Format          | CSV                                    |
| Processing Framework | Apache Spark (PySpark)                 |

Each dataset contains **daily weather observations**, including:

* Temperature
* Precipitation
* Wind Speed
* Wind Gust
* Extreme Weather Indicators
* Weather Station Metadata

---

# 🏗 Project Architecture

The data processing pipeline follows a **Big Data analytics workflow**:

```
Raw Weather Data (CSV Files)
        │
        ▼
Data Ingestion using PySpark
        │
        ▼
Data Cleaning & Missing Value Handling
        │
        ▼
Data Transformation
        │
        ▼
Weather Data Analytics
        │
        ▼
Statistical Analysis & Insights
        │
        ▼
Prediction & Visualization
```

---

# ⚙️ Technology Stack

| Technology             | Purpose                      |
| ---------------------- | ---------------------------- |
| Python                 | Programming language         |
| Apache Spark (PySpark) | Distributed data processing  |
| Jupyter Notebook       | Interactive analysis         |
| Anaconda               | Environment management       |
| Pandas                 | Additional data manipulation |
| Matplotlib             | Data visualization           |

---

# 🛠 Environment Setup

### 1️⃣ Install Anaconda

Download and install Anaconda:

[https://www.anaconda.com/products/distribution](https://www.anaconda.com/products/distribution)

---

### 2️⃣ Install Apache Spark

Download Spark:

[https://spark.apache.org/downloads](https://spark.apache.org/downloads)

Recommended version:

```
Apache Spark 3.5.3
```

---

### 3️⃣ Install PySpark

```bash
pip install pyspark
```

---

### 4️⃣ Launch Jupyter Notebook

```bash
jupyter notebook
```

---

# 📁 Dataset Structure

Weather datasets are organized by **year and station ID**:

```
weather-data/
│
├── 2015/
│   ├── 72429793812.csv
│   └── 99495199999.csv
│
├── 2016/
├── 2017/
├── ...
└── 2024/
```

Station IDs:

| Station    | Code        |
| ---------- | ----------- |
| Cincinnati | 72429793812 |
| Florida    | 99495199999 |

---

# 📊 Data Analysis Tasks

The project performs the following **10 analytical tasks** using PySpark.

---

# 1️⃣ Environment Setup Verification

Verify the installation of:

* Anaconda
* PySpark
* Jupyter Notebook

Screenshots are provided to confirm the environment setup.

---

# 2️⃣ Data Loading & Record Verification

All **20 CSV datasets** are loaded using PySpark.

Tasks performed:

* Read CSV files
* Validate schema
* Count records in each dataset

---

# 3️⃣ Hottest Day Analysis

Identify the **hottest day for each year** based on the **maximum temperature (MAX)**.

Output fields include:

* Station Code
* Station Name
* Date
* Maximum Temperature

---

# 4️⃣ Coldest Day in March

Find the **lowest temperature recorded in March** across all years.

Returned attributes:

* Station Code
* Station Name
* Date
* Minimum Temperature

---

# 5️⃣ Annual Precipitation Comparison

Analyze yearly precipitation data to determine:

* Which year had the **highest precipitation in Cincinnati**
* Which year had the **highest precipitation in Florida**

Output:

* Station Code
* Station Name
* Year
* Mean Precipitation

---

# 6️⃣ Missing Value Analysis

Calculate the **percentage of missing values** in the **Wind Gust (GUST)** column for:

* Cincinnati (2024)
* Florida (2024)

This helps evaluate **data quality and reliability**.

---

# 7️⃣ Temperature Statistics (2020)

For **Cincinnati in 2020**, calculate monthly statistics:

* Mean Temperature
* Median Temperature
* Mode Temperature
* Standard Deviation

This provides insights into **seasonal weather patterns**.

---

# 8️⃣ Lowest Wind Chill Days (2017)

Wind Chill is calculated for days where:

```
Temperature < 50°F
Wind Speed > 3 mph
```

The project identifies the **10 days with the lowest wind chill values in 2017**.

---

# 9️⃣ Extreme Weather Event Analysis

Using the **FRSHTT column**, the project counts occurrences of:

* Fog
* Rain
* Snow
* Hail
* Thunder
* Tornado

This helps analyze **extreme weather patterns in Florida**.

---

# 🔟 Temperature Prediction (Nov–Dec 2024)

Using **historical data from previous two years**, the project predicts:

* Maximum temperature for **November 2024**
* Maximum temperature for **December 2024**

The prediction approach includes:

* Historical trend analysis
* Time-series pattern comparison

Potential improvements include:

* ARIMA models
* Machine Learning forecasting
* Deep learning models (LSTM)

---

# 📂 Project Structure

```
big-data-weather-analysis/
│
├── data/
│   └── weather datasets
│
├── notebooks/
│   └── My_Spark.ipynb
│
├── results/
│   └── My_Results.txt
│
└── README.md
```

---

# 📑 Submission Files

The project includes the following files:

### 📄 Results File

Contains final outputs of the analysis.

```
My_Results.txt
```

---

### 📘 Spark Notebook

Contains the full **PySpark code and analysis workflow**.

```
My_Spark.ipynb
```

---

# 🚀 Key Skills Demonstrated

This project showcases **Data Engineering and Big Data skills**, including:

* Distributed data processing with **Apache Spark**
* Large dataset handling
* Data cleaning and transformation
* Weather data analytics
* Statistical analysis
* Time-series data exploration
* PySpark DataFrame operations