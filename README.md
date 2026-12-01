<a id="korean"></a>

# 정석준 | AI 연구 포트폴리오

[한국어](#korean) · [English](#english)

수학을 전공하고 컴퓨터정보공학 석사과정에서 신경망과 수치해석을 결합하는 연구를 해 왔습니다. 비선형 방정식 연구에서는 **어디서 계산을 시작하면 더 적은 연산으로 해를 찾을 수 있는지**를, 영상 연구에서는 **여러 번 반복되는 동작을 어떻게 모아 영상 하나의 행동을 판별할지**를 다뤘습니다.

## 실행해 볼 수 있는 ML 프로젝트

**반복행동 인식**은 영상에서 관절을 추출하고, 반복 구간을 나눈 뒤, 각 구간의 예측을 영상 단위로 합칩니다. CPU 데모는 합성 관절 데이터 생성부터 모델 학습, 체크포인트 저장·재로딩, 행동 예측까지 한 명령으로 실행합니다. 학습된 체크포인트가 있으면 영상 한 편이나 관절 좌표 파일을 입력해 행동별 확률과 반복 구간 수를 JSON으로 확인할 수 있습니다.

[CPU 데모 · 실행 방법과 예측 예시](https://github.com/jseongnam/skeleton-action-recognition#try-the-cpu-demo) · [수치해석 프로젝트 · 실행 방법과 테스트](https://github.com/jseongnam/Residual_Verified_Neural_Warmstart#quick-start)

## 연구 논문 4편

| 연구 | 학술지 | 진행 상태 |
|---|---|---|
| Taylor 다항식을 이용한 단일변수 방정식의 근 예측 | IEEE Access | 게재 |
| 잔차 검증을 결합한 신경망 기반 근 찾기 | IEEE Access | 게재 승인 |
| 신경망 보정과 Newton 방법을 결합한 병렬 관로 유동 해석 | Scientific Reports | 심사 중 · preprint 공개 |
| 반복 주기별 포즈 분류와 영상 단위 행동 인식 | Signal, Image and Video Processing | 심사 중 |

### 1. Taylor 다항식을 이용한 단일변수 방정식의 근 예측

비선형 방정식의 Taylor 다항식이 이미 주어져 있을 때, 그 계수를 이용해 근의 위치를 추정하는 연구입니다. 신경망이 근 후보를 제안하면 원래 방정식에 그 값을 대입해 잔차를 확인합니다. 다항식에 담긴 국소적인 함수 정보를 예측에 활용하고, 그 예측이 실제 방정식을 얼마나 잘 만족하는지 수치로 평가했습니다.

[논문 · IEEE Access](https://doi.org/10.1109/ACCESS.2026.3697368) · [구현 코드](https://github.com/jseongnam/single-variable-root-prediction)

### 2. 잔차 검증을 결합한 신경망 기반 근 찾기

신경망이 수식의 구조와 계수를 읽고 탐색의 시작점을 제안하면, Newton 반복으로 후보를 보정합니다. 마지막에는 함수를 독립적으로 한 번 더 계산해 잔차가 허용 오차 이내인지 판정합니다. 시작점을 잘 골랐는지는 **검증까지 포함한 함수 평가 횟수**로 비교했습니다. 독립적으로 affine 매개변수를 제안한 분포에서는 학습한 초기값이 비교 기준의 평균 평가 횟수를 17.1107회에서 14.2385회로 줄였습니다. 반면 근의 위치에 맞춰 생성한 데이터에서는 단순한 affine 초기값이 더 효율적이었습니다.

[논문 · IEEE Access](https://doi.org/10.1109/ACCESS.2026.3756405) · [구현 코드](https://github.com/jseongnam/Residual_Verified_Neural_Warmstart)

[![수식에서 초기값을 예측한 뒤 Newton 보정과 잔차 검증을 수행하는 과정](assets/rv-gc/framework.png)](assets/rv-gc/framework.pdf)

### 3. 신경망 보정과 Newton 방법을 결합한 병렬 관로 유동 해석

하나의 유량이 두 병렬 관로로 갈라질 때, 각 관의 마찰 관계를 만족하면서 두 경로의 수두 손실이 같아지는 유량 분배를 구하는 문제입니다. 먼저 물리식으로 초기값을 계산한 뒤, 신경망이 유량 비율과 각 관의 마찰 상태를 얼마나 보정할지 예측합니다. 유량 비율은 로짓 공간에서 보정해 두 관에 배분되는 비율이 0과 1 사이에 있도록 했습니다. 네 가지 신경망과 고전적 초기화 공식을 비교하고, 초기 잔차와 최종 해에 이르기까지의 Newton 반복 횟수를 평가했습니다.

[프리프린트 · Research Square](https://www.researchsquare.com/article/rs-11211693/v1) · [구현 코드와 논문 그림](https://github.com/jseongnam/Colebrook)

### 4. 반복 주기별 포즈 분류와 영상 단위 행동 인식

운동 영상에서는 한 번의 동작이 불완전하게 촬영돼도 같은 동작이 여러 차례 나타납니다. 이 점을 활용해 사람의 17개 관절 좌표에서 팔과 다리의 움직임을 추출하고, 반복 주기별로 구간을 나눴습니다. 시간 합성곱 신경망(TCN)이 각 구간의 행동 확률을 예측하면 검증 데이터에서 선택한 규칙으로 이를 합쳐 영상 전체의 행동을 판별합니다. RepCount-A 테스트 영상 152개에서 10개 행동을 직접 학습한 Cycle-TCN은 10개 시드 평균 정확도 **83.49%**를 기록했습니다. 클래스별 F1을 같은 비중으로 평균한 macro F1에서는 영상 전체를 입력한 Video-TCN이 더 높았습니다.

[구현 코드와 정성 분석 사례](https://github.com/jseongnam/skeleton-action-recognition)

[![관절 좌표 추출부터 반복 주기 검출, 주기별 분류, 영상 단위 확률 집계까지의 과정](assets/pose/framework.png)](assets/pose/framework.pdf)

---

<a id="english"></a>

## English

[Back to Korean](#korean)

### Run the action recognition demo

The CPU demo generates synthetic pose sequences, trains a Cycle-TCN, reloads the saved checkpoint, and predicts a single action. The inference CLI also accepts videos and saved keypoints with a compatible trained checkpoint.

[CPU demo, inference commands and sample output](https://github.com/jseongnam/skeleton-action-recognition#try-the-cpu-demo)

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
