# AI-101 ML Assignment — Phase 1 Audit (`AUDIT.md`)

**Student:** Ahmad | **Roll No.:** `70177862` | **Section:** `[SECTION]`  
**Repository:** `https://github.com/[USERNAME]/AI101-ML-Assignment-70177862`  
**Course:** AI-101 Introduction to Artificial Intelligence (Fall 2026), University of Lahore — Dr. Muhammad Awais  
**Audit Date:** 2026-12-06

---

## 1. Full Workspace Tree (Pre-Fix Snapshot)

```text
assgn ml ahmad/
├── .git/                                      (42 existing commits covering A1–C1; NO datasets committed)
├── .gitignore                                 (covers **/data/*, *.pt, *.h5, *.pkl, venv/, LaTeX build files)
├── README.md                                  (WRONG roll no 7017782, name "Ahmad Raza", wrong links/graded placeholder)
├── AI_DISCLOSURE.md                           (WRONG roll no 7017782, name "Ahmad Raza"; C2/C3 pending)
├── requirements.txt                           (complete base list; verify all Pool C deps like arabic-reshaper/python-bidi)
├── A1_Breast_Cancer/
│   ├── A1_notebook.ipynb                      (22 cells; 12/12 code executed [1..12], 0 errors, outputs saved)
│   ├── data/README.md
│   ├── figures/                               (6 PNGs: fig1, fig1b, fig2, fig2b, fig3, fig4)
│   └── report/
│       ├── 7017782_A1_Report.pdf              (2 pages IEEE 2-col; WRONG roll no in filename & header)
│       └── source/7017782_A1_Report.tex
├── A2_Concrete_Strength/
│   ├── A2_notebook.ipynb                      (19 cells; 9/9 code executed [1..9], 0 errors, outputs saved)
│   ├── data/ (README.md + gitignored concrete_uci_165.csv)
│   ├── figures/                               (5 PNGs: fig1, fig1b, fig2, fig3, fig4)
│   └── report/
│       ├── 7017782_A2_Report.pdf              (2 pages IEEE 2-col; WRONG roll no in filename & header)
│       └── source/7017782_A2_Report.tex
├── A3_Dry_Bean/
│   ├── A3_notebook.ipynb                      (20 cells; 10/10 code executed [1..10], 0 errors, outputs saved)
│   ├── data/ (README.md + gitignored dry_bean_uci_602.csv)
│   ├── figures/                               (5 PNGs: fig1, fig1b, fig1c, fig2, fig3)
│   └── report/
│       ├── 7017782_A3_Report.pdf              (2 pages IEEE 2-col; WRONG roll no in filename & header)
│       └── source/7017782_A3_Report.tex
├── B1_Fake_Job_Postings/
│   ├── B1_notebook.ipynb                      (20 cells; 10/10 code executed [1..10], 0 errors, outputs saved)
│   ├── data/ (README.md + gitignored fake_job_postings.csv [50.06 MB])
│   ├── figures/                               (3 PNGs: fig1, fig2, fig3)
│   └── report/
│       ├── 7017782_B1_Report.pdf              (2 pages IEEE 2-col; WRONG roll no in filename & header)
│       └── source/7017782_B1_Report.tex
├── B2_Wine_Reviews/
│   ├── B2_notebook.ipynb                      (19 cells; 9/9 code executed [1..9], 0 errors, outputs saved)
│   ├── data/ (README.md + gitignored winemag-data-130k-v2.csv [52.91 MB])
│   ├── figures/                               (4 PNGs: fig1, fig1b, fig2, fig3)
│   └── report/
│       ├── 7017782_B2_Report.pdf              (2 pages IEEE 2-col; WRONG roll no in filename & header)
│       └── source/7017782_B2_Report.tex
├── B3_Clothing_Reviews/
│   ├── B3_notebook.ipynb                      (19 cells; 9/9 code executed [1..9], 0 errors, outputs saved)
│   ├── data/ (README.md + gitignored Womens Clothing E-Commerce Reviews.csv [8.48 MB])
│   ├── figures/                               (2 PNGs: fig1, fig2)
│   └── report/
│       ├── 7017782_B3_Report.pdf              (2 pages IEEE 2-col; WRONG roll no in filename & header)
│       └── source/7017782_B3_Report.tex
├── C1_EN_UR_Translation/
│   ├── C1_notebook.ipynb                      (16 cells; 6/6 code executed [1..6], 0 errors, outputs saved)
│   ├── data/README.md
│   ├── figures/                               (4 PNGs: fig1, fig2, fig3, fig4)
│   └── report/
│       ├── 70177862_C1_Report.pdf             (2 pages IEEE 2-col; correct roll no in filename)
│       └── source/70177862_C1_Report.tex
├── C2_News_Summarisation/
│   ├── C2_notebook.ipynb                      (UNCOMMITTED; CPU-only tiny-subset run: 4k/400 train, M1 collapsed)
│   ├── data/README.md
│   ├── figures/                               (2 PNGs from old CPU run)
│   └── report/source/                         (EMPTY — no .tex or .pdf)
└── C3_Image_Captioning/
    ├── data/                                  (EMPTY — missing README.md)
    ├── figures/                               (EMPTY)
    └── report/source/                         (EMPTY — no notebook, no report)
```

