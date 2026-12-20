# Duy Huynh Huu

**Data Science undergraduate · Ho Chi Minh City University of Technology (HCMUT), VNU-HCM**

I'm curious about many corners of AI and still exploring where I want to go deeper. I like the math behind machine learning (linear algebra, probability, optimisation) and seeing how it holds up on real, messy data.

**Open to undergraduate research opportunities.**

---

### Foundations

- **GPA:** 3.9 / 4.0
- **Coursework:** Probability & Statistics, Numerical Methods for Data Science
- **Scholarships:**
  - Academic Excellence Scholarship, HCMUT (Semester 1, 2025–2026)
  - Vietnamese Government Scholarship for Key Science & Technology Fields (Decree 179/2026/ND-CP)

---

### Where I am now

- **Learned along the way:** machine learning and deep learning fundamentals, picked up hands-on while building a radar fall detector for the ABC Challenge 2027 (below).
- **Currently learning:** Natural Language Processing, with a focus on **multilingual NLP**.

---

### Publication

**Duy Huynh Huu**\*, Tai Nguyen Thanh, Khanh An Vuong Quoc, Tiep Nguyen Cong, Dai Le Xuan.
*When Did the Fall Happen? Temporal Fall Localization in Continuous UWB Radar.*
International Journal of Activity and Behavior Computing (IJABC), ABC 2027 UWB-FallTrack Challenge, 2027. **Accepted.**
<sub>\* First and corresponding author.</sub>

---

### Featured project

#### [UWB-FallTrack](https://github.com/Sora-Huynh/UWB-FallTrack): temporal fall localisation from ultra-wideband radar
*ABC Challenge 2027, UWB FallTrack task · Team lead of 4 students · Supervisor: Dr. Dai Le Xuan · Oct – Dec 2026*

Detects falls in continuous, unsegmented streams from three UWB radars (50 Hz, 368 range values per frame) and predicts when each fall starts and ends.

- **Signal processing:** repeated-frame interpolation, background removal (frame difference, EMA residual), I/Q amplitude and range pooling.
- **Model:** a three-layer detector. LightGBM proposes candidate events from 142 handcrafted features, a 1-D CNN ensemble verifies them, and LightGBM regressors refine the boundaries.
- **Evaluation:** leave-one-stream-out cross-validation with the official evaluator. **Mean event F1 = 0.877** on held-out validation streams (tIoU 0.1 / 0.3 / 0.5).
- **My role:** designed the preprocessing and the three-layer model, built the end-to-end submission pipeline, and coordinated the team's work through branches and pull requests.

---

### Course project

#### [Matrix Factorisation-Based Recommender System: Comparing Numerical Methods](https://sora-huynh.github.io/mf-recsys/)
*Numerical Methods for Data Science (AS2069) · Team lead of 7 students · Fall 2026* · [Code](https://github.com/Sora-Huynh/mf-recsys) · [Report](https://sora-huynh.github.io/mf-recsys/)

- Compared truncated SVD, ALS (Cholesky-based) and SGD for rating prediction on MovieLens-1M (1M ratings, 95.5% sparse); the best model (ALS) cut test RMSE from 1.117 (global mean) to **0.855**.
- **My role:** led the team, built the data pipeline (train/val/test split, sparse CSR storage), and wrote the sparse-matrix theory, preprocessing and overall comparison chapters of the report.

---

### Toolbox

| | |
|---|---|
| **Languages** | Python, C++, R, LaTeX |
| **ML** | PyTorch, scikit-learn, LightGBM, XGBoost |
| **Scientific computing** | NumPy, SciPy, pandas, Numba |
| **Visualisation & writing** | Matplotlib, Seaborn, TikZ / pgfplots |
| **Workflow** | Git & GitHub, pytest, Google Colab |

---

### Contact

📧 [duy.huynhsora@hcmut.edu.vn](mailto:duy.huynhsora@hcmut.edu.vn)
