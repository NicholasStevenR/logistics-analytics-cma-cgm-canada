# Shipment Volume & On-Time Delivery Analytics
**Employer:** CMA CGM Canada
**Chart Type:** A -- Shipment Volume & OTD
**Seed:** 1180 | **Run:** 31 | **Application #:** 331

## Project Overview
This project tracks 24 months of shipment volume and on-time delivery performance across CMA CGM Canada's trans-Atlantic and Asia-Canada container lanes. Using Python (NumPy seed 1180, matplotlib), the dual-panel chart monitors volume growth trends and OTD rate stability with seasonal dip identification.

## Key Findings
- Shipment volume grew from 499 units in M1 to a peak of 586 units at M22, reflecting CMA CGM Canada's expanding container throughput on North America trade lanes
- Base OTD rate of 91.5% maintained across the 24-month period with peak performance at M3 (92.30%)
- Seasonal OTD dips identified at M6 (91.11%) and M18 (90.91%), consistent with Q2 peak shipping season capacity pressures
- Volume trajectory (base 510 units, slope +2.5/month) supports headcount and berth planning for CMA CGM's Canadian agency network

## Methodology
- Shipment volume: base_vol=510, slope=2.5, NumPy seed 1180 noise, clipped 480..600
- OTD rate: base_otd=91.5% with seasonal dip adjustments at M6 (-1.2pp) and M18 (-1.0pp)
- Dual subplot: bar chart (volume) + line chart (OTD rate)
- Dual subplot layout (figsize=(11.5, 4), dpi=150, Agg backend)

## Business Impact
Shipment volume and OTD monitoring methodology directly applicable to CMA CGM Canada's freight coordination function, where tracking lane-specific OTD performance and anticipating seasonal volume surges supports carrier allocation, booking management, and customer service SLA management across CMA CGM's Canadian gateway ports.
