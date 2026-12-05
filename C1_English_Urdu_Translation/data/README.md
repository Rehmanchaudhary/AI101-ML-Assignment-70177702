# Dataset Access — Task C1: OPUS-100 English–Urdu Parallel Corpus

- **Source:** Hugging Face (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Baseline:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation:** B. Zhang, P. Williams, I. Titov, and R. Sennrich, "Improving massively multilingual neural machine translation and zero-shot translation," *ACL*, 2020.

## How to Load
The notebook downloads the dataset automatically via Hugging Face `datasets`:
```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
Cached datasets and model checkpoints are excluded via `.gitignore`.
