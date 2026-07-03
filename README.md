# 👥 Customer Segmentation using RFM Analysis

Segments customers from a transactional retail dataset by **Recency, Frequency, and Monetary (RFM)** value, then turns those segments into targeted marketing recommendations.

## Overview

Using ~540K line-item transactions from a UK-based online gift retailer (Dec 2010 – Dec 2011), this project:

- Cleans transactional data (removes cancellations, missing customer IDs, invalid quantities/prices)
- Calculates RFM metrics per customer
- Scores and segments customers (Champions, Loyal, At Risk, New, Churned, etc.) using a standard RFM segment map
- Analyzes behavior patterns and revenue concentration by segment
- Visualizes segments (bar charts, revenue share, recency/frequency scatter, RFM heatmap)
- Recommends specific marketing actions per segment

## Dataset

- **Source:** UCI Online Retail dataset (`customer_transactions.csv`)
- **Grain:** one row per invoice line item
- **Fields:** `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`

## Repo Contents

| File | Description |
|---|---|
| `Customer_Segmentation_RFM.ipynb` | Full analysis notebook (pandas, matplotlib, seaborn) |
| `customer_transactions.csv` | Raw transactional dataset used by the notebook |

## How to Run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Customer_Segmentation_RFM.ipynb
```

Run all cells top to bottom. Swap in a new `customer_transactions.csv` (same columns) and re-run to refresh the segmentation.

## Method

- **Recency** = days since a customer's most recent purchase
- **Frequency** = number of distinct orders (invoices)
- **Monetary** = total amount spent
- Each metric is scored 1–5 by quintile; the three scores combine into named segments (Champions, Loyal Customers, At Risk, Cant Lose Them, New Customers, Promising, Needs Attention, Churned/Hibernating)

## Key Findings

- Revenue is concentrated in a small share of customers (Champions + Loyal Customers) — the top retention priority.
- "Cant Lose Them" and "At Risk" customers carry high historical value but haven't purchased recently — highest-ROI win-back targets.
- New/Promising customers are the pipeline for future Champions — a strong second-purchase nudge matters most here.
- Churned/Hibernating customers are numerous but low historical value — worth only low-cost, automated reactivation.

## Tech Stack

`Python` · `pandas` · `matplotlib` · `seaborn` · `Jupyter`
