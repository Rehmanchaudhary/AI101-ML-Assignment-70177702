# Dataset Access — Task C2: XSum (Extreme Summarisation)

- **Source:** Hugging Face (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Citation:** S. Narayan, S. B. Cohen, and M. Lapata, "Don't give me the details, just the summary! Topic-aware convolutional neural networks for extreme summarization," *EMNLP*, 2018.

## How to Load
The notebook downloads the dataset automatically via Hugging Face `datasets`:
```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
```
Cached datasets and model checkpoints are excluded via `.gitignore`.
