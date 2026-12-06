# AI-101 Machine Learning Assignment — Three Data Modalities

**Live site:** https://ai101-ml-assignment-70177702-rehmanchaudhary.vercel.app/

| Field | Details |
| :--- | :--- |
| **Student Name** | Abdul Rehman |
| **Roll Number** | `70177702` |
| **Section** | `A` |
| **Course** | Introduction to Artificial Intelligence (`AI-101`), Fall 2026 |
| **Instructor** | Dr. Muhammad Awais, AI Architect — Department of Intelligent Systems, The University of Lahore |
| **GitHub Profile** | [`RehmanChaudhary`](https://github.com/RehmanChaudhary) |
| **Repository URL** | [`https://github.com/RehmanChaudhary/AI101-ML-Assignment-70177702`](https://github.com/RehmanChaudhary/AI101-ML-Assignment-70177702) |

---

## Graded vs. Bonus Task Selection (Section 11)

- **Three Designated Graded Tasks (1 per Pool — 30 Marks):** `A2`, `B1`, `C3`
- **Six Bonus Tasks (All 9 Attempted — +5 Bonus Marks):** `A1`, `A3`, `B2`, `B3`, `C1`, `C2`

---

## Summary of All Nine Tasks

| ID | Role | Task & Modality | Notebook | Report PDF | LaTeX Source | Data Guide | Status | Key Test Results (`SEED=42`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | Bonus | [Breast Cancer Diagnosis](A1_Breast_Cancer_Diagnosis/) *(Numerical)* | [`A1_notebook.ipynb`](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [`70177702_A1_Report.pdf`](A1_Breast_Cancer_Diagnosis/report/70177702_A1_Report.pdf) | [`.tex`](A1_Breast_Cancer_Diagnosis/report/source/70177702_A1_Report.tex) | [`data/README.md`](A1_Breast_Cancer_Diagnosis/data/README.md) | **Done** | Tuned LogReg (C=0.1, class-weighted): **F1 = 0.9880** (Prec 1.0000, Rec 0.9762, Acc 99.12%, AUC 0.9977); re-tuned reduced SVM: **F1 = 0.9756** |
| **A2** | **Graded (Pool A)** | [Concrete Compressive Strength](A2_Concrete_Strength/) *(Numerical)* | [`A2_notebook.ipynb`](A2_Concrete_Strength/A2_notebook.ipynb) | [`70177702_A2_Report.pdf`](A2_Concrete_Strength/report/70177702_A2_Report.pdf) | [`.tex`](A2_Concrete_Strength/report/source/70177702_A2_Report.tex) | [`data/README.md`](A2_Concrete_Strength/data/README.md) | **Done** | Gradient Boosting + engineered `w/c` & `log(age)`: **RMSE = 4.1808 MPa**, MAE = 2.7375 MPa, **$R^2 = 0.9322$** |
| **A3** | Bonus | [Dry Bean Varieties](A3_Dry_Bean_Varieties/) *(Numerical)* | [`A3_notebook.ipynb`](A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [`70177702_A3_Report.pdf`](A3_Dry_Bean_Varieties/report/70177702_A3_Report.pdf) | [`.tex`](A3_Dry_Bean_Varieties/report/source/70177702_A3_Report.tex) | [`data/README.md`](A3_Dry_Bean_Varieties/data/README.md) | **Done** | `(64, 32)` MLP: **Macro-F1 = 0.9363** (Acc 92.37%); `k=8` PCA retains 0.9361 (99.98% of peak Macro-F1) |
| **B1** | **Graded (Pool B)** | [Fake Job Postings](B1_Fake_Job_Postings/) *(Mixed)* | [`B1_notebook.ipynb`](B1_Fake_Job_Postings/B1_notebook.ipynb) | [`70177702_B1_Report.pdf`](B1_Fake_Job_Postings/report/70177702_B1_Report.pdf) | [`.tex`](B1_Fake_Job_Postings/report/source/70177702_B1_Report.tex) | [`data/README.md`](B1_Fake_Job_Postings/data/README.md) | **Done** | Calibrated Linear SVM (20,083 cols): **PR-AUC = 0.9371**, **F1 = 0.8833**, Acc 98.94%, ROC-AUC 0.9930 |
| **B2** | Bonus | [Wine Review Scores](B2_Wine_Review_Scores/) *(Mixed)* | [`B2_notebook.ipynb`](B2_Wine_Review_Scores/B2_notebook.ipynb) | [`70177702_B2_Report.pdf`](B2_Wine_Review_Scores/report/70177702_B2_Report.pdf) | [`.tex`](B2_Wine_Review_Scores/report/source/70177702_B2_Report.tex) | [`data/README.md`](B2_Wine_Review_Scores/data/README.md) | **Done** | LightGBM (de-duplicated `N=119,955`): **RMSE = 1.4402**, **MAE = 1.1195**, **$R^2 = 0.7836$** |
| **B3** | Bonus | [Clothing Review Ratings](B3_Clothing_Review_Ratings/) *(Mixed)* | [`B3_notebook.ipynb`](B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [`70177702_B3_Report.pdf`](B3_Clothing_Review_Ratings/report/70177702_B3_Report.pdf) | [`.tex`](B3_Clothing_Review_Ratings/report/source/70177702_B3_Report.tex) | [`data/README.md`](B3_Clothing_Review_Ratings/data/README.md) | **Done** | Class-balanced LogReg: **Macro-F1 = 0.4925** (MAE 0.4377 stars); 3-class tier framing: **Acc 81.93%** (Macro-F1 0.6444) |
| **C1** | Bonus | [English→Urdu NMT](C1_English_Urdu_Translation/) *(Seq2Seq)* | [`C1_notebook.ipynb`](C1_English_Urdu_Translation/C1_notebook.ipynb) | [`70177702_C1_Report.pdf`](C1_English_Urdu_Translation/report/70177702_C1_Report.pdf) | [`.tex`](C1_English_Urdu_Translation/report/source/70177702_C1_Report.tex) | [`data/README.md`](C1_English_Urdu_Translation/data/README.md) | **Done** | BiGRU+Bahdanau (Beam `k=4`): **2.50 sacreBLEU** (`15.61` chrF); Pretrained MarianMT: **26.56 sacreBLEU** (`43.94` chrF) |
| **C2** | Bonus | [BBC News Summarisation](C2_News_Summarisation/) *(Seq2Seq)* | [`C2_notebook.ipynb`](C2_News_Summarisation/C2_notebook.ipynb) | [`70177702_C2_Report.pdf`](C2_News_Summarisation/report/70177702_C2_Report.pdf) | [`.tex`](C2_News_Summarisation/report/source/70177702_C2_Report.tex) | [`data/README.md`](C2_News_Summarisation/data/README.md) | **Done** | Fine-tuned t5-small (Beam `k=4`): **ROUGE-1 = 21.93**, **ROUGE-2 = 4.09**, **ROUGE-L = 16.54** (Lead-1: 16.19 / 1.59 / 11.95; BiGRU: 11.09 / 0.90 / 9.45) |
| **C3** | **Graded (Pool C)** | [Image Captioning](C3_Image_Captioning/) *(Image→Text)* | [`C3_notebook.ipynb`](C3_Image_Captioning/C3_notebook.ipynb) | [`70177702_C3_Report.pdf`](C3_Image_Captioning/report/70177702_C3_Report.pdf) | [`.tex`](C3_Image_Captioning/report/source/70177702_C3_Report.tex) | [`data/README.md`](C3_Image_Captioning/data/README.md) | **Done** | Frozen ResNet-50 Merge LSTM (Beam `k=3`): **BLEU-4 = 20.93**, **BLEU-1 = 60.44** |

---

## Reproducibility & Environment Setup

All nine notebooks (`A1`–`A3`, `B1`–`B3`, `C1`–`C3`) were executed end-to-end top-to-bottom with `SEED = 42` and all cell outputs saved. Task `C2` was executed in staged runs on a CPU-only VM (see the C2 notebook CPU Adaptation note and report Limitations). Raw datasets and checkpoints (> 50 MB) are excluded via [`.gitignore`](.gitignore).

**Environment:** Python `3.11.17` (`ai-lab` Conda environment) for `A1`–`A3`, `B1`–`B3`, `C1` and `C3`; CPU-only VM for `C2`. `SEED = 42` throughout.

1. **Create and activate the environment:**
   ```bash
   conda create -n ai-lab python=3.11 -y
   conda activate ai-lab
   pip install -r requirements.txt
   ```
2. **Download datasets:** Follow the instructions in each task's `data/README.md` (`ucimlrepo` for A1–A3, Kaggle CLI/API for B1–B3 & C3, Hugging Face `datasets` for C1 & C2).
3. **Run any notebook top-to-bottom:**
   ```bash
   jupyter nbconvert --to notebook --execute --inplace <TaskFolder>/<TaskID>_notebook.ipynb
   ```
4. **AI Use Disclosure:** See [`AI_DISCLOSURE.md`](AI_DISCLOSURE.md) and the *AI Use Disclosure* section in each task PDF report.

---

## Status

All nine tasks (`A1`–`A3`, `B1`–`B3`, `C1`–`C3`) are now **complete** (executed notebooks with saved outputs, visual figures, IEEE 2-page double-column `.tex` + `.pdf` reports). Task C2 was finished by Muse on a CPU-only VM with a documented reduced training run (see the C2 notebook CPU Adaptation note and report Limitations): fine-tuned t5-small reached ROUGE-1 **21.93**, ROUGE-2 **4.09**, ROUGE-L **16.54** on the 1,000-article test set. The repository is Public.
