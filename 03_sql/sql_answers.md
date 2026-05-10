# SQL Answers

---
## Q1

### Query
```sql
SELECT
    status,
    COUNT(*) AS transaction_count,
    ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER (), 2) AS pct_of_total
FROM cleaned_transactions
GROUP BY status
ORDER BY transaction_count DESC;
```

### Result Summary
| status | transaction_count |
|---|---|
| captured | 19 |
| failed | 7 |
| chargeback | 4 |

19 of 30 transactions were successfully captured (63.3%). 7 failed and 4 were chargebacks.

---

## Q2

### Query
```sql
SELECT
    merchant_id, merchant_name,
    ROUND(SUM(amount_usd), 2) AS captured_gmv
FROM cleaned_transactions
WHERE status = 'captured'
GROUP BY merchant_id, merchant_name
ORDER BY captured_gmv DESC;
```

### Result Summary
| merchant_id | merchant_name | captured_gmv |
|---|---|---|
| M002 | Beta Stores | 33,141.50 |
| M001 | Alpha Mart | 29,928.50 |
| M004 | Delta Travels | 10,300.00 |
| M003 | City Pharma | 8,640.00 |

Total captured GMV across all merchants: $81,910.00

---

## Q3

### Query
```sql
SELECT
    merchant_id, merchant_name,
    COUNT(*) AS captured_txn_count,
    ROUND(SUM(amount_usd), 2) AS captured_gmv
FROM cleaned_transactions
WHERE status = 'captured'
GROUP BY merchant_id, merchant_name
ORDER BY captured_gmv DESC
LIMIT 10;
```

### Result Summary
Top merchant by captured GMV is **Beta Stores** with $33,141.50 across 7 captured transactions, followed by **Alpha Mart** with $29,928.50 across 8 transactions. The dataset contains only 5 merchants, so all appear in the top 10.

---

## Q4

### Query
```sql
SELECT
    transaction_date,
    COUNT(*) AS total_transactions,
    SUM(CASE WHEN status = 'captured' THEN 1 ELSE 0 END) AS successful_transactions,
    ROUND(SUM(amount_usd), 2) AS total_gmv
FROM cleaned_transactions
GROUP BY transaction_date
ORDER BY transaction_date;
```

### Result Summary
| Date | Total Txns | Successful | Total GMV |
|---|---|---|---|
| 2026-03-01 | 5 | 5 | 26,382.00 |
| 2026-03-02 | 6 | 3 | 24,860.50 |
| 2026-03-03 | 5 | 4 | 18,137.00 |
| 2026-03-04 | 5 | 4 | 16,304.00 |
| 2026-03-05 | 6 | 1 | 19,331.50 |
| 2026-03-06 | 3 | 2 | 10,606.00 |

2026-03-01 had 100% success rate. 2026-03-05 had the worst day with only 1 out of 6 transactions captured (user U008 had 4 failures/chargebacks on this date alone).

---

## Q5

### Query
```sql
SELECT
    merchant_id, merchant_name,
    COUNT(*) AS total_transactions,
    SUM(CASE WHEN status = 'chargeback' THEN 1 ELSE 0 END) AS chargeback_count,
    ROUND(SUM(CASE WHEN status='chargeback' THEN 1 ELSE 0 END)*100.0/COUNT(*), 2) AS chargeback_ratio_pct
FROM cleaned_transactions
GROUP BY merchant_id, merchant_name
HAVING chargeback_ratio_pct > 1
ORDER BY chargeback_ratio_pct DESC;
```

### Result Summary
| merchant_name | chargeback_ratio_pct |
|---|---|
| Eco Home | 50.00% |
| Delta Travels | 25.00% |
| Alpha Mart | 9.09% |
| Beta Stores | 9.09% |

All 5 merchants exceeded the 1% chargeback threshold. **Eco Home** (50%) and **Delta Travels** (25%) are critical risk merchants requiring immediate review. Note: City Pharma had 0 chargebacks.

---

## Q6

### Query
```sql
SELECT
    gateway_region,
    COUNT(*) AS transaction_count,
    ROUND(AVG(risk_score), 2) AS avg_risk_score
FROM cleaned_transactions
GROUP BY gateway_region
HAVING avg_risk_score > 50 AND transaction_count > 20
ORDER BY avg_risk_score DESC;
```

### Result Summary
| gateway_region | transaction_count | avg_risk_score |
|---|---|---|
| APAC | 22 | 65.27 |

Only **APAC** met both criteria (>20 transactions AND avg risk > 50). EU had avg risk 47.25 (below 50) and US had 4 transactions (below 20). APAC's avg risk score of 65.27 signals elevated portfolio risk in that region.

---

## Q7

### Query
```sql
SELECT
    user_id, transaction_date,
    COUNT(*) AS failed_or_chargeback_count
FROM cleaned_transactions
WHERE status IN ('failed', 'chargeback')
GROUP BY user_id, transaction_date
HAVING failed_or_chargeback_count >= 3
ORDER BY failed_or_chargeback_count DESC;
```

### Result Summary
| user_id | transaction_date | failed_or_chargeback_count |
|---|---|---|
| U008 | 2026-03-05 | 4 |

**User U008** had 4 failed/chargeback transactions on 2026-03-05 across multiple merchants (Beta Stores, Alpha Mart). This pattern is a strong indicator of potential fraudulent activity or payment method issues. Flagged for investigation.

---

## Q8

### Query
```sql
SELECT
    merchant_id, merchant_name,
    COUNT(*) AS chargeback_count,
    COUNT(DISTINCT user_id) AS unique_affected_users,
    ROUND(SUM(amount_usd), 2) AS total_chargeback_amount
FROM cleaned_transactions
WHERE status = 'chargeback'
GROUP BY merchant_id, merchant_name
ORDER BY chargeback_count DESC;
```

### Result Summary
| merchant_name | chargeback_count | unique_affected_users | total_chargeback_amount |
|---|---|---|---|
| Alpha Mart | 1 | 1 | 5,355.00 |
| Beta Stores | 1 | 1 | 1,725.50 |
| Eco Home | 1 | 1 | 6,588.00 |
| Delta Travels | 1 | 1 | 2,500.00 |

Each merchant with chargebacks had exactly 1 chargeback from 1 unique user. **Eco Home** has the highest chargeback amount ($6,588) despite being a small-volume merchant, indicating high-value dispute risk. Total chargeback exposure: $16,168.
