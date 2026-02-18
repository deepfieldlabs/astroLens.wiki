# Streaming Discovery (v1.1.0)

Streaming Discovery is a fully autonomous pipeline that runs AstroLens for days or weeks without human intervention. It downloads images, analyzes them, corrects its own behaviour, and reports findings.

## How to Run

### From CLI
```bash
python scripts/streaming_discovery.py --days 7
```

### From Desktop UI
Open the app and navigate to the **Streaming** tab. Click **Start** to begin.

### From Web UI
Navigate to `http://localhost:8080/streaming` to monitor progress and view charts.

## Live Dashboard

![Streaming Dashboard](https://raw.githubusercontent.com/samantaba/astroLens/main/assets/visualise.gif)
*Real-time streaming discovery dashboard with charts, candidate rankings, and source effectiveness metrics*

## What It Does

1. **Downloads images 24/7** from 5+ astronomical survey sources
2. **Runs full pipeline** on every image: ViT classification + OOD detection + morphology + catalog cross-reference
3. **YOLO transient detection** on relevant sources (confirmed transients, supernovae)
4. **Self-corrects** thresholds, source balance, and detection strategy based on results
5. **Generates daily HTML reports** with charts, rankings, and improvement metrics
6. **Publishes a summary** of the best candidates with supporting evidence

## Self-Correcting Intelligence

The streaming engine continuously monitors its own performance and adjusts:

| Behaviour | What It Does |
|-----------|-------------|
| **Threshold decay** | Gradually tightens anomaly thresholds so only truly unusual objects pass |
| **Source rebalancing** | Shifts download effort toward sources yielding the most anomalies |
| **OOD recalibration** | Periodically recomputes the OOD detector's calibration statistics |
| **Error recovery** | Tracks consecutive errors; pauses, re-initializes, or alerts if things go wrong |
| **YOLO auto-retrain** | When enough new transient data accumulates, triggers YOLO retraining |

## 3-Day Validation Results

| Metric | Value |
|--------|-------|
| Images analyzed | 20,997 |
| Survey sources | 7 (SDSS, ZTF, Galaxy Zoo, DECaLS, etc.) |
| Anomaly candidates | 3,458 |
| Unique sky regions | 354 |
| Self-correction cycles | 140 |
| Errors | 0 |
| Human intervention | 0 |
| YOLO mAP50 (start to end) | 51.5% to 99.5% |

### Source Effectiveness

| Source | Images | Anomalies | Detection Rate | Best OOD |
|--------|--------|-----------|----------------|----------|
| ZTF | 8,842 | 2,878 | 32.5% | 0.401 |
| Galaxy Zoo | 9,849 | 350 | 3.6% | 0.401 |
| Supernovae Catalogs | 839 | 262 | 31.2% | 0.406 |
| SDSS | 4,809 | 75 | 1.6% | 0.403 |
| Galaxy Mergers | 134 | 42 | 31.3% | 0.375 |
| Gravitational Lenses | 45 | 27 | 60.0% | 0.372 |
| Peculiar Galaxies | 15 | 5 | 33.3% | 0.323 |

## Reports

Daily reports are saved to `astrolens_artifacts/streaming_reports/` as HTML files with embedded charts showing:
- Daily anomaly counts and detection rates
- OOD score distribution histograms
- Source breakdown (which surveys are producing the most interesting objects)
- YOLO training progress
- Top candidates ranked by score
