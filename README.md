# Analysing-Java-in-JMH-Performance-in Open-Source Java Systems
# Overview
This repository contains the analysis, scripts, and supporting material for the thesis:<br>
“Analyzing Java Microbenchmark Harness (JMH) Performance in Open-Source Systems”<br>
Bachelor Thesis – Software Engineering and Management<br>
The project is available on [https://gupea.ub.gu.se/handle/2077/84478?show=full&locale-attribute=sv]<br>

The project investigates performance measurement practices in open-source Java projects using Java Microbenchmark Harness (JMH).<br>
The study analyzes 586 microbenchmarks across 30 OSS projects, focusing on:<br>
1. Performance test durations <br>
2. Stability and steady-state behavior <br>
3. Performance variability and outliers <br>
4. Visual analytics using Python <br>
This project provides practical insights for developers who rely on microbenchmarking for performance evaluation.<br>

# Goals of the Study<br>
The research answers three main questions:<br>
### RQ1: Average Duration:
What is the average duration of performance tests in open-source Java systems?
### RQ2: Stability / Steady State:
How many measurement iterations are needed before a benchmark becomes stable?
### RQ3: Variability:
How much performance variability remains once steady state is reached?

# Methodology Summary<br>
1. Data Source <br>
The dataset originates from Traini et al., containing JMH outputs from 30 Java open-source projects (e.g., Netty, PrestoDB).<br>
2. Tools Used<br>
   - Python (Pandas, Matplotlib, NumPy, Seaborn)<br>
   - Jupyter Notebook<br>
   - JSON parsing + statistical modeling
3. Analysis Steps<br>
   - Data Extraction – parsing JMH JSON files  <br> 
   - Cleaning – handling missing fields, inconsistent values  <br>
   - Wrangling – restructuring into benchmark-level tables  <br>
4. Statistical Analysis<br>
   - Mean, median, std deviation<br>
   - Measuring variability at steady state<br>
   - Outlier identification<br>
5. Visualization<br>
   - Duration distribution<br>
   - Per-iteration plots (first 100 iterations for stability)<br>
   - Variability density plots<br>

## How to Reproduce the Analysis

### Install dependencies
pip install -r requirements.txt
### Run notebooks
Start Jupyter: <br>
jupyter notebook 

### Generate figures
Run scripts (optional): <br>
python scripts/extract_json.py<br>
python scripts/calculate_stats.py<br>
python scripts/steady_state_plot.py<br>


## Dataset Reference
The original dataset and extraction tools are publicly available: [SEALAB Quality Group — ICPE Data Challenge (JMH Dataset) GitHub](https://github.com/SEALABQualityGroup/icpe-data-challenge-jmh)
The dataset was originally created for the paper:<br>
Luca Traini, Vittorio Cortellessa, Daniele Di Pompeo, Michele Tucci<br>
Towards effective assessment of steady state performance in Java software: Are we there yet?<br>
Empirical Software Engineering (EMSE) - 28, 13 (2023)<br>
https://doi.org/10.1007%2Fs10664-022-10247-x<br>
https://github.com/SEALABQualityGroup/steady-state<br>

## License 
This project is provided for research and educational purposes only.<br>
All dataset copyrights belong to their original authors.<br>

## Author: 
Ayah Miqdad <br>
Bachelor of Science – Software Engineering & Management <br>
University of Gothenburg / Chalmers University of Technology <br>
Sweden <br>
