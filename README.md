# AI-101 ML Assignment: Three Data Modalities

| Field | Details |
|---|---|
| **Student Name** | `Ahmad` |
| **Roll Number** | `70177862` |
| **Section** | `[SECTION]` |
| **Course** | AI-101 Introduction to Artificial Intelligence (Fall 2026) |
| **Instructor** | Dr. Muhammad Awais, AI Architect, Department of Intelligent Systems, The University of Lahore |
| **Repository** | `https://github.com/[USERNAME]/AI101-ML-Assignment-70177862` |
| **Graded Tasks (1 per Pool)** | `[I WILL CHOOSE: A?, B?, C?]` |
| **Bonus Attempt (Other 6 Tasks)** | Yes — All 9 tasks (`A1`–`C3`) attempted for the all-nine-tasks bonus |

## Task Directory & Deliverables

| ID | Task Title | Modality | Notebook | Report PDF | Data Instructions | Status |
|---|---|---|---|---|---|---|
| **A1** | Breast Cancer Diagnosis | Numerical | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177862_A1_Report.pdf](A1_Breast_Cancer/report/70177862_A1_Report.pdf) | [data/README.md](A1_Breast_Cancer/data/README.md) | Executed & Report Ready |
| **A2** | Concrete Compressive Strength | Numerical | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177862_A2_Report.pdf](A2_Concrete_Strength/report/70177862_A2_Report.pdf) | [data/README.md](A2_Concrete_Strength/data/README.md) | Executed & Report Ready |
| **A3** | Dry Bean Variety Recognition | Numerical | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70177862_A3_Report.pdf](A3_Dry_Bean/report/70177862_A3_Report.pdf) | [data/README.md](A3_Dry_Bean/data/README.md) | Executed & Report Ready |
| **B1** | Fraudulent Job Postings Detection | Mixed | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177862_B1_Report.pdf](B1_Fake_Job_Postings/report/70177862_B1_Report.pdf) | [data/README.md](B1_Fake_Job_Postings/data/README.md) | Executed & Report Ready |
| **B2** | Wine Critic-Score Prediction | Mixed | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70177862_B2_Report.pdf](B2_Wine_Reviews/report/70177862_B2_Report.pdf) | [data/README.md](B2_Wine_Reviews/data/README.md) | Executed & Report Ready |
| **B3** | Clothing Review Star Rating | Mixed | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177862_B3_Report.pdf](B3_Clothing_Reviews/report/70177862_B3_Report.pdf) | [data/README.md](B3_Clothing_Reviews/data/README.md) | Executed & Report Ready |
| **C1** | English-to-Urdu Neural Machine Translation | Seq2Seq | [C1_notebook.ipynb](C1_EN_UR_Translation/C1_notebook.ipynb) | [70177862_C1_Report.pdf](C1_EN_UR_Translation/report/70177862_C1_Report.pdf) | [data/README.md](C1_EN_UR_Translation/data/README.md) | Executed & Report Ready |
| **C2** | Abstractive BBC News Summarisation (XSum) | Seq2Seq | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177862_C2_Report.pdf](C2_News_Summarisation/report/70177862_C2_Report.pdf) | [data/README.md](C2_News_Summarisation/data/README.md) | Executed & Report Ready |
| **C3** | Image Captioning (Flickr8k) | Seq2Seq | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177862_C3_Report.pdf](C3_Image_Captioning/report/70177862_C3_Report.pdf) | [data/README.md](C3_Image_Captioning/data/README.md) | Executed & Report Ready |

## How to Run

1. **Create and activate a Python 3.11 environment:**
   ```bash
   python3.11 -m venv venv
   # Windows:
   venv\Scripts\activate
   # Linux / macOS:
   source venv/bin/activate
   pip install -r requirements.txt
   ```
2. **Download datasets (never committed to GitHub):** Follow each task's `data/README.md` (`ucimlrepo` for A1–A3, Kaggle CLI for B1–B3 and C3, Hugging Face `datasets` for C1–C2).
3. **Run Pool A & Pool B notebooks locally:**
   ```bash
   jupyter nbconvert --to notebook --execute --inplace <TaskFolder>/<TaskID>_notebook.ipynb
   ```
4. **Run Pool C notebooks (C1, C2, C3):**
   - All three notebooks (`C1`, `C2`, `C3`) were executed end-to-end on real datasets (`OPUS-100 en-ur`, `EdinburghNLP/xsum`, `Flickr8k`) and also support optional faster execution on a free Colab/Kaggle T4 GPU (see [GPU_RUN_GUIDE.md](GPU_RUN_GUIDE.md)).
5. **Compile IEEE 2-column LaTeX reports:**
   ```bash
   cd <TaskFolder>/report/source
   pdflatex -output-directory=.. 70177862_<TaskID>_Report.tex
   pdflatex -output-directory=.. 70177862_<TaskID>_Report.tex
   ```

## Disclosure & Audit Notes
- Full AI tool disclosure is documented in [AI_DISCLOSURE.md](AI_DISCLOSURE.md) and at the end of every report.
- Every dataset file and model checkpoint (`> 50 MB`) is excluded via `.gitignore`.
