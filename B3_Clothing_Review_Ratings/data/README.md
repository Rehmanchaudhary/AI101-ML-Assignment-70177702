# Dataset Access — Task B3: Women's E-Commerce Clothing Reviews

- **Source:** Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`)
- **URL:** https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- **File:** `Womens Clothing E-Commerce Reviews.csv`

## How to Download
1. Using `kagglehub`:
   ```python
   import kagglehub
   path = kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")
   ```
2. Or using Kaggle CLI (requires `~/.kaggle/kaggle.json`):
   ```bash
   kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/
   ```
Place `Womens Clothing E-Commerce Reviews.csv` inside `data/`. Raw data files are excluded via `.gitignore`.
