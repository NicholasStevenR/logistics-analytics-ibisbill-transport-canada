# Ibisbill Transport Canada -- Project 2 Analytics Writeup

**Analyst:** Nicholas Steven | nicholassteven@dal.ca | (782) 882-4111 | github.com/nicholasstevenr
**Project:** Incoterms & Modal Split Analysis -- CIF-Dominant Seller-Managed Ocean Lanes | **Script:** `ibisbill_project2_analytics.py`

---

## Overview

Reproducible Python analytics pipeline examining an incoterms portfolio dominated by CIF (Cost, Insurance & Freight) at 38% -- the highest CIF share in this batch -- reflecting trade lanes where overseas suppliers retain ocean freight and marine insurance responsibility, and FCA share growing from 10.5% to 19.0% over 8 quarters.

## Methodology

- **Language & Libraries:** Python 3, NumPy (seeded RNG `1527`), Matplotlib (Agg backend)
- **Reproducibility:** Seed `1527` guarantees identical output on every run
- **Output dimensions:** 11.5 x 4 inches at 150 DPI
- **Scope:** 24-month longitudinal dataset with realistic Canadian freight forwarding parameters

## Key Findings

CIF dominance at 38% indicates that the majority of suppliers are managing ocean freight procurement, meaning the freight forwarder's primary responsibility is import customs clearance, port-of-entry handling, and inland delivery coordination. The 8.5 percentage point FCA growth signals a gradual migration toward buyer-controlled freight, which would expand the forwarder's booking responsibilities. The modest FCA growth rate (vs. 13.9pp for Eider) suggests a more conservative client base transitioning methodically.

## Reproducibility

```bash
python ibisbill_project2_analytics.py
```
Output: `ibisbill_project2_chart.png`

## Relevance to Ibisbill Transport Canada

Demonstrates understanding of CIF's operational implications for import-side freight forwarders -- where arrival notifications, port handling, B3 customs filing, and inland carrier coordination are the primary value drivers -- and how FCA growth reshapes the forwarder's booking and export documentation role over time.

---
*Portfolio: github.com/nicholasstevenr*
