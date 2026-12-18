# Business Insights & Executive Recommendations

All figures below are reconciled against `pharma-data.csv` (`254,082` rows, `Jan 2017 – Dec 2020`, `0` missing values).

---

## 1. Executive Reconciliation Baseline

* **Net Sales:** `$11,798,987,642.20` (`$11.80B`)
* **Gross Positive Sales:** `$11,945,467,189.20` (`$11.95B`)
* **Returns / Credit Notes:** `-$146,479,547.00` across `2,633` rows (`1.23%` of Gross Sales)
* **Net Quantity:** `28,678,778.80` units (`28.68M`)
* **Weighted Average Selling Price (ASP):** `$411.42` (`Price` range `$22–$794`, strictly 1:1 per product)

---

## 2. Confirmed Findings

### A. Growth Volatility Is Driven by Poland's 2018-Only Presence

| Year | Net Sales | YoY Growth | Return Rate % | Key Driver |
| --- | --- | --- | --- | --- |
| **2017** | `$2.70B` | — | `0.61%` | Germany only |
| **2018** | `$3.51B` | **+29.81%** | `1.09%` | Germany (`$2.83B`, `+4.6%`) + **Poland (`$680.88M`)** |
| **2019** | `$2.93B` | **-16.42%** | `1.09%` | Poland drops to `$0`; Germany still grows `+3.7%` |
| **2020** | `$2.66B` | **-9.26%** | **2.17%** | Germany contraction + return surge (`-$58.88M`) |

* **Takeaway:** Core German operations grew steadily through 2019 (`$2.70B → $2.83B → $2.93B`). The apparent 2018 boom and 2019 crash are artifacts of Poland appearing exclusively in 2018.

### B. High Distributor Concentration Risk

* **5 of 29 distributors (17.2%)** generate **83.0%** of total Net Sales:
  * `Gerlach LLC`: `29.68%`
  * `Koss`: `26.17%`
  * `Erdman`: `12.90%`
  * `Kozey-Emmerich`: `10.45%`
  * `Romaguera-Fay`: `3.77%`
* By contrast, product (`Top 10 = 9.4%`) and customer (`Top 10 = 4.5%`) portfolios are well diversified.

### C. Accelerating Return Rate Leakage

* Overall Return Rate more than tripled from **`0.61%` (2017)** to **`2.17%` (2020)**.
* **`Koss`** alone accounts for over half of all returns (`-$76.52M` | `2.42%` return rate), warranting an immediate quality and fulfillment audit.

### D. Clear Demand Seasonality

* **Peak Months:** August (`$1.19B`, `Seasonal Index = 1.21`), March (`1.13`), November (`1.13`), June (`1.08`).
* **Trough Months:** January (`$674.19M`, `0.69`), April (`0.81`), May (`0.88`).

### E. Quantity-Weighted Center of Gravity (CoG)

* **All Markets:** `(50.8581, 9.7988)` — near **Bad Hersfeld**, Germany (`28.68M` units)
* **Germany Hub:** `(50.7989, 9.2268)` — central **Hesse** (`27.00M` units)
* **Poland Hub:** `(51.8123, 19.0233)` — near **Łódź** (`1.67M` units)

---

## 3. Prioritized Recommendations

1. **Audit `Koss` Returns:** Investigate root causes of the `2.42%` return rate (`-$76.52M`)—cold-chain compliance, expiry windows, or order-entry errors.
2. **Verify Poland 2018 Data Gap:** Confirm with Finance/ERP whether Poland was a 1-year commercial pilot or an incomplete data extract before planning expansion.
3. **De-Risk Distributor Concentration:** Introduce tiered volume rebates for mid-tier German distributors to reduce reliance on `Gerlach LLC` and `Koss`.
4. **Align Inventory to Seasonal Peaks:** Pre-position stock in **Hesse `(50.80, 9.23)`** 4–6 weeks ahead of **March (`1.13`)** and **August (`1.21`)** demand spikes.