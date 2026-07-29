# 4G/5G RF Network Optimization — Drive-Test KPI Analysis

A portfolio project simulating a real RF/wireless optimization workflow: ingesting
drive-test style KPI data across 4G LTE and 5G NR sites, benchmarking against
industry thresholds, flagging underperforming cells, and producing an
optimization recommendations report — the kind of analysis a wireless analyst
delivers at Capgemini for telecom operator clients.

## Why this project
Telecom/RF optimization roles at consultancies like Capgemini center on turning
raw network measurement data into actionable engineering decisions: which
cells need antenna retilting, which have interference from PCI planning
issues, where handover parameters need tuning, and how 4G and 5G performance
compare on the same footprint. This project demonstrates that full workflow
end-to-end using Python.

## Dataset
`data/drive_test_kpis.csv` — 28,800 synthetic-but-realistic drive-test samples
across 12 sites / 72 cells (4G + 5G), including:

| KPI | Description |
|---|---|
| RSRP (dBm) | Reference Signal Received Power — coverage strength |
| RSRQ (dB) | Reference Signal Received Quality |
| SINR (dB) | Signal-to-Interference-plus-Noise Ratio |
| CQI | Channel Quality Indicator (0–15) |
| DL/UL Throughput (Mbps) | Achieved data rates |
| Handover attempt/success | Mobility performance |
| Call dropped | Session/call drop flag |

Three sites are deliberately simulated as "problem sites" (weak coverage +
interference) to mirror real-world network conditions and give the analysis
something meaningful to detect.

> Note: data is synthetically generated (see `scripts/01_generate_data.py`)
> since real operator drive-test data is confidential — but distributions and
> thresholds are modeled on realistic 3GPP-informed benchmarks.

## Project structure
rf-kpi-project/
├── data/
│ └── drive_test_kpis.csv # raw synthetic drive-test log
├── scripts/
│ ├── 01_generate_data.py # dataset generation
│ ├── 02_analyze_kpis.py # KPI benchmarking + cell health flagging
│ └── 03_visualize.py # chart generation
├── outputs/
│ ├── cell_kpi_summary.csv # per-cell aggregated KPIs + health status
│ ├── findings_report.md # written findings + recommendations
│ └── figures/ # 5 analysis charts (PNG)
└── README.md
## Methodology
1. **Benchmarking** — each sample classified Good/Fair/Poor against
   3GPP-informed thresholds (e.g. RSRP ≥ -95 dBm = Good, < -105 dBm = Poor).
2. **Cell-level aggregation** — rolled up to per-cell averages: RSRP, RSRQ,
   SINR, CQI, throughput, handover success rate, drop rate.
3. **Health flagging** — cells auto-flagged for weak coverage, high
   interference, poor handover success (<90%), or high drop rate (>1%).
4. **Technology comparison** — 4G vs 5G performance side by side.
5. **Recommendations** — root-cause-oriented optimization actions per issue
   type (antenna tilt, PCI planning, A3/A5 handover thresholds, etc.)

## Key findings (from this run)
- 20 of 72 cells (~28%) were flagged with at least one KPI issue.
- 5G shows notably better SINR and ~4-5x the throughput of 4G on this
  footprint, consistent with expected NR gains in good-coverage areas.
- The 3 seeded "problem sites" account for the majority of flagged cells,
  confirming the detection logic works as intended.
- Full breakdown and per-cell priority list: see `outputs/findings_report.md`.

## Visualizations
| Chart | Insight |
|---|---|
| `01_rsrp_distribution.png` | Coverage strength distribution, 4G vs 5G |
| `02_sinr_vs_throughput.png` | Quality-to-throughput correlation |
| `03_site_kpi_heatmap.png` | At-a-glance site health across 4 KPIs |
| `04_weak_coverage_map.png` | Geographic clustering of weak-coverage drive points |
| `05_handover_success_ranking.png` | Best/worst cells for mobility performance |

## How to run
\`\`\`bash
pip install pandas numpy matplotlib seaborn tabulate
python scripts/01_generate_data.py
python scripts/02_analyze_kpis.py
python scripts/03_visualize.py
\`\`\`

## Skills demonstrated
- RF/wireless KPI knowledge (RSRP/RSRQ/SINR/CQI, handover, drop rate)
- Python data analysis (pandas) at scale
- Threshold-based anomaly/health detection logic
- Data visualization for technical + non-technical stakeholders
- Structuring findings into a client-ready report with recommendations

## Possible extensions
- Swap in real anonymized OSS/drive-test exports (Nemo, TEMS, Actix format)
- Add time-series trending (KPI degradation over weeks) with alerting
- Build an interactive dashboard (Streamlit/Power BI) on top of `outputs/`
- Add ML-based anomaly detection (isolation forest) instead of static thresholds
- Extend to include PCI collision detection / neighbor list validation[files.zip](https://github.com/user-attachments/files/30505214/files.zip)

