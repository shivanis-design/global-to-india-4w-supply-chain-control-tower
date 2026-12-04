# Global-to-India 4-Wheeler EV & Passenger Vehicle Supply Chain Control Tower

An automated n8n Cloud supply chain control tower workflow for **Supply Chain Analytics (CIA-4)** at **CHRIST (Deemed to be University), Delhi NCR Campus** (MBA Business Analytics & AI, Batch 2025–27, Section A), submitted by **Shivani Singh (Reg. No. 25221032)** to **Dr. Durgansh Sharma** and **Prof. Dennis Jose**[cite: 2].

---

## Scope & Domain Focus

This project examines inbound supply chain risk for **4-wheeler passenger cars and 4-wheeler commercial vehicles** moving from global suppliers to Indian assembly hubs, covering[cite: 2, 3]:
* **4-Wheeler EV Battery & Power-Electronics Chain:** Imported LFP and NMC lithium-ion cells under **HSN 8507 60 00**, BMS components, and high-voltage inverters, alongside domestic cell localization under India's **ACC PLI** scheme[cite: 2].
* **4-Wheeler Conventional (ICE) & Shared Electronics Chain:** Electronic Control Units (ECUs), sensors, controllers, and powertrain/precision sub-assemblies exposed to maritime transit disruptions and fuel price volatility[cite: 2, 3].
* **Explicit Exclusions:** Two-wheelers, three-wheelers, and non-automotive retail/apparel cargo are excluded from scope[cite: 2, 3].

---

## Dataset & Baseline Risk Telemetry

The pipeline ingests `global_supply_chain_risk_2026.csv` (`nudratabbas/global-supply-chain-risk-and-logistics-2024-2026`) from Google Drive and filters records where `Product_Category` is `Automotive` or `Electronics`[cite: 2, 3].

| Metric | Value | Notes |
| :--- | :--- | :--- |
| Total Shipment Rows Audited | 5,000 | Full CSV dataset parsed from Google Drive |
| In-Scope 4W EV & Auto Rows | 1,975 (39.5%) | Filtered to `Automotive` and `Electronics` |
| Strait of Hormuz / Geopolitical Alerts | 827 (41.9%) | Dubai port routing or geopolitical risk score `>= 7.5` |
| Marine Fuel Price Spikes | 612 (31.0%) | Fuel price index `>= 3.5` |
| Baseline OTIF (%) | 40.0% (vs. 85.0% SLA) | Evaluated via `Disruption_Occurred = 0` proxy across 1,975 rows |
| P50 Lead Time | 7.8 days | 50th-percentile transit lead time |
| P90 Lead Time | 46.1 days | 90th-percentile tail transit lead time |
| Bullwhip Amplification Ratio (`P90 / P50`) | 5.90x | Severe lead-time dispersion driving upstream order swings[cite: 2, 3] |

---

## 10-Node n8n Cloud Architecture

The workflow (`Supply Chain Control Tower - Global-to-India EV`) runs on n8n Cloud using managed Gateway credits (no hardcoded API keys in the exported JSON) and separates deterministic calculation from AI synthesis[cite: 2, 3].

1. **Run Control Tower** (`n8n-nodes-base.manualTrigger`) — Starts the audit run
2. **Download Risk CSV** (`n8n-nodes-base.googleDrive`) — Downloads `global_supply_chain_risk_2026.csv` via OAuth2
3. **Parse Shipment Rows** (`n8n-nodes-base.extractFromFile`) — Extracts all 5,000 CSV rows into JSON items
4. **Risk & Bullwhip Filter** (`n8n-nodes-base.code`) — Filters 1,975 automotive/electronics shipments and computes Hormuz alerts, fuel spikes, baseline OTIF, P50/P90 lead times, and the bullwhip ratio
5. **AI Decision Router** (`@n8n/n8n-nodes-langchain.agent`) — Enforces 4-wheeler scope guardrails, calls the KPI tool, and outputs an HTML mitigation plan
6. **Google Gemini Chat Model** (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`) — LLM sub-node (`temperature: 0.3`, `maxOutputTokens: 4096`) backed by Gateway credits
7. **Window Buffer Memory** (`@n8n/n8n-nodes-langchain.memoryBufferWindow`) — Maintains session state under key `supply-chain-control-tower`
8. **VMI_Reroute_KPI_Tool** (`@n8n/n8n-nodes-langchain.toolCode`) — Deterministic tool returning an **18-day** VMI safety-stock buffer, **25%** Sea-to-Air reroute share, target hubs (`Sanand`, `Krishnagiri`, `Pune`, `Manesar`), and target KPIs (**91.4%** OTIF, **24.5d** P90 lead time, **1.85x** bullwhip ratio)
9. **OTIF Below 85%?** (`n8n-nodes-base.if`) — Routes breaches (`baseline_otif_pct < 85`) to alerting
10. **Send Control Tower Alert** (`n8n-nodes-base.gmail`) — Sends a formatted HTML breach alert email with baseline metrics and the mitigation plan[cite: 2, 3]

---

## Mitigation Strategy & Indian Hub Allocation

* **Multimodal Rerouting:** Shift **25%** of critical **HSN 8507 60 00** lithium-ion cell shipments to a Sea-to-Air corridor via **Salalah** or **Colombo** to bypass Strait of Hormuz / Dubai bottlenecks, while routing remaining non-urgent ocean freight around the **Cape of Good Hope**
* **VMI Safety Stock:** Mandate an **18-day** Tier-1 Vendor-Managed Inventory (VMI) buffer to absorb lead-time variance and fuel price spikes
* **Plant Allocation**
  * **Sanand:** 4-wheeler EV and ICE passenger vehicle assembly leveraging western port proximity
  * **Krishnagiri:** Strictly 4-wheeler EV battery pack and power-electronics assembly for the southern OEM cluster
  * **Pune:** 4-wheeler conventional powertrain integration and precision electronic sub-assemblies
  * **Manesar:** 4-wheeler commercial vehicles and northern market passenger vehicle distribution
* **Action Timelines:** Logistics Director activates Sea-to-Air contracts via Salalah/Colombo (48 hours); Supply Chain Manager enforces 18-day VMI mandates with Tier-1 suppliers (72 hours); Operations Lead realigns Krishnagiri 4-wheeler EV battery and power-electronics schedules (5 days); Procurement locks in fuel-surcharge hedging for Cape of Good Hope routes (7 days)[cite: 2, 3]

| KPI | Baseline | Post-Mitigation Target | Net Change |
| :--- | :--- | :--- | :--- |
| OTIF (%) | 40.0% | 91.4% | +51.4 pp |
| P90 Lead Time (Days) | 46.1 | 24.5 | -21.6 days |
| Bullwhip Ratio (`P90 / P50`) | 5.90x | 1.85x | -68.6% volatility[cite: 2, 3] |

---

## Repository Contents

The full academic report is maintained separately for course submission, while this repository contains[cite: 2, 3]:

```text
├── README.md
├── Supply Chain Control Tower - Global-to-India EV.json   # Sanitized workflow export
└── assets/                                               # Workflow & KPI visuals[cite: 2, 3]