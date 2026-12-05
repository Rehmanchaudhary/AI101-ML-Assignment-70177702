# Dataset Access — Task B2: Wine Reviews (WineEnthusiast)

- **Source:** Kaggle (`zynicide/wine-reviews`)
- **URL:** https://www.kaggle.com/datasets/zynicide/wine-reviews
- **File:** `winemag-data-130k-v2.csv`

## How to Download
1. Using `kagglehub`:
   ```python
   import kagglehub
   path = kagglehub.dataset_download("zynicide/wine-reviews")
   ```
2. Or using Kaggle CLI (requires `~/.kaggle/kaggle.json`):
   ```bash
   kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
   ```
Place `winemag-data-130k-v2.csv` inside `data/`. Raw data files are excluded via `.gitignore`.
