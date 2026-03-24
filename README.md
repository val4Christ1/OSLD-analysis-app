# Dosimetry Analysis Suite — Streamlit App

**Allied Hospital and Diagnostic Centre, Gwagwalada, FCT, Nigeria**

A full-featured web application for occupational radiation dosimetry analysis,
implementing 21 independent analyses across clinical, physics, and computational
domains from OSLD `.docx` report files.

## Features

| Category | Analyses |
|---|---|
| Clinical | Trend (Mann-Kendall + OLS), net occupational dose, regulatory compliance, lens dose (ICRP 118), dose rates, benchmarking, career projection |
| Physics | Tissue attenuation (µ_eff), effective photon energy (ICRP 74), HVL, build-up factor, field characterisation (FHI), LQ biological model, background separation, photon fluence |
| Computational | Monte Carlo uncertainty (ISO GUM Supp. 1, N=10,000), K-Means field classification (silhouette-selected), Bayesian conjugate gap estimation |

**15 plot types · PNG + PDF export · CSV data export · Full text report**

## Quick Start (local)

```bash
pip install -r requirements.txt
streamlit run app.py
```

Upload your `.docx` dosimetry files in the sidebar — the app parses them automatically.

## Deploy on Streamlit Cloud (free)

1. Push `app.py` and `requirements.txt` to a GitHub repository
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Click **New app** → select your repo → set main file to `app.py`
4. Click **Deploy**

Users upload their `.docx` files directly via the web interface. No data is stored server-side.

## File Format

The app expects standard OSLD dosimetry `.docx` reports with:
- A header table containing the monitoring period string (e.g. "PERIOD MONITORED: JULY – DECEMBER 2024")
- A data table with columns: S/N, NAME, Hp(10), Hp(0.03), Hp(0.07), Comment

## Physical Standards

- IAEA BSS GSR Part 3 (2014) for regulatory limits
- ICRP Publication 74 for conversion coefficients  
- ICRP Publication 103 for risk coefficients
- ICRP Publication 118 for lens dose limits
- BEIR VII Phase 2 (2006) for cancer risk models
- ISO GUM Supplement 1 (JCGM 101:2008) for uncertainty propagation
- NIST XCOM for tissue attenuation reference values
