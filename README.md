# Image Processing Course — Spring 2025–2026

**Central Asian University**  
**Instructor / author:** Behnam Kiani

---

## Overview

This repository is a working archive for the **Digital Image Processing (DIP)** course. Most material is organized **by week** as **Jupyter notebooks** (`.ipynb`), with supplementary **Python scripts** in some labs. Topics progress from fundamentals (reading images, grayscale, color spaces, cropping) through enhancement and filtering, morphology, segmentation, and applied exercises (for example preprocessing challenges and object counting).

> **Note:** This checkout does **not** include a root-level `requirements.txt` or centralized dependency lockfile. Weeks may reference **OpenCV**, **NumPy**, **Matplotlib**, and **Jupyter**; optional use of **scikit-image** or other packages may appear inside specific notebooks.

---

## Tools and libraries

Typical environments use:

| Tool | Role |
|------|------|
| **Python 3.x** | Language |
| **Jupyter Notebook / JupyterLab** | Notebooks |
| **OpenCV (`cv2`)** | Reading/writing images, classic CV operations |
| **NumPy** | Arrays and numerical ops |
| **Matplotlib** | Plotting and visualization |

Install a minimal stack (adjust versions as needed):

```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install jupyter numpy opencv-python matplotlib
```

Then open Jupyter from the repository root:

```bash
jupyter lab
```

---

## Repository layout (by week)

| Folder | Highlights (from filenames and local docs) |
|--------|---------------------------------------------|
| **Week 01** | OpenCV basics, image reading/writing concepts, notebooks without/with OpenCV, student assignment notebooks on image reading |
| **Week 02** | Intro notebooks, reading/writing/displaying images, grayscale, cropping, color spaces |
| **`Week 3 /`** | Assignment notebook (DIP Week 02 template), Lab 3 notebook |
| **Week 4** | Lab notebooks (`lab4`, Week 04 Lab 01/02 variants), enhancement scripts — gamma correction & contrast stretching; local `README.md`, `LAB4_REPORT.md`; includes a **`Week 4/.venv`** (local environment — usually excluded from sharing or recreated locally) |
| **Week 5** | Histogram lab, Week 05 Lab 02, Week 04 image processing assignment notebook |
| **Week 6** | `lab6.ipynb`; **Lab 2** — **Smart Filter Selector** (`smart_filter_selector.py`), demo app (`smart_filter_app.py`), `Lab_06,_Session_02.ipynb`; see **`Week 6/Lab 2/SMART_FILTER_README.md`** and **`RUN_APP_INSTRUCTIONS.md`** |
| **Week 7** | Week 07 session notebook (copy) |
| **Week 8** | `Week_08,_01.ipynb` |
| **Week 9** | `week9.ipynb` |
| **Week 10** | Student version notebook; Lab 2 under `Lab 2/` (with `lab2.ipynb` and example outputs/workspace under `images/`) |
| **Week 11** | Morphology on binary images, image preprocessing tasks/challenges notebooks |
| **Week 12** | Morphology training notebook; Lab 2 `rice_counter.ipynb` |
| **Week 13** | Simple segmentation training notebook(s), local image techniques notebook, `simple_segmentation_training/results/` CSV export, helper `run_notebook_all.py`; `.vscode/` settings for that week |
| **Week 14** | Lab 01 folder mixes **documentation / internship-style** markdown and text artifacts (localization, modules, diary, work reports) — **not** central DIP notebooks; inspect only if relevant to your coursework |

Naming includes duplicate paths such as **`Week 4`** / **`Week 4/`** escapes and mirrored **`lab4-01_anfield`** trees; pick the notebook set your instructor designates as canonical.

---

## Notable standalone module: Smart Filter Selector (Week 6, Lab 2)

For API usage, runnable demos, and the menu-driven app, read:

- **`Week 6/Lab 2/SMART_FILTER_README.md`**
- **`Week 6/Lab 2/RUN_APP_INSTRUCTIONS.md`**
- **`Week 6/Lab 2/PROJECT_OVERVIEW.md`** / **`COMPLETION_SUMMARY.md`** (project narrative)

Supports uniform (box) and Gaussian smoothing with comparison and statistics helpers.

---

## Conventions and cleanup hints

1. **Checkpoints:** Several weeks contain **`.ipynb_checkpoints`** — Jupyter autosaves; safe to delete if you want a cleaner tree (they regenerate when notebooks run).
2. **Virtual environments:** Prefer your own **`venv`** at the repo root or per-week; **`Week 4/.venv`** is checked in here — consider recreating locally instead of relying on copied binaries.
3. **Week 14:** Treat as separate documentation unless your syllabus points there for DIP labs.

---

## License and course use

Course materials belong to **Central Asian University** and the credited instructor unless stated otherwise on individual files. Use only in line with your course academic-integrity policies.
