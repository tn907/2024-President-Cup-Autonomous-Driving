# 2024-President-Cup-Autonomous-Driving
2024 autonomous driving competition award-winning project: vision-based track following, data preprocessing, and speed-adaptive steering control

<img width="1059" height="595" alt="image" src="https://github.com/user-attachments/assets/9346935b-8d90-4a44-a7f7-06e100482cc7" />


# 2024 Vision-Based Autonomous RC Car

## 1. Project Overview

본 프로젝트는 카메라 영상을 기반으로 트랙 형태를 인식하고, 학습된 주행 데이터를 활용해 실시간으로 트랙을 추종하는 자율주행 RC카를 구현한 프로젝트입니다.

Python과 OpenCV를 활용해 주행 데이터를 수집·전처리하고, 딥러닝 기반 주행 모델을 제작했습니다. 또한 속도 변화에 따른 조향 오차를 줄이기 위해 속도 기반 조향 보정 알고리즘을 적용하여 고속 주행 시 코너링 안정성을 개선했습니다.

---

## 2. Award

- 제2회 교내 총장배 자율주행 경진대회
- 대회 1위
- 대상 수상

---

## 3. My Role

- 카메라 기반 주행 데이터 수집
- OpenCV 기반 영상 전처리
- 트랙 인식용 데이터 라벨링 및 학습 데이터 구성
- 딥러닝 주행 모델 제작
- 실시간 영상 입력 기반 트랙 추종 알고리즘 구현
- 속도 변화 기반 조향 제어 알고리즘 개발
- 딥러닝 주행 모델과 보정 알고리즘 통합
- 코너링 오버슈트 감소 및 고속 주행 안정화

---

## 4. Key Technologies

- Python
- OpenCV
- Deep Learning
- Image Processing
- Camera-Based Lane/Track Recognition
- Real-Time Control
- Speed-Adaptive Steering Control
- Autonomous Driving Algorithm

---

## 5. System Architecture

```text
Camera Input
        ↓
Image Preprocessing
        ↓
Track Feature Extraction
        ↓
Driving Model Inference
        ↓
Speed-Adaptive Steering Correction
        ↓
Motor / Steering Control
        ↓
Real-Time Track Following
