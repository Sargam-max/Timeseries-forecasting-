# Timeseries-forecasting-
# Multi-Series Retail Demand Forecasting & Evaluation with `utilsforecast`

An exploratory time-series data preprocessing, visualization, and forecasting workflow built using Nixtla's `utilsforecast` library on daily French bakery sales data.

## 📌 Overview

This repository demonstrates how to prepare multi-series retail sales data, filter out sparse or short-history SKUs, visualize individual product demand curves, and set up an evaluation pipeline using `utilsforecast`.

## 📊 Dataset

- **Source:** [Daily Sales French Bakery]
- **Time Range:** `2021-01-02` to `2022-09-30` (637 unique dates)
- **Filtered Series:** 121 unique bakery items (`unique_id`), each having at least 28 days of historical observations (56,904 total rows)
- **Schema:**
  - `unique_id`: Product identifier (e.g., `12 MACARON`, `BANETTE`, `FRAMBOISIER`)
  - `ds`: Datestamp (`YYYY-MM-DD`)
  - `y`: Daily sales quantity

## 🛠️ Tech Stack

- **Python 3.x**
- **[`utilsforecast`](https://github.com/Nixtla/utilsforecast):** Fast time-series plotting (`plot_series`), evaluation (`evaluate`), and loss metrics (`utilsforecast.losses`)
- **`pandas` & `numpy`:** Data ingestion, filtering, and manipulation
- **`matplotlib`:** Time-series visualization backend

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/Sargam-max/](https://github.com/Sargam-max/)<your-repo-name>.git
cd <your-repo-name>
```bash
git clone [https://github.com/Sargam-max/](https://github.com/Sargam-max/)<your-repo-name>.git
cd <your-repo-name>
