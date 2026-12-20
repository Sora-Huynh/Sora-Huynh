## Hi, I'm Duy 👋

Second-year Data Science student at **Ho Chi Minh City University of Technology (HCMUT), VNU-HCM**.

I like the math behind machine learning (linear algebra, probability, optimisation) and seeing how it holds up on real, messy data, especially sensor signals and time series.

### 🔬 Featured project

**[UWB-FallTrack](https://github.com/Sora-Huynh/UWB-FallTrack)**: team entry for the *ABC Challenge 2027, UWB FallTrack* task. It finds falls in continuous, unsegmented streams from three ultra-wideband radars (50 Hz, 368 range values per frame) and predicts when each fall starts and ends.

- **Preprocessing:** repeated-frame interpolation, background removal (frame difference and EMA residual), I/Q amplitude and range-bin pooling into six input channels.
- **Three-layer detector:** a LightGBM frame classifier on 142 handcrafted features proposes candidates, an ensemble of 1-D CNNs verifies them, and two LightGBM regressors refine the start and end times.
- **Evaluation:** leave-one-stream-out cross-validation and the official evaluator; mean event F1 of **0.877** on the validation streams (tIoU 0.1 / 0.3 / 0.5).
- **Reproducibility:** fixed seeds, saved checkpoints and unit tests.

### 🛠️ Tools I use

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

LightGBM · XGBoost · Matplotlib · Seaborn · TikZ & pgfplots · Google Colab

### 📫 Reach me

[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:duy.huynhsora@hcmut.edu.vn)
