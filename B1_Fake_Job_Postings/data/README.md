# Dataset Access — Task B1: Real or Fake Job Posting Prediction (EMSCAD)

- **Source:** Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Citation:** S. Vidros, C. Kolias, G. Kambourakis, and L. Akoglu, "Automatic detection of online recruitment frauds: Characteristics, methods, and a public dataset," *Future Internet*, vol. 9, no. 1, p. 6, 2017.

## How to Download
1. Using `kagglehub`:
   ```python
   import kagglehub
   path = kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")
   ```
2. Or using Kaggle CLI (requires `~/.kaggle/kaggle.json`):
   ```bash
   kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
   ```
Place `fake_job_postings.csv` inside `data/`. Raw data files are excluded via `.gitignore`.
