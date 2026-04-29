# Ibisbill Transport Canada -- Project 1 Analytics Writeup

**Analyst:** Nicholas Steven | nicholassteven@dal.ca | (782) 882-4111 | github.com/nicholasstevenr
**Project:** HS Classification & Duty Analysis -- Iron, Steel & Heavy Industrial Commodities | **Script:** `ibisbill_project1_analytics.py`

---

## Overview

Reproducible Python analytics pipeline examining HS classification across a heavy industrial commodity portfolio led by Ch.72 (iron and steel, 1,920 shipments) and Ch.73 (iron/steel articles, 1,400), totalling 7,793 shipments -- a commodity profile distinct from the typical electronics/machinery mix.

## Methodology

- **Language & Libraries:** Python 3, NumPy (seeded RNG `1526`), Matplotlib (Agg backend)
- **Reproducibility:** Seed `1526` guarantees identical output on every run
- **Output dimensions:** 11.5 x 4 inches at 150 DPI
- **Scope:** 24-month longitudinal dataset with realistic Canadian freight forwarding parameters

## Key Findings

Ch.72 iron and steel dominance at 1,920 shipments signals involvement in industrial supply chains serving steel service centres, construction materials importers, and heavy manufacturing. Zero-rated MFN duty on Ch.72 creates strategic duty planning opportunities, while Ch.73 (steel articles, 6.5% MFN) and Ch.84 machinery add duty liability complexity. The lower aggregate volume (7,793 vs. 8,000+ for electronics portfolios) reflects the higher per-shipment weight and value of steel products -- fewer but heavier consignments.

## Reproducibility

```bash
python ibisbill_project1_analytics.py
```
Output: `ibisbill_project1_chart.png`

## Relevance to Ibisbill Transport Canada

Demonstrates HS classification capability for industrial commodities, including knowledge of anti-dumping duty considerations on steel imports, CITT investigations, dimensional freight handling, and the origin documentation requirements under CUSMA for steel and aluminum products -- a specialized competency in Canadian import-export coordination.

---
*Portfolio: github.com/nicholasstevenr*
