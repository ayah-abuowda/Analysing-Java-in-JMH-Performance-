# Analysing-Java-in-JMH-Performance-in Open-Source Java Systems
Overview
This repository contains the analysis, scripts, and supporting material for the thesis:
“Analyzing Java Microbenchmark Harness (JMH) Performance in Open-Source Systems”
Bachelor Thesis – Software Engineering and Management
Author: Ayah Miqdad (2024)
The project investigates performance measurement practices in open-source Java projects using Java Microbenchmark Harness (JMH).
The study analyzes 586 microbenchmarks across 30 OSS projects, focusing on:
Performance test durations
Stability and steady-state behavior
Performance variability and outliers
Visual analytics using Python
This project provides practical insights for developers who rely on microbenchmarking for performance evaluation.
Goals of the Study
The research answers three main questions:
Average Duration:
What is the average duration of performance tests in open-source Java systems?
Stability / Steady State:
How many measurement iterations are needed before a benchmark becomes stable?
Variability:
How much performance variability remains once steady state is reached?
Methodology Summary
✔ Data Source
The dataset originates from Traini et al., containing JMH outputs from 30 Java open-source projects (e.g., Netty, PrestoDB).
✔ Tools Used
Python (Pandas, Matplotlib, NumPy, Seaborn)
Jupyter Notebook
JSON parsing + statistical modeling
✔ Analysis Steps
Data Extraction – parsing JMH JSON files
Cleaning – handling missing fields, inconsistent values
Wrangling – restructuring into benchmark-level tables
Statistical Analysis
Mean, median, std deviation
Measuring variability at steady state
Outlier identification
Visualization
Duration distribution
Per-iteration plots (first 100 iterations for stability)
Variability density plots
How to Reproduce the Analysis
1. Install dependencies
pip install -r requirements.txt
2. Run notebooks
Start Jupyter:
jupyter notebook
Open the notebooks in /notebooks and run all cells.
3. Generate figures
Run scripts (optional):
python scripts/extract_json.py
python scripts/calculate_stats.py
python scripts/steady_state_plot.py


Dataset Reference
The original dataset and extraction tools are publicly available:
SEALAB Quality Group — ICPE Data Challenge (JMH Dataset)
GitHub: SEALABQualityGroup/icpe-data-challenge-jmh

License
This project is provided for research and educational purposes only.
All dataset copyrights belong to their original authors.
Author
Ayah Miqdad
Bachelor of Science – Software Engineering & Management
University of Gothenburg / Chalmers University of Technology
Sweden
