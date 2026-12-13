# Ecommerce Marketing Powerbi Analysis
End-to-end Power BI &amp; DAX dashboard analyzing e-commerce marketing channel profitability, gross margins, and conversion funnels.
# E-Commerce Marketing & Conversion Performance Dashboard (Power BI & DAX)

An interactive Business Intelligence report built on **TheLook E-Commerce dataset** to analyze customer acquisition channels, revenue profitability, gross margins, and website conversion funnels.

## Key Business Insights
* **Revenue Concentration:** Out of **$2.69M in total revenue** and a **51.9% gross margin**, the **Search** channel drives roughly **70% of total sales** ($1.88M across 19,266 customers).
* **Channel Profitability:** Gross profit margins remain stable across all marketing channels (**51.7% – 51.9%**), while **Facebook** delivers the highest Average Order Value (AOV) at **$88.77**.
* **Conversion Funnel Efficiency:** Across **1.30M registered sessions** and **182K completed orders**, the overall conversion rate stands at **14.0%**, with **Email** leading slightly at **14.03%**.

## Methodology & Tools
* **Data Modeling:** Star-schema relational modeling connecting transactional (`orders`, `order_items`, `products`) and behavioral (`events`, `users`) tables.
* **DAX (Data Analysis Expressions):** Custom measures written for revenue, gross margin, conversion rate, and Average Order Value.
* **Data Visualization:** KPI cards, channel comparison matrices, and conversion bar charts designed in **Power BI Desktop**.

## Core DAX Measures

```dax
// Revenue & Profitability
Toplam Ciro = CALCULATE(SUM('order_items'[sale_price]), 'order_items'[status] = "Complete")

Toplam Maliyet = CALCULATE(SUMX('order_items', RELATED('products'[cost])), 'order_items'[status] = "Complete")

Brüt Kar = [Toplam Ciro] - [Toplam Maliyet]

Brüt Kar Marjı = DIVIDE([Brüt Kar], [Toplam Ciro], 0)

// Customer & Order Metrics
Toplam Müşteri Sayısı = CALCULATE(DISTINCTCOUNT('orders'[user_id]), 'orders'[status] = "Complete")

Ortalama Sipariş Değeri = DIVIDE([Toplam Ciro], CALCULATE(DISTINCTCOUNT('orders'[order_id]), 'orders'[status] = "Complete"), 0)

// Traffic & Conversion Funnel
Toplam Ziyaretci Sayisi = COUNT('events'[id])

Toplam Siteden Alisveris = CALCULATE(COUNT('events'[id]), 'events'[event_type] = "purchase")

Donusum Orani = DIVIDE([Toplam Siteden Alisveris], [Toplam Ziyaretci Sayisi], 0)
```

## Dashboard Report
The full 2-page visual report is available in the PDF file uploaded to this repository.
<img width="1116" height="627" alt="Ekran görüntüsü 2026-12-12 151727" src="https://github.com/user-attachments/assets/25b2c984-05c5-408c-9d19-9c4457acb4f8" />
<img width="1146" height="606" alt="Ekran görüntüsü 2026-12-12 151712" src="https://github.com/user-attachments/assets/e0931af1-ec47-4fb0-95a2-d9e8f628970d" />
