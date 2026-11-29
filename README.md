# Supply Chain & Logistics Network Analytics

## End-to-End Business & Operations Analytics Case Study

An end-to-end **Supply Chain & Logistics Analytics** project focused on evaluating the operational efficiency, warehouse capacity utilization, and total logistics costs of a global microchip supply network.

The analysis combines **Python, SQL, relational data modeling, and Power BI** to audit data quality, validate business rules, calculate end-to-end fulfillment costs (warehousing + freight), and identify network optimization opportunities.

The project follows a business-oriented analytics workflow:

* Assess data quality, schema integrity, and business exceptions across 7 relational tables before analysis.
* Validate operational constraints including Vendor Managed Inventory (VMI) rules, plant-to-port connections, and product-plant compatibility.
* Model relational data and calculate true logistics costs (`Warehouse Cost + Freight Cost`) using tiered weight rate structures in SQL.
* Analyze warehouse daily capacity utilization to detect operational bottlenecks and single-point-of-failure risks.
* Evaluate carrier performance, service levels (`DTP`, `DTD`, `CRF`), transit times (`TPT`), and on-time delivery metrics.
* Translate analytical findings into actionable cost-reduction and load-balancing recommendations.
* Communicate key results through an interactive Power BI dashboard.

---

### Business Context & Dataset

Based on real-world operational data from a global semiconductor manufacturer (Brunel University of London dataset), the network encompasses:
* **9,215 historical orders** flowing from plants to origin ports and a unified destination port (`PORT09`).
* **19 warehouses/plants** with distinct daily order capacities and unit handling costs.
* **11 origin ports** and **9 freight carriers** operating under Air and Ground modalities.
* **Complex business rules:** Tiered weight pricing (`minimum cost` vs. `rate per kg`), VMI customer-plant exclusivity, and customer-managed freight (`CRF` / discontinued carrier `V44_3`).

---

### Tools & Skills

* **Python:** Pandas, NumPy (Data auditing, type standardization, deduplication, business rule validation)
* **SQL:** Relational modeling, CTEs, Window Functions (`ROW_NUMBER`), tiered freight cost calculation, capacity utilization analysis
* **Power BI:** Star-schema data modeling, DAX KPIs, executive & operational performance visualization
* **Analytics:** Supply Chain Analytics, Logistics Cost Optimization, Capacity Planning, Data Quality Auditing, Operations Research

---

### Project Structure

```text
supply-chain-logistics-optimization/
├── data/
│   ├── Supply_chain_logistics_problem.xlsx   # Raw multi-sheet dataset
│   └── data_clean/                           # Cleaned & validated CSV tables
├── notebooks/
│   ├── 01_Data_Audit.ipynb                   # Exploratory data quality & anomaly audit
│   └── 02_Data_Cleaning.ipynb                # Standardization & business rule flags
├── sql/
│   └── 03_Logistics_Analysis.sql             # Cost modeling & capacity utilization views
├── powerbi/
│   └── Supply_Chain_Dashboard.pbix           # Interactive executive dashboard
└── README.md
```

---

### Key Analytical Highlights

1. **Data Quality & Business Rule Governance:** Identified and resolved duplicate rate entries, standardized keys across 7 tables, and properly isolated 854 `CRF` orders (carrier `V44_3`) where freight is managed directly by the customer so cost-per-order KPIs remain unbiased.
2. **Network Concentration & Bottlenecks:** Uncovered a severe workload imbalance where `PLANT03` processes over **92%** of total order volume while 12 available warehouses remain unused, creating daily capacity saturation risks.
3. **End-to-End Cost Visibility:** Built SQL logic to dynamically match order weights against carrier rate brackets (`MAX(minimum_cost, weight * rate)`) and combine them with plant unit processing costs, enabling direct cost-per-kg and carrier efficiency comparisons.

---

### Dashboard Preview

*(Add screenshots of your Power BI dashboard pages here once exported)*