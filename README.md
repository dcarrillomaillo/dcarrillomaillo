# David Carrillo

**Data Engineering · Machine Learning · Computer Vision**  
Barcelona, Spain (EU) · [LinkedIn](https://www.linkedin.com/in/david-carrillo-ma%C3%ADllo-b283622a3/)

Building reproducible data pipelines, cost-aware storage systems, calibrated ML models, and geometric computer vision pipelines in Python.

## Core Stack

- **Data & FinOps:** Python, Apache Parquet, pandas, NumPy, SciPy (`SLSQP`, `trust-constr`, `MILP`), leakage-free validation
- **Machine Learning:** scikit-learn, probability calibration, cross-domain evaluation, latency benchmarking
- **Computer Vision & Spatial:** OpenCV, Ultralytics YOLOv8x-seg, SciPy (`Voronoi`, `KDTree`), 2D Homography (DLT)
- **Engineering:** Git, Linux, modular Python packaging, unit testing (`unittest` / `pytest`)

## Selected Projects

| Project | Domain | Highlights |
| :--- | :--- | :--- |
| [**iiot-datalake-tiering-optimizer**](https://github.com/dcarrillomaillo/iiot-datalake-tiering-optimizer) | Cloud Data Lake & FinOps Optimization | Biconvex NLP/KKT & SLA-safe MILP solver optimizing Hot/Warm/Cold storage tiers and Apache Parquet compression on 10 TB/month telemetry (**−35.8% cloud bill** vs. LZ4 baseline) |
| [**football-xg-pipeline**](https://github.com/dcarrillomaillo/football-xg-pipeline) | Data Pipeline & Tabular ML | 20.9k La Liga + 3.1k World Cup StatsBomb shots, match-grouped leakage guards, geometric & freeze-frame features (**ROC-AUC 0.8113 / Log-Loss 0.2830**, beats `statsbomb_xg`) |
| [**football-tactical-cv**](https://github.com/dcarrillomaillo/football-tactical-cv) | Computer Vision & Spatial Analytics | YOLOv8x-seg instance detection, DLT 2D homography, Otsu/HSV + K-Means team clustering, and bounded multi-factor Voronoi pitch control |
