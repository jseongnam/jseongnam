<!-- research-overview:start -->
## Research publications

**4 papers** · **2 accepted by IEEE Access** (one published) · **2 under review**

| Paper | Status | Code |
|---|---|---|
| [A Root Prediction System for Single-Variable Equations With Existing Taylor Polynomials](https://doi.org/10.1109/ACCESS.2026.3697368) | IEEE Access · Published | [Repository](https://github.com/jseongnam/single-variable-root-prediction) |
| [Residual-Verified Global Neural Warm Starts for Evaluation-Efficient Scalar Root Finding](https://doi.org/10.1109/ACCESS.2026.3756405) | IEEE Access · Accepted | [Repository](https://github.com/jseongnam/Residual_Verified_Neural_Warmstart) |
| [Hybrid Deep Learning and Newton Refinement: A Baseline-Aware Correction Framework for Nonlinear Pipe-Flow Equations](https://www.researchsquare.com/article/rs-11211693/v1) | Under review · Research Square preprint | [Repository](https://github.com/jseongnam/Colebrook) |
| Cycle-Aware Pose Classification of Repetitive Actions with Video-Level Probability Aggregation | Signal, Image and Video Processing · Under review | [Repository](https://github.com/jseongnam/skeleton-action-recognition) |

### Current work: neural warm starts for coupled pipe flow

My first two papers studied root finding for single-variable equations. In this work, I extend that question to two parallel pipes: how should a fixed total flow divide between the branches so that their head losses agree?

Starting from a physical estimate, a neural network adjusts the flow split in logit space and predicts a correction to each branch’s friction state. Newton refinement then solves the coupled equations. The study compares four neural architectures with classical initializers and measures both the starting residual and the number of Newton steps needed.

[![Coupled pipe-flow correction and Newton refinement](https://raw.githubusercontent.com/jseongnam/Colebrook/main/docs/figures/01-framework.png)](https://github.com/jseongnam/Colebrook/blob/main/docs/figures/01-framework.pdf)

### Recognizing repetitive actions from pose cycles

How much does one repetition tell us about the action in a video? We extract 17 body keypoints, detect candidate cycles from arm and leg motion, and classify each cycle with a temporal convolutional network. Pooling the cycle predictions gives one action label per video.

On the same 152 RepCount-A test videos, the directly trained ten-class Cycle-TCN achieved 83.49% mean accuracy across ten seeds. The whole-video TCN achieved the higher macro F1, highlighting a difference between overall accuracy and performance across action classes.

[![Pose extraction, cycle classification and video-level aggregation](assets/pose/framework.png)](assets/pose/framework.pdf)

[Code and qualitative examples](https://github.com/jseongnam/skeleton-action-recognition)

<!-- research-overview:end -->
# Seokjun Jeong
<p align="center">
  <img src="./graphical_abstract.jpg" alt="Hybrid Neural-Numerical AI Systems" width="100%">
</p>
**AI Research Engineer | Scientific Machine Learning | Neural Numerical Methods**

I design hybrid neural-numerical AI systems that combine mathematical representations, neural prediction/correction models, and classical numerical validation to solve nonlinear scientific and engineering problems reliably.

<p>
  <a href="https://doi.org/10.1109/ACCESS.2026.3697368">
    <img src="https://img.shields.io/badge/IEEE%20Access-Early%20Access-blue?style=flat-square">
  </a>
  <a href="https://github.com/jseongnam/taylor-root-prediction">
    <img src="https://img.shields.io/badge/Official%20Repo-taylor--root--prediction-black?style=flat-square&logo=github">
  </a>
  <img src="https://img.shields.io/badge/Research-Scientific%20ML-green?style=flat-square">
  <img src="https://img.shields.io/badge/Focus-Neural%20Numerical%20Methods-purple?style=flat-square">
</p>

---

## Research Identity

My research focuses on **hybrid neural-numerical AI systems**.

Rather than replacing classical numerical solvers with neural networks, I use neural models as:

- interval localization modules
- root/correction predictors
- warm-start generators
- residual-validated decision components

The final goal is to improve prediction, initialization, correction, and computational efficiency while preserving mathematical reliability.

---

## Selected Publications

### A Root Prediction System for Single-Variable Equations with Existing Taylor Polynomials  
**IEEE Access, Early Access, 2026**  
DOI: [10.1109/ACCESS.2026.3697368](https://doi.org/10.1109/ACCESS.2026.3697368)  
Code: [taylor-root-prediction](https://github.com/jseongnam/taylor-root-prediction)

### Hybrid Deep Learning and Newton Refinement: A Baseline-Aware Correction Framework for Nonlinear Pipe-Flow Equations  
**SCI manuscript under review**

---

## Representative Project

### Taylor Root Prediction

Official implementation of the IEEE Access paper on Taylor coefficient-based neural root prediction.

Core components:

- Transformer-based interval localization
- 25th-order local Taylor representation
- coefficient-based neural root regression
- multi-candidate prediction
- residual/domain/stability validation
- baseline comparison and failure analysis

Repository: [github.com/jseongnam/taylor-root-prediction](https://github.com/jseongnam/taylor-root-prediction)

---

## Technical Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/Transformer-000000?style=flat-square">
  <img src="https://img.shields.io/badge/LSTM%20%2F%20GRU-4B8BBE?style=flat-square">
  <img src="https://img.shields.io/badge/Numerical%20Analysis-2E8B57?style=flat-square">
  <img src="https://img.shields.io/badge/Scientific%20ML-6A5ACD?style=flat-square">
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
</p>

---

## Research Keywords

`Scientific ML` · `Neural Numerical Methods` · `Root Finding` · `Taylor Series` · `Residual Validation` · `Newton Refinement` · `Computer Vision` · `Action Recognition`

---

## Contact

Email: wjdtjrwns1109@gmail.com  
GitHub: [jseongnam](https://github.com/jseongnam)

<!-- ieee-access-publications -->
## IEEE Access Publications

My research combines neural networks with numerical methods for solving nonlinear equations. These two papers explore where a learned prediction can help a solver and how to check the root it returns.

### A Root Prediction System for Single-Variable Equations With Existing Taylor Polynomials

**Seokjun Jeong and Yoosoo Oh · IEEE Access · Published, 2026**

When a Taylor polynomial is already available for a single-variable equation, can it help predict a root? This work uses the polynomial representation to propose candidate roots and evaluates the residual in the original equation to assess each prediction.

[Read the paper](https://doi.org/10.1109/ACCESS.2026.3697368) · [View code](https://github.com/jseongnam/single-variable-root-prediction)

### Residual-Verified Global Neural Warm Starts for Evaluation-Efficient Scalar Root Finding

**Seokjun Jeong and Yoosoo Oh · IEEE Access · Accepted, 2026**

This work studies how to choose a starting point for Newton's method directly from a symbolic equation. A neural model proposes a center, safeguarded Newton iterations refine it, and a separate evaluation checks whether the final residual is at most `1e-10`.

On the independent affine-proposal distribution, the learned initializer reduced the mean number of function evaluations from 17.1107 to 14.2385 across five training seeds, a **16.79% reduction** relative to rounded affine initialization. On the root-conditioned test draws, rounded affine initialization had the lower mean cost.

[Read the paper](https://doi.org/10.1109/ACCESS.2026.3756405) · [View code](https://github.com/jseongnam/Residual_Verified_Neural_Warmstart) · [Open framework PDF](assets/rv-gc/framework.pdf)

[![Framework from the second paper showing symbolic initialization, safeguarded Newton refinement, and independent residual verification](assets/rv-gc/framework.png)](assets/rv-gc/framework.pdf)
<!-- /ieee-access-publications -->
