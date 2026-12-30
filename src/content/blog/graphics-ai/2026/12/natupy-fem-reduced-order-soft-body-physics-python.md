---
title: 'NatuPy: 수 분 걸리는 FEM 연체 물리를 프레임당 1ms로 재현하는 3D 아바타 Python 라이브러리'
description: '일본 개발자 るー(@ru__ru__ru__ru)가 MIT 라이선스와 논문으로 공개한 NatuPy의 5-DOF 비선형 차수축소 모델(ROM), 12개 단방향 스트랩 수식, Blender·Unity·Unreal·VRM 연동법, FEM 검증 오차와 한계를 게임 개발자 관점에서 해부합니다.'
pubDate: 2026-12-30
category: graphics-ai
tags: ["물리 시뮬레이션", "3D 아바타", "Python", "FEM", "오픈소스", "게임 그래픽"]
heroImage: './natupy-fem-reduced-order-soft-body-physics-python-hero.webp'
source: 'https://x.com/ru__ru__ru__ru/status/2137861112007639503'
---

![복잡한 3D 유한요소(FEM) 연체 메시 해석을 19개 제어점 기반의 경량 비선형 수식으로 압축해 실시간 계산하는 개념을 표현한 대표 이미지](./natupy-fem-reduced-order-soft-body-physics-python-hero.webp)

3D 캐릭터와 아바타의 보조 움직임(Secondary Motion)은 게임·버추얼 아바타 개발에서 오랫동안 양극단의 타협을 강요해 왔습니다. 실시간 게임 엔진에서 널리 쓰이는 **스프링 본(Spring Bone / Jiggle Bone)**은 가볍지만 좌우·상하 대칭으로만 탄성 반동이 일어나 고무공처럼 부자연스럽게 흔들리기 쉽고, 반대로 **비선형 유한요소법(FEM, Finite Element Method)**으로 연체 조직을 풀면 물리적으로 그럴듯하지만 짧은 클립 하나를 계산하는 데 수 분이 걸려 실시간 재생에 넣기 어렵습니다.

