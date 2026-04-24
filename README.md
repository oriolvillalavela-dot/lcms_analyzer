# LC/MS Analysis Tool

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-1.38-red?logo=streamlit)
![License](https://img.shields.io/badge/License-PolyForm%20NC%201.0-orange)

A **Streamlit web application** for automated analysis of LC/MS `.rpt` data files. It parses raw report files, automatically assigns chemical roles (SM, Product, Side-Product, IS) to chromatographic peaks via m/z matching, and produces publication-ready plate heatmaps and pie charts.

---

## Features

| Feature | Details |
|---|---|
| **RPT parser** | Extracts sample, peak, and MS sub-tables from Waters `.rpt` files |
| **Automatic role assignment** | Matches peaks to expected m/z (MW ± adducts) using RPT-confirmed masses first, then top-5 m/z fallback |
| **Confidence scoring** | Geometric-mean confidence score per well; manual override with single tick |
| **Conversion & yield** | Calculates SM→Product conversion % and absolute yield using an internal standard |
| **Plate visualisation** | Product-presence map, conversion heatmap, yield heatmap, and per-well pie charts for 24 / 48 / 96-well plates |
| **Manual role editing** | Interactive table to correct auto-assigned roles; light recompute preserves manual overrides |
| **ZIP export** | One-click download of all tables (CSV) and plots (PNG) |
| **Docker-ready** | Container image for deployment behind a reverse proxy |

---

## Screenshots

> 📸 *Add screenshots to the `screenshots/` folder and update the paths below.*

| Main UI | Plate heatmap | Pie charts |
|---|---|---|
| ![Main UI](screenshots/main_ui.png) | ![Plate heatmap](screenshots/heatmap.png) | ![Pie charts](screenshots/pie_charts.png) |

| Conversion map | Confidence map |
|---|---|
| ![Conversion map](screenshots/conversion.png) | ![Confidence map](screenshots/confidence.png) |

---

## Project Structure


```
LCMS_Analysis_Tool/
├── app/
│   ├── main.py              # Streamlit UI and orchestration
│   ├── analysis.py          # Role assignment, conversion, yield logic
│   ├── visuals.py           # Matplotlib figure generators
│   ├── utils.py             # Shared helpers (MW, temp dirs, TSV parsing)
│   └── parsing/
│       └── lcms_parser.py   # Waters .rpt file parser
├── requirements.txt
├── Dockerfile
├── start.sh                 # Entrypoint for Docker
└── README.md
```

---

## Quick Start

### Local (Python ≥ 3.10)

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/LCMS_Analysis_Tool.git
cd LCMS_Analysis_Tool

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows
.venv\Scripts\Activate.ps1
# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the app
streamlit run app/main.py
```

Open <http://localhost:8501> in your browser.

### Docker

```bash
# Build the image
docker build -t lcms-app:2.1.3 .

# Run on port 8011
docker run --rm -p 8011:8080 -e PORT=8080 lcms-app:2.1.3
```

Open <http://localhost:8011> in your browser.

---

## Input Files

### 1. RPT file (required)
A `.rpt` export containing `[SAMPLE]`, `[PEAK]`, and `[RESULTS]` / `[MASS]` sections.

### 2. Mapping file (optional, TSV / CSV)
Assigns chemical formulas and roles to each well position. Expected columns:

```
position  sample_id              chem1        chem2
A1        ELN123456-001_1_24h   C12H15NO3    C8H9NO2
A2        ELN123456-001_2_24h   C14H17NO4    C9H11NO3
```

Role dropdowns (SM, Prod, SideProd, IS) are shown per column in the UI.

---

## Analysis Workflow

```
Upload .rpt  ──►  Parse (sample / peak / MS tables)
                       │
              Link TAC peaks ◄──── Exact peak_id match
                       │           Proximity fallback (±0.05 min)
                       │
              Auto-assign roles ◄── RPT-confirmed m/z  (priority)
                       │            Top-5 m/z match     
                       │
              Compute metrics ───► Conversion %
                       │           Yield % (with IS)
                       │           Confidence score
                       │
              Render visuals ────► Presence map
                                   Conversion heatmap
                                   Yield heatmap
                                   Pie charts
                                   ZIP export
```

---

## Configuration

| Session parameter | Default | Description |
|---|---|---|
| Experiment scope | Single reaction | `Single reaction` or `Plate` |
| Analysis type | Product formation | Conversion / Yield with IS / Pie charts |
| Plate size | 24 | 24 / 48 / 96 wells |
| Response factor (RF) | 1.0 | Used for yield calculation |
| Concentration IS (mM) | 10.0 | Internal standard concentration |
| Total volume (mL) | 1.0 | Injection volume |
| Scale (mmol) | 0.1 | Reaction scale |

---

## License

This project is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE) — free for non-commercial use; commercial use requires explicit written permission from the author.