---

## 2. Environment & Hardware Audit (Current Machine)

- **GPU:** None — `Intel(R) UHD Graphics 730` integrated GPU only (no NVIDIA/CUDA GPU). Therefore **C2 and C3 full training MUST be run on Google Colab or Kaggle T4 GPU** (we will build complete, portable notebooks, smoke-test them locally on a tiny subset to prove error-free end-to-end execution, and provide exact step-by-step T4 GPU instructions before filling real results into the C2 and C3 reports).
- **Python:** Only Python `3.14.7` (`py.exe`) currently installed globally with no ML packages. Python 3.11 is recommended per Section 5.1.
- **Git & LaTeX:** `git` and `pdflatex`/`xelatex`/`tectonic` are not currently on `PATH` on this machine (`.git/` folder exists from the previous laptop with 42 honest commits for A1–C1; zero dataset CSVs are tracked in `.git/index`).

---

## 3. Per-Task Audit Matrix

| Task | Status | Notebook Execution & Leakage | Commits (≥5 req.) | Key Findings & Required Fixes |
|---|---|---|---|---|
| **A1** Breast Cancer | **PARTIAL** | 12/12 executed `[1..12]`, `SEED=42`, zero leakage (`StandardScaler` in `Pipeline`, 5-fold Stratified CV, OOF threshold calibration, train-only collinearity pruning). All EDA, 4 models + dummy, tuning, threshold study (recall 0.9762 at $\tau=0.140$, precision cost 14.58 pp), importance & pruning done. | 6 (OK) | 1. Wrong report filename `7017782_A1_Report.pdf/.tex` → rename/recompile as `70177862_A1_Report.pdf/.tex` (move old to `_old/`).<br>2. Header & notebook Cell 0 say `Ahmad Raza`, `7017782`, `[YOUR SECTION]`, `[YOUR GITHUB USERNAME]` → exact details (`Ahmad`, `70177862`, `[SECTION]`, `[USERNAME]`, `AI101-ML-Assignment-70177862`).<br>3. Standardize AI Use Disclosure in notebook & `.tex` (explicit Antigravity + Gemini model, touched cells/sections, user verification placeholder, exact closing sentence). |
| **A2** Concrete Strength | **PARTIAL** | 9/9 executed `[1..9]`, `SEED=42`, zero leakage (80/20 split, 5-fold KFold CV, `Pipeline`). All EDA (age skew 3.27, correlations, scatter vs age & W/C), engineered features (`Water/Cement`, `log(Age)`) compared with/without on all 5 models (Linear, Poly+Ridge, RF, GB, MLP), residual & age-band error analysis, permutation importance done. | 5 (OK) | 1. Wrong report filename `7017782_A2_Report.pdf/.tex` → `70177862_A2_Report.pdf/.tex` (move old to `_old/`).<br>2. Fix header & notebook Cell 0 student metadata & repo URL.<br>3. Standardize AI Use Disclosure in notebook & `.tex`. |
| **A3** Dry Bean | **PARTIAL** | 10/10 executed `[1..10]`, `SEED=42`, zero leakage (stratified 70/15/15 split, `StandardScaler` & `PCA` inside `Pipeline`). All EDA (class counts, top-5 ANOVA boxplots, 16×16 corr matrix, 2-D PCA), 4 models (LR, SVM RBF, RF, MLP), `class_weight=None` vs `'balanced'` for 3 models, val tuning, PCA sweep ($k=2,4,8,16$), 7×7 CM, per-class metrics, confusion analysis done. | 5 (OK) | 1. Wrong report filename `7017782_A3_Report.pdf/.tex` → `70177862_A3_Report.pdf/.tex` (move old to `_old/`).<br>2. Fix header & notebook Cell 0 student metadata & repo URL.<br>3. Standardize AI Use Disclosure in notebook & `.tex`. |
| **B1** Fake Job Postings | **PARTIAL** | 10/10 executed `[1..10]`, `SEED=42`, zero leakage (`ColumnTransformer` fitted on `X_train` only, thresholds chosen on val split). All EDA (missingness %, class balance, length per class, fraud rate by logo & employment type), structured + 20k 1–2g TF-IDF, Dummy + 4 models (LR, LinearSVC, RF, LightGBM) with `class_weight='balanced'`, structured vs text vs combined ablation, PR curves, CM, fraud indicators & 3 false positives done. | 5 (OK) | 1. Wrong report filename `7017782_B1_Report.pdf/.tex` → `70177862_B1_Report.pdf/.tex` (move old to `_old/`).<br>2. Fix header & notebook Cell 0 student metadata & repo URL.<br>3. Explicitly state CC0 Public Domain licence in Report Section 3.<br>4. Standardize AI Use Disclosure in notebook & `.tex`. |
| **B2** Wine Reviews | **PARTIAL** | 9/9 executed `[1..9]`, `SEED=42`, zero leakage (exact full-row + description de-duplication **before** 80/10/10 split: 129,971 → 119,955; `ColumnTransformer` on `X_train`). All EDA, Mean + Ridge + LinearSVR + LightGBM across all 3 ablations, residual plot, MAE per points band (80–84, 85–89, 90–94, 95–100) + extreme 80–82/95+, Ridge word coefs, controlled un-deduplicated leakage test (12.12% verbatim test-in-train overlap) done. | 5 (OK) | 1. Wrong report filename `7017782_B2_Report.pdf/.tex` → `70177862_B2_Report.pdf/.tex` (move old to `_old/`).<br>2. Fix header & notebook Cell 0 student metadata & repo URL.<br>3. Standardize AI Use Disclosure in notebook & `.tex`. |
| **B3** Clothing Reviews | **PARTIAL** | 9/9 executed `[1..9]`, `SEED=42`, zero leakage (`Recommended IND` strictly dropped & verified; 845 empty reviews dropped → 22,641; stratified 70/15/15 split). All EDA, 3 families (LR, LinearSVC, LightGBM) × 2 (`None` vs `'balanced'`), ablation, 3-class re-framing, 5×5 & 3×3 CMs, ordinal MAE, per-class recall, adjacent error counts & 3 concrete misclassified reviews done. | 5 (OK) | 1. **Notebook Cell 18 Conclusion inaccuracy:** claims Combined achieved strongest accuracy, whereas Text-Only slightly beat Combined (0.6597 vs 0.6535 Acc; 0.4867 vs 0.4804 Macro-F1; `.tex` report already accurate). Fix notebook Cell 18.<br>2. Wrong report filename `7017782_B3_Report.pdf/.tex` → `70177862_B3_Report.pdf/.tex` (move old to `_old/`).<br>3. Fix header & notebook Cell 0 student metadata & repo URL.<br>4. Standardize AI Use Disclosure in notebook & `.tex`. |
| **C1** EN→UR Translation | **PARTIAL** | 6/6 executed `[1..6]` on CPU (`i5-8250U`), `SEED=42`, zero leakage. Cleaning funnel (753,913 → 431,215 → 50,000 train, 2k val, 2k test), 8k SentencePiece BPE vs word OOV, Bi-GRU + Luong attention (6 epochs, 2,064.1s), greedy vs beam $k=4$, MarianMT on 2k test, sacreBLEU/chrF, loss curves, length-bucket BLEU, 2 attention heatmaps, 10 RTL Urdu examples, contamination & error diagnostics all present. | 5 (OK) | 1. **Notebook Cell 14 Conclusion contradicts outputs:** claims beam $k=4$ outperformed greedy, whereas Greedy BLEU=1.39/chrF=12.40 > Beam $k=4$ BLEU=1.13/chrF=10.59 (report already explains this accurately). Fix Cell 14.<br>2. **Portability bug:** hardcoded `D:\temp`, `D:\ai101_data\...`, `C:\Windows\Fonts\tahoma.ttf` will crash on machines without `D:` drive or Linux/Colab. Make paths & font discovery portable.<br>3. **Report `.tex` issues:** fix `Ahmad Raza` → `Ahmad`, `[SECTION]`, `[USERNAME]`; add URL & licence in Sec. 3; rename Sec. 5.2 to `Data Split Approach`; add explicit `6.1 Results` and `6.2 Analysis` subheadings; fix incomplete AI Use Disclosure (missing assisted-parts list & mandatory closing sentence).<br>4. Fix notebook Cell 0 roll no (`7017782` → `70177862`) & add AI Use Disclosure markdown cell.<br>5. *(Optional GPU boost)* CPU-trained Model 1 ran 6 epochs (BLEU 1.39); genuine & reported honestly, though re-running on T4 GPU for 15–20 epochs would raise scratch BLEU. |
| **C2** News Summarisation (XSum) | **PARTIAL / INCOMPLETE (CPU-SUBSAMPLED)** | Uncommitted `C2_notebook.ipynb` ran on old CPU with **severe subsampling** (`4,000` train for M1 → collapsed to `"A of the of the..."` 91.9% repetition; only **`400` train articles** for `t5-small` instead of 20,000!), hardcoded `D:\` paths, merged markdown headings, no per-epoch checkpointing for `t5-small`, no `t5-small` val loss, no truncation-cost ROUGE comparison, **no report** (`.tex`/`.pdf`), and **0 git commits**. | 0 (NEED ≥5) | 1. Archive old CPU run (`C2_notebook.ipynb` + 2 PNGs) to `_old/C2_old_cpu_run/`.<br>2. Build clean, portable, GPU-ready `C2_notebook.ipynb` from scratch matching all spec requirements: 20k/1k/1k seeded XSum splits; length mean/median/p95, compression ratio, novel bigrams %; Lead-1 baseline; Model 1 Bi-GRU/LSTM + attention (src ~400, tgt ~40, early stopping, per-epoch checkpoints); Model 2 fine-tuned `t5-small` (2–3 epochs on full 20k train, val loss + per-epoch checkpoints, beam search `no_repeat_ngram_size=3`); ROUGE-1/2/L, avg gen length, loss curves, truncation-cost analysis (≤400 vs >400 words), 5 examples, 20 M2 summaries printed for hallucination audit, exact report headings.<br>3. Smoke-test locally on tiny subset to prove error-free code; provide step-by-step Kaggle/Colab T4 GPU run instructions.<br>4. Wait for real GPU outputs before filling results in `70177862_C2_Report.tex/.pdf`.<br>5. Make ≥5 honest git commits. |
| **C3** Image Captioning (Flickr8k) | **MISSING** | Empty directory — no notebook, no `data/README.md`, no figures, no report, 0 commits. | 0 (NEED ≥5) | 1. Create `data/README.md` for Kaggle `adityajn105/flickr8k`.<br>2. Build `C3_notebook.ipynb` completely from scratch per spec: split **by image** 6,000/1,000/1,091 (`SEED=42`); caption stats + vocab before/after min-freq 5 (fit on train only); frozen ImageNet CNN cached features; Model 1 Merge architecture (ResNet-50 + dense + embedding + LSTM); Model 2 variation (EfficientNet-B0 backbone or spatial attention); per-epoch checkpoints + early stopping; greedy vs beam $k=3$ and $k=5$ for both models; Corpus BLEU-1..4 against all 5 references; loss curves; distinct-word count; 6 examples (3 good, 3 poor) with images; error analysis diagnostics.<br>3. Smoke-test locally on tiny synthetic/mini subset; provide step-by-step Kaggle/Colab T4 GPU run instructions.<br>4. Wait for real GPU outputs before filling results in `70177862_C3_Report.tex/.pdf`.<br>5. Make ≥5 honest git commits. |

---

## 4. Duplicate / Obsolete Files Identified (To Move to `_old/`, Never Deleted Directly)

1. `A1_Breast_Cancer/report/7017782_A1_Report.pdf` & `source/7017782_A1_Report.tex` (wrong 7-digit roll number)
2. `A2_Concrete_Strength/report/7017782_A2_Report.pdf` & `source/7017782_A2_Report.tex` (wrong 7-digit roll number)
3. `A3_Dry_Bean/report/7017782_A3_Report.pdf` & `source/7017782_A3_Report.tex` (wrong 7-digit roll number)
4. `B1_Fake_Job_Postings/report/7017782_B1_Report.pdf` & `source/7017782_B1_Report.tex` (wrong 7-digit roll number)
5. `B2_Wine_Reviews/report/7017782_B2_Report.pdf` & `source/7017782_B2_Report.tex` (wrong 7-digit roll number)
6. `B3_Clothing_Reviews/report/7017782_B3_Report.pdf` & `source/7017782_B3_Report.tex` (wrong 7-digit roll number)
7. `C2_News_Summarisation/C2_notebook.ipynb`, `figures/fig1_eda_xsum.png`, `figures/fig2_loss_and_rouge.png` (uncommitted CPU-only subsampled run with 400-article T5 training and collapsed M1; archive to `_old/C2_old_cpu_run/` before building the full GPU-ready C2 notebook)

---

## 5. Repo-Level Documentation & Hygiene Fixes

1. **`README.md`:** Fix student name (`Ahmad`), roll no (`70177862`), section (`[SECTION]`), GitHub URL (`https://github.com/[USERNAME]/AI101-ML-Assignment-70177862`), graded tasks placeholder (`[I WILL CHOOSE: A?, B?, C?]`), all 9 report PDF links (`70177862_<TaskID>_Report.pdf`), and honest status of GPU-pending tasks (`C2`, `C3`).
2. **`AI_DISCLOSURE.md`:** Fix student metadata (`Ahmad`, `70177862`, `[SECTION]`, `[USERNAME]`), explicitly name Antigravity and the Gemini model used, list assisted notebook cells/report sections per task, include user verification placeholder line, and end with the exact mandatory responsibility sentence.
3. **`requirements.txt`:** Ensure all packages used across A1–C3 (including `arabic-reshaper`, `python-bidi`, `pyarrow`, `tqdm`, `kagglehub` if used) are listed cleanly for Python 3.11.
4. **`.gitignore`:** Keep datasets (`**/data/*` except `data/README.md`), large models (`*.pt`, `*.pth`, `*.h5`, `*.pkl`), `venv/`, and `_old/` excluded as appropriate (or verify `_old/` is ignored so old duplicate PDFs don't bloat the submission repo!).
