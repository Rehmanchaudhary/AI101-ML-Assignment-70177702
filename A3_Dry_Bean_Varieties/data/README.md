# Dataset Access — Task A3: Dry Bean Dataset

- **Source:** UCI Machine Learning Repository (ID 602)
- **URL:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **Citation:** M. Koklu and I. A. Ozkan, "Multiclass classification of dry beans using computer vision and machine learning techniques," *Computers and Electronics in Agriculture*, vol. 174, 105507, 2020.

## How to Download
The notebook fetches the dataset automatically using `ucimlrepo` and caches it locally under `data/` (excluded from Git via `.gitignore`):
```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
```