2026년 12월 29일, 일본 개발자 **るー([@ru__ru__ru__ru](https://x.com/ru__ru__ru__ru/status/2137861112007639503))**가 공개한 **[NatuPy](https://github.com/mino-minomushi/NatuPy)**는 이 간극을 정면으로 겨냥한 오픈소스 Python 라이브러리입니다. 2,688개 육면체 요소로 계산한 비선형 FEM 결과를 **경량 비선형 차수축소 모델(Reduced-Order Model)**로 피팅해 **프레임당 약 1ms**에 19개 표면 제어점의 3D 변위를 반환하며, 3쪽 분량의 기술 리포트(영문·일문 PDF)와 함께 **MIT 라이선스**로 공개되었습니다.

---

## 1. 핵심 특징: 외부 의존성 없는 순수 Python 3.9+ 인과형(Causal) 솔버

NatuPy(`v0.1.0`, 실험 단계)는 게임·3D 파이프라인에 그대로 끼워 넣거나 C#/C++/HLSL로 포팅하기 좋게 설계되었습니다.

- **순수 Python 표준 라이브러리 전용**: NumPy나 SciPy, 디스플레이 환경 없이 Python 3.9 이상에서 바로 실행됩니다.
- **인과형(Causal) 프레임 단위 호출**: 미래 프레임 정보가 필요 없는 `model.step(dt, drive, arm)` 구조이므로 실시간 재생 중에도 동작합니다.
- **36개 사전 피팅 파라미터(JSON)**: 한쪽 기준 `100` ~ `984.55 mL`의 9개 체적 × 4개 조건(`none`, `bra`, `sports`, `bikini`) 계수가 `src/natupy/data/`에 JSON으로 포함됩니다.
- **성인 캐릭터 전용 설계**: 성인 체형 모델 기반이며, 생성자에서 `adult=True`를 명시해야 동작하도록 설계되었습니다(라이선스 제약이 아닌 제작자의 사용 요청).

---

## 2. 내부 물리 파이프라인: 2,688개 FEM 요소를 1ms 수식으로 압축한 원리

NatuPy는 단순한 1자유도 용수철 모델이 아닙니다. 공식 수식 문서([docs/MODEL.md](https://github.com/mino-minomushi/NatuPy/blob/main/docs/MODEL.md))에 따르면 **관성력 계산 → 5-DOF 비선형 ODE + 12개 단방향 스트랩 → 19개 제어점 비선형 리드아웃 → 잔차 히스토리 보정**의 4단계 파이프라인으로 동작합니다.

```mermaid
flowchart TD
    IN["흉곽 포즈 입력<br>위치 + 3x3 회전 행렬 + 팔 스윙(p)"] --> S1["1. 흉곽 좌표계 관성력(u)<br>중력-가속도(f) · 오일러항 · 원심력 · 코리올리힘"]
    S1 --> S2["2. 5-DOF 비선형 ODE 적분<br>최대 2ms 서브스텝(Semi-implicit)<br>12개 단방향 스트랩 + 한계 반경 스프링"]
    S2 --> S3["3. 19개 표면 제어점 리드아웃<br>5-DOF 상태(z, ż) · 포화 2차항(qᵢqⱼ) · 지연 외력"]
    S3 --> S4["4. 히스토리 잔차 보정 (Ridge 회귀)<br>18/75/240ms + 직렬 30ms×3 지연 필터<br>±cap_mm 클램핑"]
    S4 --> OUT["19개 표면 제어점 3D 변위 출력<br>(미터 단위, 흉곽 기준 좌표계, N3=끝점)"]

    classDef io fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef phys fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef map fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef corr fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class IN,OUT io;
    class S1,S2 phys;
    class S3 map;
    class S4 corr;
```

### 왜 기존 스프링 본보다 자연스러운가?

1. **회전 관성항의 명시적 반영**: 단순 선형 가속도(`f`)뿐 아니라 각속도(`ω`)와 각가속도(`α`)에서 발생하는 **오일러 힘(`-α × r`), 원심력(`-ω × (ω × r)`), 코리올리 힘(`-2ω × ṙ`)**을 모두 계산합니다. 몸을 비틀거나 급회전할 때 발생하는 비대칭 관성 응답이 여기서 나옵니다.
2. **12개 단방향 스트랩(Straps)의 비대칭 장력**: 피부와 의복은 눌릴 때는 저항이 약하지만 일정 여유(`slack b_m`) 이상 늘어나면 급격히 당겨집니다. NatuPy는 `h(x) = (x + √(x² + w²)) / 2` 형태의 부드러운 힌지 함수로 **12개 방향의 단방향 장력과 감쇠**를 5-DOF 운동 방정식에 결합해, "아래로 처지다 딱 걸리는" 비선형 거동을 재현합니다.
3. **고속 안정성을 위한 2ms 서브스텝**: 호출 주기가 60fps(약 16.7ms)더라도 내부적으로는 **최대 2ms 이하 서브스텝의 준암시적(Semi-implicit) 적분**을 수행하고, 상태 벡터 크기 `|z|`가 `stop.radius`를 넘으면 강한 정지 스프링을 걸어 발산을 막습니다.
4. **물리 모델 + 데이터 기반 잔차 보정의 분리**: 4단계 `history` 보정은 FEM 오차를 줄이기 위한 **리지(Ridge) 회귀 계수**입니다. 제작자 스스로 문서에서 "이 부분은 물리적 의미가 없으며, 학습된 모션과 크게 다른 동작에서는 가장 먼저 어긋날 수 있다"고 투명하게 밝히고 있습니다.

---

## 3. 설치, 기본 API 및 엔진별 좌표계 변환 가이드

### 기본 Python 실행 예시

```bash
pip install git+https://github.com/mino-minomushi/NatuPy
```

```python
from natupy import SwayModel, drive_from_poses

# 흉곽(Thorax) 본의 위치·회전 시퀀스에서 프레임당 9개 구동 값 추출
drives = drive_from_poses(positions, rotations, fps=60, loop=True)

# 400 mL, bra 조건, 왼쪽(L) — 오른쪽(R)은 별도 인스턴스에 동일 입력 전달(내부 미러링)
model = SwayModel(400, "bra", adult=True, side="L")

for d in drives:
    moved = model.step(1 / 60, d, arm=0.0)  # 단위: 미터, 흉곽 기준 좌표계
    tip_offset = moved["N3"]                # N3가 끝점 변위 (left, up, forward)
```

연출 목적으로 흔들림 폭과 잔향을 키우고 싶다면 `softness`(1~2, 기본 1)와 `damping`(1~0.25, 기본 1)을 조절할 수 있습니다. 다만 제작자 문서대로 **FEM과 검증된 값은 `softness=1, damping=1` 표준 설정뿐**이며, 그 외 값은 시각적 과장을 위한 옵션입니다.

### Blender · Unity · Unreal · VRM 좌표계 변환

NatuPy는 **오른손 좌표계, Y-Up, 미터(m) 단위**이며 캐릭터 기준 `x = 왼쪽, y = 위, z = 앞`을 사용합니다. 실제 3D 툴·게임 엔진에서 흉곽 본 데이터를 넘길 때는 아래 변환을 적용해야 합니다.

| 툴 / 엔진 | 기본 정면 방향 | NatuPy `(x, y, z)` 변환식 |
| --- | --- | --- |
| **glTF / VRM 1.0 / Three.js** | `+Z` | `(X, Y, Z)` 그대로 사용 |
| **Blender** | `-Y` | `(X, Z, -Y)` |
| **Unity** | `+Z` | `(-X, Y, Z)` |
| **Unreal Engine** | `+X` | `(-Y, Z, X) / 100` (cm → m) |

또한 흉곽 본의 로컬 축이 캐릭터의 좌·상·전방과 일치하지 않는 경우가 많으므로, 본의 회전 행렬을 그대로 넣지 말고 **휴식 포즈 대비 상대 회전(`R_body(t) = R_bone(t) × R_bone(rest)^T`)**을 계산해 넘겨야 합니다. 원점(Origin) 역시 본 루트가 아니라 서 있을 때 끝점이 `model.rest["N3"]`에 놓이도록 흉곽 중심선에 맞춰야 비틀기·숙이기 동작에서 회전 반경이 정확해집니다.

---

## 4. FEM 검증 수치와 실무 도입 시 주의할 한계

NatuPy 저장소는 `validation/validate.py`와 52개 비교 결과(`validation/results.csv`)를 함께 공개해 정확도와 한계를 투명하게 검증할 수 있게 했습니다.

### 주요 검증 결과 (FEM 대비 NatuPy)
- **미학습 댄스(Gentle Dance) 21개 조합**: 19개 제어점 평균 RMSE **0.61 mm**, 끝점 진폭 오차 **0.59 mm**.
- **미학습 달리기(Unseen Run) 끝점 수직 진폭 비교**:
  - `400 mL / none`: FEM 57.4 mm → NatuPy 61.1 mm (`+6%`)
  - `400 mL / bra`: FEM 37.1 mm → NatuPy 33.3 mm (`-10%`)
  - `400 mL / bikini`: FEM 49.4 mm → NatuPy 42.9 mm (`-13%`)
  - `400 mL / sports`: FEM 30.2 mm → NatuPy 18.5 mm (`-39%`, 불안정 경고)
  - `743.54 mL / bra`: FEM 73.7 mm → NatuPy 60.3 mm (`-18%`)

### 실무 적용 전 반드시 확인해야 할 제약 사항
1. **인체 실측이 아닌 FEM 근사**: 비교 기준은 실제 인체 모션 캡처가 아니라 단일 성인 체형·거친 메시(2,688 육면체)의 FEM 시뮬레이션입니다. 의료·의류 성능 검증 용도로는 사용할 수 없습니다.
2. **스포츠 브라(`sports`) 조건 미성숙**: 달리기 모션에서 움직임이 과소 추정(`-39%`)되며, 제작자도 아직 신뢰하기 어렵다고 명시했습니다.
3. **프레임률 및 노이즈 민감도**: 입력에 2차 미분(가속도·각가속도)이 포함되므로 모션 캡처 데이터의 미세한 떨림(jitter)이 그대로 큰 흔들림으로 증폭됩니다. **사전 스무딩과 60fps 이상 입력**이 필수입니다(30fps에서는 167fps 기준 대비 달리기 진폭이 4~12% 감소).
4. **미모델링 동작**: 팔을 높이 드는 동작, 외부 접촉·충돌, 눕거나 거꾸로 매달리는 자세, 달리기 이상의 큰 충격·급회전 점프는 검증 범위에 포함되지 않습니다.

---

## 마무리

NatuPy가 게임·그래픽스 개발자에게 흥미로운 이유는 단순히 특정 부위의 흔들림을 구현해서가 아닙니다. **오프라인에서 수 분 걸리는 비선형 FEM 연체 시뮬레이션을 "5-DOF 비선형 ODE + 단방향 스트랩 + 19점 리드아웃 + 리지 잔차 보정"이라는 명확한 수학적 구조로 증류해, 외부 라이브러리 없이 1ms 안에 돌리고 검증 데이터와 한계까지 모두 MIT 라이선스로 공개한 교과서적 차수축소 모델(ROM) 사례**이기 때문입니다.

3D 아바타 툴체인(Blender 애드온, VRM/Unity/Unreal 커스텀 컴포넌트)을 다루는 개발자라면, `src/natupy/`의 순수 Python 코드와 JSON 계수 구조를 참고해 엔진 네이티브(C#/C++) 실시간 연체 보조 모션 컴포넌트로 이식하거나, 자신만의 FEM 데이터셋에 같은 차수축소 파이프라인을 응용해 볼 가치가 충분합니다.

### 참고 자료
- 원문 X 게시물: [@ru__ru__ru__ru — NatuPy 공개 트윗](https://x.com/ru__ru__ru__ru/status/2137861112007639503)
- GitHub 저장소: [mino-minomushi/NatuPy (MIT License)](https://github.com/mino-minomushi/NatuPy)
- 수식 및 모델 문서: [NatuPy docs/MODEL.md](https://github.com/mino-minomushi/NatuPy/blob/main/docs/MODEL.md)
- 엔진 연동 가이드: [NatuPy docs/USAGE.md](https://github.com/mino-minomushi/NatuPy/blob/main/docs/USAGE.md)
- 논문(PDF): [Nonlinear Reduced-Order Fitting and Verification of FEM-Based Breast Surface Displacement for 3D Avatars (EN)](https://github.com/mino-minomushi/NatuPy/blob/main/paper/NatuPy_paper_en.pdf)
