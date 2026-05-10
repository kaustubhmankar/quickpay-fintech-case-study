# Spreadsheet Answers

## Cleaning Steps

1. **Loaded raw data** from `transactions_raw.csv` (30 rows, 10 columns).
2. **Removed duplicates** — checked by `transaction_id`; no exact duplicates found.
3. **Handled nulls**:
   - `risk_score`: 1 missing value filled with the column median (61.0).
   - `gateway_region`: 9 missing values filled using `default_region` from `merchant_master.csv` lookup.
4. **Stripped extra whitespace** from `merchant_name` (e.g., `"Beta  Stores"` → `"Beta Stores"`).
5. **Standardized merchant names** using title-case normalization and canonical mapping.
6. **Standardized status** values (see Standardization Rules below).
7. **Standardized risk scores** by extracting numeric values from messy formats.
8. **Standardized gateway regions** to uppercase canonical values.
9. **Converted currency amounts** to USD using `exchange_rates.csv`.
10. **Merged merchant master data** to enrich with `merchant_id`, `merchant_category`, and `account_manager`.
11. **Created business flags**: `high_value_flag` and `high_risk_flag`.

---

## Standardization Rules

### Merchant Names
All merchant names were normalized using:
- Strip leading/trailing whitespace
- Collapse multiple spaces to single space
- Apply title case
- Map to canonical names:
  - `alpha mart`, `ALPHA MART`, `Alpha  Mart` → **Alpha Mart**
  - `beta stores`, `BETA STORES`, `Beta  Stores` → **Beta Stores**
  - `city pharma`, `CITY PHARMA` → **City Pharma**
  - `eco home`, `ECO HOME` → **Eco Home**
  - `delta travels`, `DELTA TRAVELS` → **Delta Travels**

### Status Values
Raw statuses were normalized using keyword matching:
- Contains `chargeback` → **chargeback**
- Contains `failed` or `timeout` → **failed**
- Contains `captured` → **captured**

### Risk Scores
Raw formats included `score:62`, `risk-83`, plain integers, and blank values:
- Stripped all non-numeric characters using regex `[^0-9]`
- Missing values filled with column median = **61.0**

### Gateway Regions
Raw formats included lowercase (`apac`, `eu`, `us`) and mixed case:
- Converted to uppercase
- Accepted values: `APAC`, `EU`, `US`
- 9 missing values resolved using merchant master `default_region`

### Date Format
All dates confirmed in `YYYY-MM-DD` format. Applied `pd.to_datetime()` and re-formatted to `%Y-%m-%d` for consistency.

---

## Lookup and Enrichment Logic

### Currency Conversion to USD
- Joined `transactions_raw.csv` with `exchange_rates.csv` on `currency` column
- Used the first available rate per currency (rates are consistent within the date range):
  - INR → USD: rate = **0.0119**
  - EUR → USD: rate = **1.0800**
  - USD → USD: rate = **1.0000**
- Formula: `amount_usd = raw_amount × usd_rate`

### Merchant Master Enrichment
- Left join on `merchant_name` to pull:
  - `merchant_id`, `merchant_category`, `default_region`, `account_manager`
- Also used `default_region` to fill missing `gateway_region` values

### high_value_flag
```
IF gateway_region = 'APAC' AND amount_usd > 5000 → 1
IF gateway_region = 'EU'   AND amount_usd > 6000 → 1
IF gateway_region = 'US'   AND amount_usd > 7000 → 1
ELSE → 0
```

### high_risk_flag
```
IF risk_score >= 70 → 1
IF status = 'chargeback' → 1
ELSE → 0
```

---

## Final Answers

| Metric | Value |
|---|---|
| **Total raw rows** | 30 |
| **Total cleaned rows** | 30 |
| **Invalid or missing rows handled** | 10 (1 null risk_score + 9 null gateway_region — filled, not dropped) |
| **Top region by GMV** | APAC — $82,229.00 |
| **Number of high value transactions** | 7 |
| **Number of high risk transactions** | 9 |
| **Top merchant by captured GMV** | Beta Stores — $33,141.50 |

---

## Formula Samples

### Amount USD (Excel / Google Sheets)
```excel
=VLOOKUP(F2, exchange_rates!$B:$C, 2, FALSE) * D2
```
Where column F = currency, column D = raw_amount, exchange_rates sheet has currency in col B and rate in col C.

### high_value_flag
```excel
=IF(AND(L2="APAC", M2>5000), 1, IF(AND(L2="EU", M2>6000), 1, IF(AND(L2="US", M2>7000), 1, 0)))
```
Where column L = gateway_region, column M = amount_usd.

### high_risk_flag
```excel
=IF(OR(K2>=70, ISNUMBER(SEARCH("chargeback", G2))), 1, 0)
```
Where column K = risk_score, column G = status.

### Merchant Name Standardization (approximate)
```excel
=IF(ISNUMBER(SEARCH("alpha",A2)),"Alpha Mart",IF(ISNUMBER(SEARCH("beta",A2)),"Beta Stores",IF(ISNUMBER(SEARCH("city",A2)),"City Pharma",IF(ISNUMBER(SEARCH("eco",A2)),"Eco Home","Delta Travels"))))
```
