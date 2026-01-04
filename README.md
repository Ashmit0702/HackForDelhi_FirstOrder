# HydroGraph — Delhi Water-Logging Hotspots

**HydroGraph** is a prototype, hackathon-ready system that fuses open GIS layers, rainfall time-series, drainage topology and citizen signals to map and predict water-logging hotspots in Delhi at ward/road/underpass granularity. The project implements a pragmatic MVP (XGBoost) and a roadmap to a physics-guided Graph Neural Network (GNN) on a drainage/terrain graph.  

> This README was prepared to match our Hack4Delhi pitch slides. See slides for the official pitch deck. :contentReference[oaicite:0]{index=0}

---

## Table of contents
- [Problem statement](#problem-statement)  
- [Solution overview](#solution-overview)  
- [Key features / USP](#key-features--usp)  
- [Architecture](#architecture)  
- [Datasets & data sources](#datasets--data-sources)  
- [Models & approach](#models--approach)  
- [Quickstart (MVP demo)](#quickstart-mvp-demo)  
- [Repository structure](#repository-structure)  
- [How to contribute](#how-to-contribute)  
- [License & Contact](#license--contact)

---

## Problem statement
Delhi faces recurring monsoon water-logging that disrupts traffic, delays emergency response and damages roads. Data exists but is fragmented (rainfall, drains, terrain, complaints, pump logs). Authorities lack a unified ward-level view of chronic hotspots, today’s risk and preparedness gaps.

(See the slide deck for the pitch — referenced above.) :contentReference[oaicite:1]{index=1}

---

## Solution overview
- Build a unified geospatial **Hotspot Inventory** by fusing:
  - GIS (wards, DEM, roads, drains)  
  - Near-real-time rainfall (GPM/IMERG)  
  - Citizen reports / complaints / images
- Model drainage + terrain as a graph (**HydroGraph**) to learn accumulation & choke points.
- MVP: ML risk scoring (XGBoost) + a dashboard & Alerts API.
- Upgrade path: physics-guided GNN surrogate models on drainage graphs for improved causal reasoning.

---

## Key features / USP
- **Ward Readiness Score (0–100)**: terrain + drain capacity + historical incidents  
- **Road / Underpass Risk Score (0–1)**: per road segment/underpass actionable value  
- **Drainage Bottleneck Explorer**: click a hotspot → see upstream drains, choke points & recommended actions  
- **Action Cards**: prioritized steps for field teams (pump, desilt, barricade, reroute)  
- **Proof-of-Flood** (opt-in): privacy-aware citizen media ingestion with on-device blur + water-pixel detection  
- **Trust layer**: data provenance & model confidence for each hotspot

---

## Architecture (short)
- **Ingest & QA**: ETL, geo-validation, privacy checks  
- **Geo Feature Store**: PostGIS + time-series tiles + hotspot knowledge graph  
- **Models**: XGBoost (MVP), GNN (upgrade)  
- **Risk & Action Engine**: scoring, alert rules, pump/desilt priority engine  
- **Frontend / API**: React + Leaflet/Mapbox GL + FastAPI

---

## Datasets & data sources (recommended)
> Use open / hackathon-friendly sources. Replace placeholders with local cached copies or subsetted extracts for demo.

- Ward boundaries: Delhi Ward Boundary (ArcGIS / OpenCity)  
- Roads & drains: OpenStreetMap (drain network extraction)  
- Elevation / DEM: Copernicus / SRTM (for slope & low-points)  
- Rainfall: NASA GPM / IMERG (near real-time & historical)  
- Sentinel-1 (optional): flood masks for verification  
- Citizen signals: 311/municipal complaint API or curated mock dataset  
- Pump & maintenance logs: simulated or anonymized municipal records

---

## Models & approach
**MVP**
- Preprocess: spatial join → per-grid/ward feature table (rainfall windows, slope, impervious %, drain distance, past incidents)
- Classifier: **XGBoost** predicts hotspot probability (next 6–24 hours)
- Regressor: estimate severity (depth) and duration
- Unsupervised: DBSCAN / clustering for hotspot discovery where labels are missing

**Upgrade**
- Build a drainage graph and train a physics-guided **Graph Neural Network (GNN)** that propagates flow & learns choke points
- Uncertainty quantification & counterfactual analysis (what-if: desilt X drains)

---

## Quickstart (MVP demo)
> These are example steps for a local demo. Adapt env vars as needed.

1. Clone
```bash
git clone https://github.com/ieee-nsut/delhi-waterlogging-hotspots.git
cd delhi-waterlogging-hotspots
