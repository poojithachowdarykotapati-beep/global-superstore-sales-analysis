# Global Superstore — Sales Performance & Statistical Analysis

Excel data analytics project analyzing **51,290 order line items** (`2012–2015`) from the **Global Superstore** dataset.

## Project File

- [`Global_Superstore_Working.xlsx`](./Global_Superstore_Working.xlsx) — Complete Excel workbook containing the interactive Pivot Table Dashboard, Pivot Tables, Descriptive Statistics, Data Types schema, and raw datasets (`Orders`, `Returns`, `People`).

---

## Workbook Structure

| Sheet | Contents |
|---|---|
| **`Dashboard`** | Executive KPI cards, linked Category & Yearly Sales summary tables, Sales descriptive stats card, 3 charts (Pie, Line, Clustered Column PivotChart), and interactive Slicers (`Segment`, `Market`). |
| **`Pivot Tables`** | Native Excel PivotTables: `PivotSalesByCategory`, `PivotYearlySalesTrends`, and `PivotYearlyByCategory`. |
| **`Descriptive Statistics`** | Live Excel formulas (`COUNT`, `SUM`, `AVERAGE`, `MEDIAN`, `MODE.SNGL`, `VAR.S`, `VAR.P`, `STDEV.S`, `MIN`, `MAX`, `Range`) for `Sales`, `Quantity`, `Discount`, `Profit`, and `Shipping Cost`. |
| **`Data Types`** | Data dictionary for all 24 columns in `Orders`, including analytics data types, measurement scales, Excel formats, and live missing-value counts (`COUNTBLANK`). |
| **`Orders`** | Clean transactional dataset (`51,290` rows × `24` columns, `A1:X51291`). |
| **`Returns`** | Returned orders reference table (`1,079` records). |
| **`People`** | Regional sales managers (`24` regions). |

---

## Key Findings

### 1. Executive KPIs
- **Total Revenue:** `$12,642,501.91`
- **Total Profit:** `$1,467,457.29` (`11.6%` profit margin)
- **Total Units Sold:** `178,312`
- **Total Order Lines:** `51,290`
- **Mean Sales per Order Line:** `$246.49`

### 2. Sales by Category
| Category | Total Sales | Total Profit | Revenue Share |
|---|---:|---:|---:|
| **Technology** | `$4,744,557.50` | `$663,778.73` | `37.5%` |
| **Furniture** | `$4,110,451.90` | `$285,082.73` | `32.5%` |
| **Office Supplies** | `$3,787,492.51` | `$518,595.83` | `30.0%` |
| **Grand Total** | **`$12,642,501.91`** | **`$1,467,457.29`** | **`100.0%`** |

### 3. Yearly Sales Trends (`2012–2015`)
| Year | Total Sales | Total Profit | Order Lines | YoY Revenue Growth |
|---|---:|---:|---:|---:|
| **2012** | `$2,259,450.90` | `$248,940.81` | `8,998` | — |
| **2013** | `$2,677,438.69` | `$307,415.28` | `10,962` | `+18.5%` |
| **2014** | `$3,405,746.45` | `$406,935.23` | `13,799` | `+27.2%` |
| **2015** | `$4,299,865.87` | `$504,165.97` | `17,531` | `+26.3%` |
| **Grand Total** | **`$12,642,501.91`** | **`$1,467,457.29`** | **`51,290`** | — |

### 4. Descriptive Statistics (`Sales`)
- **Mean:** `$246.49`
- **Median:** `$85.05`
- **Mode:** `$12.96`
- **Variance (Sample, $s^2$):** `237,719.98`
- **Variance (Population, $\sigma^2$):** `237,715.35`
- **Standard Deviation ($s$):** `$487.57`
- **Min / Max:** `$0.44` / `$22,638.48`
