# Tomato Quality Classification

An image classification project built in Python to classify tomatoes as **Fresh** or **Rotten** using image preprocessing and a linear Support Vector Machine (`SVC`).

## Dataset
- 400 tomato images total (200 `fresh` and 200 `rotten`) stored under `data/raw/fresh/` and `data/raw/rotten/`.
- Images are resized to `128x128` RGB, normalized to `0-1`, and split 80% for training (`320` images) and 20% for testing (`80` images).

## How to Run
1. Create and activate the virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install required libraries:
   ```powershell
   pip install -r requirements.txt
   ```
3. Open `notebooks/tomato_quality_classification.ipynb` and run all cells.

## Model & Results
- **Classifier:** `SVC(kernel="linear")`
- **Test Accuracy:** `88.75%`
- **Fresh:** Precision `0.94`, Recall `0.82`, F1-score `0.88`
- **Rotten:** Precision `0.84`, Recall `0.95`, F1-score `0.89`
