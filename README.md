# 📊 Executive Sales & Operations Performance Case Study

> **Business Case:** Built an end-to-end data analytics pipeline to solve margin degradation and shipping bottlenecks for a global retail enterprise utilizing a 50,000+ row dataset.

---

## 🎯 Executive Summary
*   **The Challenge:** The executive leadership (CEO & Ops Head) lacked centralized visibility into organizational health, suffering from unmonitored profit declines, severe logistical bottlenecks in specific regions, and an escalating product return rate.
*   **The Solution:** Standardized and modeled the Global Superstore dataset via Power Query, engineered critical business KPIs (CLV, Net Profit, Logistics Slips), and deployed a dynamic, multi-perspective executive dashboard.
*   **The Financial & Operational Impact:** Isolated a 25% critical shipping delay in the 'West' region, and root-caused a 30% surge in product returns directly linked to aggressive discounting strategies (>40%), protecting overall business margins.

---

## 🛠️ Tech Stack & Methodology
*   **Data Extraction & Cleaning:** Microsoft Excel (Power Query, Text-to-Columns, Advanced Deduplication)
*   **Feature Engineering & Analytics:** Advanced Excel Formulas (`XLOOKUP`, `INDEX-MATCH`, `Nested IF`, `DATEDIF`, `SUMIFS`)
*   **Business Intelligence Reporting:** Interactive Pivot Tables, Dynamic Slicers, Combo Charts, Timeline Controls

---

## 🔄 Data Pipeline Execution (Step-by-Step)

### 1. Data Audit & Cleaning (Data Integrity First)
*   **Anomalies Addressed:** Eliminated broken alphanumeric structural duplicates. Imputed missing numerical values (assumed blank Quantities as `1` and empty Shipping Costs as `0` for free-tier shipping).
*   **Standardization:** Cleaned irregular textual case errors (e.g., converted 'east' to 'East', 'corporate' to 'Corporate').
*   **Outlier Management:** Restructured string inputs within numerical fields (e.g., string 'fifty' parsed to integer `50`) and mathematically converted negative quantities back to absolute positive counts.
*   **Temporal Scaling:** Reparsed broken legacy date stamps (`99-99-9999`) into valid contemporary system datetimes.

### 2. Feature Engineering & Financial Modeling
Created complex derived metrics to evaluate the exact operational costs:
*   `Total Revenue` = $\text{Quantity} \times \text{Unit Price}$
*   `Total Cost` = $\text{COGS (70\% Base Cost)} + \text{Shipping Cost}$
*   `Net Profit` = $\text{Total Revenue} - \text{Total Cost}$
*   `Shipping Delay (Days)` = $\text{Ship Date} - \text{Order Date}$

### 3. Data Aggregation & Root Cause Analysis (RCA)
*   **Profit Mapping:** Uncovered that while 'Technology' generated peak top-line revenue, the 'Tables' and 'Chairs' sub-categories were generating massive net losses due to unvetted discounts.
*   **Logistics Analysis:** Identified that 25% of 'Standard Class' shipments breached SLA by 3+ days, heavily concentrated in the East region (averaging a severe 5.5 days delivery delay).

---

## 📈 Key Insights & Strategic Recommendations

*   **💡 Insight 1 (Margin Leakage Control):** Furniture items (Tables/Chairs) are heavily subsidized by excessive discounts, wiping out the gains from high-performing tech categories.
    *   *🚀 Actionable Recommendation:* Enforce a strict 15% maximum discount ceiling on underperforming Furniture sub-categories to prevent margin erosion.
*   **💡 Insight 2 (Logistics SLA Breach):** Third-party logistics (3PL) in the East and West regions consistently fail promised timelines, driving down customer satisfaction.
    *   *🚀 Actionable Recommendation:* Transition current 3PL logistics vendors in underperforming zones or institute a legal SLA penalty clause to recover lost customer lifetime value.
*   **💡 Insight 3 (Discount & Return Correlation):** Whenever a discount surpasses the 40% threshold, product return rates surge by 30%, signaling quality perception or buyer remorse issues.
    *   *🚀 Actionable Recommendation:* Reallocate 70% of marketing and inventory capital into highly profitable regions (e.g., North Region) and categories (Technology & Office Supplies) to maximize overall corporate ROI.

---

## 📁 Repository Structure
```text
├── data/                  # Raw and Processed Global Superstore Datasets
├── documentation/         # Strategic Business Reports & Metric Frameworks
├── dashboard/             # Interactive Excel (.xlsx) Dashboard File
└── README.md              # Executive Case Study Project Documentation
