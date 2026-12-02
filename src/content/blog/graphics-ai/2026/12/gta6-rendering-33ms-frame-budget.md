---
title: "GTA 6의 33밀리초: 거대한 도시를 매 프레임 그리는 렌더링 파이프라인"
description: "GTA 6의 한 프레임을 33밀리초 안에 완성한다는 관점에서 거리, 조명, 그림자, 반사, NPC, 대기 효과와 30fps 설계를 살펴봅니다."
pubDate: 2026-12-01
category: graphics-ai
tags: ["GTA 6", "게임 그래픽", "렌더링", "오픈 월드", "최적화", "프레임 예산"]
heroImage: "./gta6-rendering-33ms-frame-budget-hero.webp"
source: "https://youtu.be/y-2RDns6_Hk?si=nm-RBZOaXYxDcm4g"
---

![33밀리초 프레임 예산 안에서 거대한 도시를 렌더링하는 게임 엔진 대표 이미지](./gta6-rendering-33ms-frame-budget-hero.webp)

GTA 6처럼 넓은 도시를 배경으로 하는 게임은 화면에 보이는 건물만 그리지 않습니다. 멀리 있는 지형과 도로, 해 질 녘의 빛, 건물과 차량의 그림자, 젖은 표면의 반사, 화면을 채우는 사람들, 하늘과 공기의 색까지 한 프레임 안에 조정해야 합니다.

영상은 이 문제를 **33밀리초마다 한 장면을 완성해야 한다**는 관점으로 설명합니다. 30fps에서 한 프레임에 주어진 시간은 약 33.3ms이고, 그 안에서 게임 로직·애니메이션·스트리밍·렌더링·후처리가 모두 끝나야 합니다. 이 글에서는 영상의 챕터를 따라 거대한 오픈 월드가 어떤 계산을 요구하는지 정리하고, 확인된 사실과 기술적 해석을 구분해 설명합니다.

<!--more-->

## Sources

