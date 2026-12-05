# Dataset Access — Task C3: Flickr8k Image Captioning

- **Source:** Kaggle (`adityajn105/flickr8k`)
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Citation:** M. Hodosh, P. Young, and J. Hockenmaier, "Framing image description as a ranking task: Data, models and evaluation metrics," *JAIR*, vol. 47, pp. 853–899, 2013.

## How to Download
1. Using `kagglehub`:
   ```python
   import kagglehub
   path = kagglehub.dataset_download("adityajn105/flickr8k")
   ```
2. Or using Kaggle CLI (requires `~/.kaggle/kaggle.json`):
   ```bash
   kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
   ```
Place `Images/` and `captions.txt` inside `data/`. Raw images and extracted CNN feature caches (>50 MB) are excluded via `.gitignore`.
