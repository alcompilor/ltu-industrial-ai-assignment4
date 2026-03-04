# Automated Track Infrastructure Recognition Using Vibration Analysis

This repository contains the code and methodology for an automated machine learning pipeline designed to detect railway track infrastructure events (Bridges, Rail Joints, and Turnouts) using raw, real-world train vibration telemetry and GPS data.

> **Quick Start / Viewing Results:** > Both `Code 1-1.ipynb` and `Code 2-1.ipynb` have already been fully executed. You can simply click on the notebooks above to explore the generated maps, extraction steps, and final machine learning metrics (including the classification report and confusion matrix) directly in your browser, without needing to download the data or run the code!

## Important Note on Data Files
Due to the massive size of the raw sensor data (several gigabytes of 500 Hz vibration logs), the dataset is **not included** in this repository. 

If you wish to run this code locally, you must obtain the data and place it in the root directory following this exact structure:

```text
.
├── Data 1/             # Contains known infrastructure coordinates (e.g., converted_coordinates_Resultat_Bridge.csv)
├── Data 2/             # Contains folders of train journeys with GPS and Vibration CSVs
├── Output_Plots/       # Auto-generated directory for maps and confusion matrices
├── Code 1-1.ipynb      # Infrastructure mapping notebook
└── Code 2-1.ipynb      # The main telemetry filtering and ML Classification Notebook
```