- [원본 영상: 이 장면 하나 그리는 데 단 0.033초](https://youtu.be/y-2RDns6_Hk?si=nm-RBZOaXYxDcm4g)
- [Rockstar Games 공식 GTA VI 미디어 페이지](https://www.rockstargames.com/VI/media/videos)
- [Rockstar Games GTA VI 트레일러 1](https://www.rockstargames.com/videos/rkoctr1r)
- [Rockstar Games GTA VI 공식 사이트](https://www.rockstargames.com/VI)
- [PlayStation 5 Pro 공식 기술 설명](https://blog.playstation.com/2024/09/10/introducing-the-playstation-5-pro-the-most-visually-impressive-way-to-experience-your-favorite-games/)

## 33밀리초는 그래픽 예산이 아니라 전체 프레임 예산이다

영상은 [0:54](https://youtu.be/y-2RDns6_Hk?t=54)부터 33밀리초를 설명합니다. 이 숫자는 GPU가 그림만 그리는 데 사용할 수 있는 시간이 아닙니다. 한 프레임을 완성하려면 CPU와 GPU가 처리해야 하는 여러 작업이 같은 시간 예산을 나눠 갖습니다.

```mermaid
flowchart LR
    A[입력·게임 로직] --> B[애니메이션·물리]
    B --> C[월드 스트리밍·NPC 갱신]
    C --> D[렌더링 패스]
    D --> E[후처리·업스케일]
    E --> F[화면 출력]

    classDef cpu fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef world fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef gpu fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B cpu
    class C world
    class D,E gpu
    class F output
```

실제 엔진에서는 이 작업이 완전히 순차적으로 실행되지는 않습니다. CPU가 다음 프레임의 월드 데이터를 준비하는 동안 GPU는 현재 프레임을 렌더링할 수 있고, 비동기 스트리밍과 작업 스케줄러가 빈 시간을 줄입니다. 따라서 “33ms 안에 모든 작업을 하나씩 끝낸다”보다 “한 프레임의 모든 의존성이 출력 시점까지 충족되어야 한다”고 이해하는 편이 정확합니다.

30fps의 목표 프레임 시간은 약 33.3ms이고, 60fps는 약 16.7ms입니다. 같은 장면을 60fps로 만들려면 단순히 두 배 빠른 GPU가 필요한 것이 아니라, 스트리밍 지연과 CPU 시뮬레이션까지 포함한 전체 병목을 줄여야 합니다.

## 멀리 있는 도시를 그리는 방법: 거리와 디테일의 계층화

영상은 [1:38](https://youtu.be/y-2RDns6_Hk?t=98)에서 먼 거리까지 보이는 도시를 다룹니다. 플레이어가 도심에서 해안이나 고지대를 바라보면 가까운 건물만이 아니라 수평선의 건물, 도로, 산, 다리와 지형이 동시에 화면에 들어옵니다.

오픈 월드 렌더러는 모든 오브젝트를 같은 수준으로 유지하지 않습니다. 카메라와의 거리, 화면에서 차지하는 크기, 움직임의 중요도에 따라 지오메트리와 텍스처의 정밀도를 바꾸는 계층이 필요합니다.

```mermaid
flowchart TD
    A[카메라 시야와 거리 계산] --> B{화면 기여도}
    B -->|높음| C[고해상도 메시·재질·애니메이션]
    B -->|중간| D[단순화 메시·축소 텍스처]
    B -->|낮음| E[저해상도 표현·빌보드·스카이 실루엣]
    C --> F[근거리 렌더링]
    D --> G[중거리 렌더링]
    E --> H[원거리 렌더링]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef decision fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef detail fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef result fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B decision
    class C,D,E detail
    class F,G,H result
```

이 방식의 핵심은 단순히 멀리 있는 오브젝트를 삭제하는 것이 아닙니다. 가까워질수록 더 정밀한 자산으로 교체하고, 멀리 있을 때는 도시의 실루엣과 색 덩어리로 보존합니다. 플레이어가 빠르게 이동하거나 카메라를 돌릴 때 이 교체가 눈에 띄지 않아야 하므로, 스트리밍·LOD 전환·메모리 관리가 서로 맞물립니다.

Rockstar 공식 자료가 GTA VI의 실제 내부 LOD 알고리즘을 공개한 것은 아니므로, 이 부분은 영상이 보여 주는 대규모 도시 장면을 일반적인 오픈 월드 렌더링 원리로 해석한 것입니다.

## 빛: 한 장면의 분위기와 가독성을 동시에 계산하기

영상은 [3:17](https://youtu.be/y-2RDns6_Hk?t=197)에서 빛을, [4:38](https://youtu.be/y-2RDns6_Hk?t=278)에서 그림자를 분리해 설명합니다. 해 질 녘 장면은 태양의 방향과 색, 하늘에서 오는 간접광, 건물 표면의 재질, 인물의 얼굴과 옷에 생기는 명암을 함께 보여 줍니다.

조명은 단순히 화면을 밝히는 효과가 아닙니다. 플레이어가 도로의 형태와 적의 위치를 읽는 데 필요한 정보이며, 시간대와 날씨를 전달하는 시각적 시스템입니다.

```mermaid
flowchart LR
    A[태양 방향·색] --> D[직접 조명]
    B[하늘·구름 색] --> E[환경광]
    C[재질·표면 방향] --> D
    C --> F[반사·거칠기]
    D --> G[최종 장면]
    E --> G
    F --> G

    classDef source fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef lighting fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B,C source
    class D,E,F lighting
    class G output
```

그림자는 빛의 반대편에 어두운 영역을 넣는 것보다 복잡합니다. 그림자가 얼마나 선명한지, 여러 광원이 겹칠 때 어떤 순서로 보이는지, 움직이는 차량과 사람의 그림자가 지면에 어떻게 붙는지를 결정해야 합니다. 그림자 해상도를 무작정 높이면 비용이 커지므로 거리와 중요도에 따라 해상도·업데이트 주기·표현 방식을 달리하는 선택이 필요합니다.

## 반사: 화면에 보이지 않는 정보를 다시 사용하기

영상은 [5:55](https://youtu.be/y-2RDns6_Hk?t=355)에서 반사를 다룹니다. 물, 젖은 아스팔트, 차량 표면, 유리창은 주변의 건물과 조명을 다시 보여 줍니다. 반사는 플레이어 시점에서 직접 보이지 않는 위치의 정보를 요구하기 때문에 장면의 비용을 크게 늘릴 수 있습니다.

```mermaid
flowchart TD
    A[현재 카메라 장면] --> B[표면의 거칠기·금속성 판단]
    B --> C{반사 중요도}
    C -->|높음| D[고품질 반사 정보]
    C -->|중간| E[화면 공간·저해상도 반사]
    C -->|낮음| F[환경 큐브·근사값]
    D --> G[표면 셰이딩]
    E --> G
    F --> G
    G --> H[최종 픽셀]

    classDef camera fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef classify fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef method fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B camera
    class C classify
    class D,E,F method
    class G,H output
```

반사 품질은 한 가지 기술로 고정되지 않습니다. 가까운 차량이나 물웅덩이에는 더 정밀한 정보를 쓰고, 화면에서 작거나 멀리 있는 표면에는 근사값을 사용해 전체 예산을 지킵니다. 영상에서 보이는 반사 품질을 특정 구현 방식으로 단정할 수는 없지만, 장면의 모든 표면을 동일한 비용으로 계산하지 않는 것이 핵심적인 최적화 방향입니다.

## 사람: NPC 수보다 중요한 것은 시뮬레이션과 표현의 분리

영상은 [6:57](https://youtu.be/y-2RDns6_Hk?t=417)에서 도시 속 사람들을 설명합니다. 오픈 월드에서 화면에 보이는 NPC는 단순한 장식물이 아니라 이동·애니메이션·충돌·반응·의상과 얼굴 표현을 가진 동적 객체입니다.

```mermaid
flowchart TD
    A[도시 내 NPC 후보] --> B{플레이어와의 거리·가시성}
    B -->|근거리| C[상세 애니메이션·충돌·반응]
    B -->|중거리| D[간소화된 이동·애니메이션]
    B -->|원거리| E[군중 밀도·방향 중심 표현]
    C --> F[렌더링·게임플레이에 반영]
    D --> F
    E --> F

    classDef crowd fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef choice fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef level fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef result fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A crowd
    class B choice
    class C,D,E level
    class F result
```

중요한 설계는 NPC의 **게임플레이 시뮬레이션**과 **화면 표현**을 분리하는 것입니다. 화면에서 멀리 떨어진 사람이 매 프레임 완전한 의사결정과 고품질 애니메이션을 실행할 필요는 없습니다. 반대로 플레이어가 부딪히거나 대화를 시작할 수 있는 NPC는 가까워지는 순간 더 상세한 상태로 승격되어야 합니다.

## 하늘과 공기: 빈 공간도 렌더링된다

영상은 [8:33](https://youtu.be/y-2RDns6_Hk?t=513)에서 하늘과 공기를, [9:50](https://youtu.be/y-2RDns6_Hk?t=590)에서 마지막 손질을 다룹니다. 하늘은 단순한 배경 이미지가 아니라 시간대와 날씨를 전달하고, 공기 중의 먼지·안개·습도·빛의 산란을 통해 먼 거리의 색과 대비를 바꿉니다.

```mermaid
flowchart LR
    A[시간대] --> D[하늘 색·태양 위치]
    B[날씨] --> E[구름·안개·강수]
    C[지형 거리] --> F[대기 원근·대비]
    D --> G[화면의 분위기]
    E --> G
    F --> G

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef effect fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B,C input
    class D,E,F effect
    class G output
```

이 효과는 가까운 오브젝트의 디테일을 직접 늘리지 않고도 도시 전체의 통일감을 만듭니다. 반대로 대기 효과를 과하게 적용하면 먼 거리의 지형이 뭉개지거나 플레이어가 길을 읽기 어려워질 수 있습니다. 따라서 대기 원근은 시각적 사실감과 탐색 가독성 사이의 조정 대상입니다.

## 30fps는 그래픽이 부족해서가 아니라 목표의 선택이다

영상은 [11:10](https://youtu.be/y-2RDns6_Hk?t=670)에서 병목이 단순히 그래픽 품질만의 문제가 아니라고 전환하고, [12:27](https://youtu.be/y-2RDns6_Hk?t=747)에서 도시를 움직이는 계산을 설명합니다. [14:24](https://youtu.be/y-2RDns6_Hk?t=864)에서는 게임이 30fps 목표에 맞춰 설계되었다는 결론으로 이어집니다.

오픈 월드 게임의 프레임 시간은 다음과 같은 여러 비용의 합입니다.

```mermaid
pie title 한 프레임의 비용을 나누는 관점
    "게임 로직·물리" : 20
    "NPC·애니메이션" : 20
    "월드 스트리밍" : 15
    "지오메트리·재질" : 20
    "조명·그림자·반사" : 20
    "후처리·출력" : 5
```

위 비율은 GTA VI의 실제 프로파일링 수치가 아니라, 영상의 주제를 설명하기 위한 개념도입니다. 실제 비율은 장면·플랫폼·카메라·날씨·NPC 밀도에 따라 달라집니다.

60fps를 목표로 하면 이 모든 비용을 약 16.7ms 안에 넣어야 합니다. 30fps 목표는 약 33.3ms를 제공하므로 더 많은 시뮬레이션과 시각적 계산을 허용할 수 있지만, 입력 지연과 움직임의 부드러움은 60fps보다 불리합니다. 어느 쪽이 정답이라기보다, 게임이 우선하는 도시 규모·시뮬레이션·시각 품질·조작 반응성의 조합에 따른 선택입니다.

```mermaid
flowchart TD
    A[오픈 월드 목표 설정] --> B{우선순위}
    B --> C[도시 규모·NPC·시각 품질]
    B --> D[낮은 입력 지연·부드러운 조작]
    C --> E[더 넉넉한 프레임 예산과 30fps 목표]
    D --> F[더 작은 프레임 예산과 60fps 목표]
    E --> G[해상도·밀도·효과의 균형]
    F --> G

    classDef start fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef choice fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef target fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef result fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A start
    class B choice
    class C,D,E,F target
    class G result
```

PS5 Pro 같은 중간 세대 하드웨어가 더 높은 해상도나 레이 트레이싱 성능을 제공하더라도, CPU 시뮬레이션·월드 스트리밍·NPC 업데이트가 프레임 시간을 지배하면 프레임레이트가 자동으로 두 배가 되지는 않습니다. 영상의 “범인은 그래픽이 아니었다”는 표현은 이 전체 파이프라인 관점으로 이해할 수 있습니다.

## 개발자가 가져갈 수 있는 최적화 순서

GTA VI의 내부 구현을 그대로 알 수는 없지만, 같은 유형의 오픈 월드나 대규모 3D 장면을 만드는 개발자라면 다음 순서로 프로파일링할 수 있습니다.

1. **목표 프레임 시간을 먼저 정합니다.** 30fps라면 33.3ms, 60fps라면 16.7ms를 기준으로 삼습니다.
2. **CPU와 GPU 시간을 분리 측정합니다.** GPU만 최적화하고 CPU의 NPC·스트리밍 병목을 놓치지 않습니다.
3. **카메라 거리별 비용을 측정합니다.** 근거리·중거리·원거리의 LOD, 그림자, 반사, NPC 업데이트 비용을 따로 기록합니다.
4. **스트리밍과 메모리를 함께 봅니다.** 디테일을 낮추는 것보다 필요한 순간에 필요한 자산만 준비하는 것이 더 큰 효과를 낼 수 있습니다.
5. **시각 효과의 우선순위를 정합니다.** 빛·그림자·반사·대기 효과 중 플레이어가 실제로 인식하는 항목부터 품질을 배분합니다.
6. **최악의 장면에서 테스트합니다.** 인구 밀집 지역, 비가 오는 밤, 차량이 많은 교차로처럼 모든 시스템이 동시에 활성화되는 장면을 기준으로 삼습니다.

## 핵심 요약

1. 영상의 33밀리초는 GPU 렌더링만의 시간이 아니라 입력, 로직, NPC, 스트리밍, 렌더링과 출력이 공유하는 전체 프레임 예산입니다.
2. 먼 도시를 보이게 하려면 모든 오브젝트를 같은 품질로 그리는 것이 아니라 거리와 화면 기여도에 따라 표현을 계층화해야 합니다.
3. 조명·그림자·반사는 장면의 사실감뿐 아니라 플레이어의 공간 인식과 가독성에도 영향을 줍니다.
4. NPC는 가까운 객체와 먼 군중을 같은 수준으로 시뮬레이션할 필요가 없으며, 상태와 표현의 단계적 전환이 중요합니다.
5. 하늘과 공기는 빈 배경이 아니라 시간대·날씨·거리감을 만드는 렌더링 요소입니다.
6. 30fps와 60fps는 그래픽 품질의 우열보다 오픈 월드 규모, 시뮬레이션, 시각 효과, 입력 반응성 사이의 우선순위 선택입니다.

## 결론

거대한 오픈 월드의 그래픽은 하나의 마법 같은 기술로 만들어지지 않습니다. 가까운 물체의 디테일, 멀리 있는 도시의 실루엣, 태양과 그림자, 반사와 대기, NPC와 스트리밍을 서로 다른 비용으로 계산하고 한 프레임 안에 합치는 시스템의 결과입니다.

GTA 6의 33밀리초라는 숫자가 주는 가장 큰 교훈은 “더 많은 효과를 넣자”가 아닙니다. 먼저 프레임 예산을 정하고, 플레이어가 실제로 보는 장면의 중요도에 따라 계산 자원을 배분해야 한다는 것입니다. 그래픽 품질은 효과의 개수가 아니라, 제한된 시간 안에서 무엇을 끝까지 유지할지 선택하는 능력에서 나옵니다.
