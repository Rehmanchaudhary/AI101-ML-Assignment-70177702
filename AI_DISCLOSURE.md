# AI Use Disclosure — AI101 Machine Learning Assignment

**Student:** Abdul Rehman  
**Roll No.:** 70177702  
**Section:** A  
**Course:** Introduction to Artificial Intelligence (AI-101), Fall 2026

---

## Statement Covering All Nine Tasks (`A1`–`A3`, `B1`–`B3`, `C1`–`C3`)

I used **Antigravity AI coding assistant (Gemini 4 Hydrogen)** for generating boilerplate Python/PyTorch/scikit-learn notebook scaffolding, Matplotlib/Seaborn visualization code, debugging environment and data-loading issues, and formatting the IEEE two-column LaTeX report drafts.

I also used **Muse (Meta)** to finish Task C2 after a server restart interrupted the first t5-small run, including debugging the CPU/Hugging Face offline load, running the BiGRU and t5-small training in checkpointed stages on a CPU-only VM, and drafting the C2 report.

The following parts were generated or substantially assisted by AI:
- **Pool A (`A1`, `A2`, `A3`):** Code cells in `A1_notebook.ipynb`, `A2_notebook.ipynb`, and `A3_notebook.ipynb`, and LaTeX drafting of `70177702_A1_Report.tex`, `70177702_A2_Report.tex`, and `70177702_A3_Report.tex`.
- **Pool B (`B1`, `B2`, `B3`):** `ColumnTransformer` pipeline scaffolding, ablation loops, and plotting cells in `B1_notebook.ipynb`, `B2_notebook.ipynb`, and `B3_notebook.ipynb`, and LaTeX drafting of `70177702_B1_Report.tex`, `70177702_B2_Report.tex`, and `70177702_B3_Report.tex`.
- **Pool C (`C1`, `C2`, `C3`):** PyTorch encoder–decoder / attention / captioning architectures, SentencePiece/Hugging Face integration, and plotting cells in `C1_notebook.ipynb`, `C2_notebook.ipynb`, and `C3_notebook.ipynb`, and LaTeX drafting of `70177702_C1_Report.tex`, `70177702_C2_Report.tex`, and `70177702_C3_Report.tex`.

I verified this content by:
1. Executing every notebook (`A1`–`C3`) end-to-end top-to-bottom in the Python 3.11 `ai-lab` Conda environment via `jupyter nbconvert --execute` with all cell outputs saved. For C2, execution was in checkpointed stages on a CPU-only VM (see the C2 notebook Staged Execution Note), with all cell outputs saved.
2. Inspecting every table, confusion matrix, loss curve, translation/summarisation/captioning example, and verifying that every numerical result in each two-page report matches the executed notebook outputs verbatim.
3. Cross-checking preprocessing splits, anti-leakage boundaries (`Pipeline`, `ColumnTransformer`, pre-split de-duplication, image-level splitting, exclusion of `Recommended IND`), and evaluation metrics against `scikit-learn`, `PyTorch`, `sacrebleu`, `rouge-score`, and `nltk` documentation.

All experiments, results, and analysis in these notebooks and reports were produced and checked by me, and I take full responsibility for this work.
