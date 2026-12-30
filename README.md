# CBRE data center back data

Data and formulas behind eight charts on CBRE's data center businesses and the U.S. construction pipeline, one file per chart. As of December 30, 2026.

| Excel tab | What it holds | Plain text | Table |
| --- | --- | --- | --- |
| 1 2027 bridge | Critical infrastructure revenue, 2026E to the 2027 target | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/chart_1_2027_bridge.tsv) | [View](chart_1_2027_bridge.tsv) |
| 2 CIS quarterly | Quarterly and annual critical infrastructure revenue | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/chart_2_cis_quarterly.tsv) | [View](chart_2_cis_quarterly.tsv) |
| 3 Infrastructure path | Infrastructure revenue, 2022 to 2030 | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/chart_3_infrastructure_path.tsv) | [View](chart_3_infrastructure_path.tsv) |
| 4 Peer scale | Data center revenue at CBRE, JLL, NMRK and CWK | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/chart_4_peer_scale.tsv) | [View](chart_4_peer_scale.tsv) |
| 5 Supply additions | Global supply, demand and annual additions | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/chart_5_supply_additions.tsv) | [View](chart_5_supply_additions.tsv) |
| 6 Stage exposure | CBRE businesses by project stage | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/chart_6_stage_exposure.tsv) | [View](chart_6_stage_exposure.tsv) |
| 7 Pipeline by stage | U.S. capacity by build stage | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/chart_7_pipeline_by_stage.tsv) | [View](chart_7_pipeline_by_stage.tsv) |
| 8 AI site capacity | Capacity at 80 U.S. AI sites | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/chart_8_ai_site_capacity.tsv) | [View](chart_8_ai_site_capacity.tsv) |
| EPS and land | EPS sensitivity and 2025 land profit | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/eps_and_land.tsv) | [View](eps_and_land.tsv) |
| Construction activity | U.S. starts and source comparison | [Copy](https://raw.githubusercontent.com/Samsquamch67/data-workflow/main/construction_activity.tsv) | [View](construction_activity.tsv) |

## Copy a chart's data into Excel

1. Click **Copy** beside the chart. It opens as plain text.
2. Select all, then copy.
3. In Excel, add a blank sheet, click cell **A1** and paste.
4. Repeat on a new sheet for each chart.

The formulas only work if the paste starts in A1. Each file is self-contained, so sheet names and order don't matter.

If everything lands in column A, select column A and use **Data > Text to Columns > Delimited > Tab**.

Or download [`CBRE_data_center_chart_data.xlsx`](CBRE_data_center_chart_data.xlsx), which has every tab with formatting. Blue is a typed input, black is a formula, and yellow is an estimate.

## Reading the data

- Every row has a source. "Our estimate" marks assumptions, "Our scoring" marks judgment, and "Calculation" marks formulas.
- Because each table stands alone, some inputs repeat. If you change one, change it everywhere it appears. For example, the Q3 2026 CIS revenue figure is in both chart 1 and chart 2.
- Pasting carries no number formats. A share such as 0.441 is 44.1%.
- CIS means critical infrastructure services.

## Credits

Site-level data is from Epoch AI, "AI data centers", https://epoch.ai/data/ai-data-centers, used under CC BY 4.0. Year-end totals and build times are our calculations from it. Other figures are cited to their sources in each table.

Estimates are for information only and are not investment advice.
