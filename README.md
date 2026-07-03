# Phishing Simulation Dashboard

## Problem
Security awareness campaigns need a clear view of open, click, and report rates by department.

## Approach
The dashboard ingests campaign metrics and ranks the highest-risk groups for follow-up training.

## Architecture
```mermaid
flowchart LR
    A[Demo data] --> B[Parser]
    B --> C[Heuristics and scoring]
    C --> D[HTML and JSON report]
    D --> E[Audit artifacts]
```

## How to Run
1. Create a virtual environment if desired.
2. Install dependencies with `pip install -r requirements.txt`.
3. Run `python app.py --html`.
4. Open the generated `output/phishing-sim-dashboard-report.html` file.

## MITRE ATT&CK Mapping
T1566.001 (Spearphishing Attachment), T1566.002 (Spearphishing Link)

## Results
The demo highlights the departments with the highest click-through rate and the lowest report rate.

## Next Steps
Import GoPhish CSV exports, trend campaign performance over time, and export the dashboard as HTML.
