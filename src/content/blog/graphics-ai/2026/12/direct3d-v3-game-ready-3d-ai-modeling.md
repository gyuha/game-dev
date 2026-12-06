---
title: "Direct3D-V3를 게임 보스에 적용해 보니: 고밀도 생성보다 어려운 게임용 3D 최적화"
description: "한 장의 이미지로 Direct3D-V3 3D 모델을 만들고, 멀티뷰 한계·리토폴로지·리깅·텍스처링을 거쳐 실제 게임 에셋으로 다듬는 과정을 영상 사례를 통해 분석합니다."
pubDate: 2026-12-06
category: graphics-ai
tags: ["3D 생성", "AI 게임 개발", "게임 에셋", "리토폴로지", "캐릭터 모델", "최적화"]
heroImage: "./direct3d-v3-game-ready-3d-ai-modeling-hero.webp"
source: "https://www.youtube.com/watch?v=ajpxd6vFD0s"
---

![AI가 만든 고밀도 3D 보스 모델을 리토폴로지와 텍스처링을 거쳐 게임용 에셋으로 바꾸는 과정](./direct3d-v3-game-ready-3d-ai-modeling-hero.webp)

이미지 한 장으로 3D 캐릭터를 만드는 AI 모델이 빠르게 좋아지고 있습니다. 하지만 생성된 메시를 게임에 바로 넣을 수 있다는 뜻은 아닙니다. 얼굴의 작은 구조가 뭉개지거나, 뒷모습의 헤어스타일이 사라지거나, 폴리곤 수가 게임 예산을 수백 배 초과할 수 있습니다.

이번 영상은 Direct3D-V3를 사용해 게임 보스와 NPC를 만들고 실제 적용을 시도한 사례입니다. 고블린 보스에서는 높은 디테일을 얻었지만, 애니메이션풍 사람 캐릭터에서는 멀티뷰 정보 부족이 드러났고, 이후 리토폴로지·리깅·텍스처링·검수 단계에서 추가 문제가 발생했습니다.

<!--more-->

## Sources

- [영상: 트렐리스2 갈아치울 괴물 3D AI 떠다! 무료 새 모델 Direct3D-V3 직접 써 본 결과](https://www.youtube.com/watch?v=ajpxd6vFD0s)

## Direct3D-V3의 강점은 메시 밀도였다

영상 설명에 따르면 Direct3D-V3는 2026년 11월 19일 공개된 오픈소스 3D AI 모델이며, 코드와 모델을 무료로 사용할 수 있다고 소개됩니다([영상 0:30](https://youtu.be/ajpxd6vFD0s?t=30)). 영상에서는 큰 형태를 잡는 `VecShape` 단계와, 그 표면을 촘촘하게 다듬는 Direct3D-V3 단계로 나누어 설명합니다([영상 0:41](https://youtu.be/ajpxd6vFD0s?t=41)).

비교 대상은 영상 제작자가 이전에 사용한 `트렐리스2`입니다. 동일한 고블린 보스 이미지를 입력했을 때 Direct3D-V3 결과는 얼굴, 송곳니, 눈썹 주름, 뿔, 갑옷의 못 자국과 가시를 더 세밀하게 표현했습니다([영상 1:04](https://youtu.be/ajpxd6vFD0s?t=64)). 영상은 3D 모델이 작은 삼각형 조각을 이어 만든 구조이므로 조각이 촘촘할수록 세부 묘사가 살아난다고 설명합니다.

측정 결과도 인상적입니다. 영상의 기본 단계 비교에서는 트렐리스2의 약 28.6만 개가 Direct3D-V3에서 약 647만 개로 늘어났고, 제작자는 이를 약 22배 높은 밀도로 설명합니다([영상 1:23](https://youtu.be/ajpxd6vFD0s?t=83)). 다만 최고 단계로 1,227만 개까지 올려도 눈으로 보이는 차이는 크지 않았고, 메시 사이의 틈만 60개에서 746개로 늘어났기 때문에 기본 단계를 선택했습니다([영상 1:39](https://youtu.be/ajpxd6vFD0s?t=99)).

```mermaid
flowchart LR
    A[참조 이미지] --> B[VecShape<br>큰 덩어리 생성]
    B --> C[Direct3D-V3<br>표면 세부 보강]
    C --> D[고밀도 3D 메시]
    D --> E{시각적 이득이<br>충분한가?}
    E -->|예| F[다음 최적화 단계]
    E -->|아니오| G[기본 단계 선택]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef model fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef mesh fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef decision fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef next fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B,C model
    class D mesh
    class E decision
    class F,G next
```

기본 단계 생성 시간은 영상에서 6분 42초로 측정되었습니다. 집 컴퓨터의 8GB 그래픽카드로 7분이 채 걸리지 않았다는 점은 빠른 프로토타이핑에는 매력적이지만, 생성 속도가 곧 게임 투입 가능성을 의미하지는 않습니다([영상 1:56](https://youtu.be/ajpxd6vFD0s?t=116)).

## 한 장의 이미지가 만드는 멀티뷰 문제

고블린 보스 다음에는 애니메이션풍 인간 NPC를 테스트했습니다. 영상에서는 앞·옆·뒤 네 장의 이미지를 넣었고, 옷깃과 스카프 매듭은 깔끔하게 생성됐지만 뒤로 돌리는 순간 묶은 머리가 사라졌다고 설명합니다([영상 2:13](https://youtu.be/ajpxd6vFD0s?t=133)). 최고 단계에서도 같은 문제가 반복되었습니다.

영상 제작자는 입력 이미지와 결과 윤곽의 겹침 비율을 옆모습 기준 약 65%로 측정했고, 같은 네 장을 사용한 유료 도구 Tripo의 결과는 약 87%였다고 비교합니다([영상 2:33](https://youtu.be/ajpxd6vFD0s?t=153)). 이 수치는 영상 제작자의 비교 조건과 측정 방식에 따른 사례이므로, 모든 입력 이미지에서 동일한 성능 차이가 난다고 일반화하면 안 됩니다.

원인은 입력 정보의 비대칭입니다. 영상의 설명대로 1단계 `VecShape`가 앞모습 한 장을 중심으로 덩어리를 잡으면, 2단계 Direct3D-V3는 그 위의 표면을 다듬을 수는 있어도 보이지 않았던 뒤통수 구조를 확실하게 복원하기 어렵습니다([영상 2:45](https://youtu.be/ajpxd6vFD0s?t=165)). 애니메이션풍 캐릭터에서 헤어스타일이 중요한 실루엣이라면 이 문제가 바로 품질 하락으로 이어집니다.

```mermaid
flowchart TD
    A[앞·옆·뒤 참조 이미지] --> B[보이는 실루엣 추출]
    B --> C[보이지 않는 영역 추정]
    C --> D[표면 디테일 보강]
    D --> E{헤어·의상·실루엣 보존?}
    E -->|예| F[게임용 모델 후보]
    E -->|아니오| G[멀티뷰 보강 또는 수작업 블록아웃]
    G --> B

    classDef reference fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef inference fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef detail fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef check fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A reference
    class B,C inference
    class D detail
    class E check
    class F,G output
```

이 사례에서 영상 제작자는 사람 NPC에 별도의 블루프린트 핏을 사용했습니다. 그림을 자로 재듯 분석해 코드를 기반으로 형태를 만든 방식이며, 뒷모습 보존율을 약 92%로 측정해 가장 좋은 결과로 평가했습니다([영상 3:06](https://youtu.be/ajpxd6vFD0s?t=186)). 실루엣이 중요한 캐릭터라면 AI가 만든 메시를 무조건 고집하기보다, 중요한 부위를 직접 정의하는 하이브리드 방식이 더 안정적입니다.

## 고밀도 메시를 게임에 넣을 수 없는 이유

생성 결과가 시각적으로 훌륭해도 게임에서는 메시 예산과 런타임 비용을 확인해야 합니다. 영상에서는 Direct3D-V3 고블린이 게임 보스보다 약 240배 무거웠고, 약 2.7만 개 수준의 보스 모델 자리에 647만 개의 메시를 넣는 셈이라고 설명합니다([영상 3:26](https://youtu.be/ajpxd6vFD0s?t=206)).

그래서 다음 단계는 리토폴로지입니다. 목표는 겉모양과 주요 실루엣을 유지하면서 불필요한 삼각형을 줄이고, 관절과 애니메이션이 안정적으로 변형될 수 있는 토폴로지를 만드는 것입니다.

```mermaid
flowchart LR
    A[AI 고밀도 메시<br>647만 개] --> B[형태·실루엣 보존 기준]
    B --> C[리토폴로지]
    C --> D[저밀도 게임 메시]
    D --> E[스킨·리깅]
    E --> F[애니메이션 검증]
    F --> G[엔진 임포트]

    classDef source fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef criteria fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef process fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef test fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef done fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A source
    class B criteria
    class C,D process
    class E,F test
    class G done
```

영상의 QRemeshify 결과는 647만 개에서 약 4만 개로 줄어들어 99% 이상 가벼워졌습니다. 관절 22개와 동작 11개를 옮긴 뒤 칼을 휘두르는 애니메이션에서도 메시가 찢어지지 않았다고 설명합니다([영상 3:43](https://youtu.be/ajpxd6vFD0s?t=223)). 이 결과는 AI 생성 메시를 바로 쓰는 것이 아니라, 게임에 맞는 별도의 최적화 단계를 거쳤을 때 얻은 결과입니다.

## 리토폴로지 도구도 장단점이 있다

영상에서는 QRemeshify와 Instant Meshes를 비교합니다. QRemeshify 결과는 치마에서 틈이 0개였지만, Instant Meshes 결과는 치마에 구멍이 뚫려 620개의 틈이 생겼다고 설명합니다([영상 3:58](https://youtu.be/ajpxd6vFD0s?t=238)). 이 역시 특정 모델과 설정에서의 비교 결과이므로, 도구의 절대적인 우열보다는 결과 검수의 필요성을 보여 주는 사례로 읽는 것이 맞습니다.

리토폴로지 이후에도 검수는 끝나지 않았습니다. 확대해 보니 얼굴이 뭉개져 투구의 코가리개가 코와 붙었고, 치마 끝에는 앞뒤 방향이 뒤집힌 면이 125개 생겼습니다. 전체 면적에서는 0.1% 미만일 수 있지만, 카메라가 얼굴과 치마 끝에 가까워지는 보스전에서는 바로 보이는 오류입니다([영상 4:06](https://youtu.be/ajpxd6vFD0s?t=246)).

따라서 자동 검사와 사람의 시각 검사를 분리해야 합니다.

- 자동 검사: 폴리곤 수, 비정상 면, 뒤집힌 노멀, 구멍, 스킨 가중치, UV 누락을 확인합니다.
- 근접 카메라 검사: 얼굴·손·무기·의상 끝처럼 화면에서 크게 보이는 영역을 확인합니다.
- 애니메이션 검사: 관절 회전, 무기 휘두르기, 충돌 시 변형과 클리핑을 확인합니다.
- 실제 엔진 검사: LOD, 셰이더, 텍스처 메모리, 프레임 시간까지 확인합니다.

## 생성 모델은 모양만 만들고, 게임 에셋은 파이프라인이 만든다

영상 후반부에서 Direct3D-V3는 형태만 만들고 색을 칠해 주지 않는다고 설명합니다. 기존 게임 색상을 옮겼지만 생성된 형태가 달라 얼굴 색이 어긋났고, 별도의 `UltraTex` 도구로 이미지 한 장에서 색을 입혔습니다([영상 4:30](https://youtu.be/ajpxd6vFD0s?t=270)).

UltraTex 결과는 사슬 갑옷, 녹슨 철판, 칼의 무늬와 이미지에 없던 등 뒤까지 채색했다고 소개되며, 한 마리에 약 2분이 걸렸다고 합니다([영상 4:41](https://youtu.be/ajpxd6vFD0s?t=281)). 여기서도 색상 생성은 텍스처 좌표, 재질 슬롯, 기존 게임의 팔레트와 맞추는 통합 작업이 필요합니다.

```mermaid
flowchart TD
    A[참조 이미지] --> B[AI 3D 형상 생성]
    B --> C[리토폴로지·노멀·UV 정리]
    C --> D[텍스처·재질 생성]
    D --> E[기존 게임 팔레트와 정합]
    E --> F[리깅·애니메이션]
    F --> G[LOD·충돌·엔진 임포트]
    G --> H[보스전 카메라 검수]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef ai fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef cleanup fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef integrate fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef final fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B,D ai
    class C cleanup
    class E,F,G integrate
    class H final
```

영상의 결론도 이 파이프라인과 같습니다. 몬스터 모양만 보면 Direct3D-V3로 갈아탈 만하지만, 애니메이션풍 인간 캐릭터의 뒷모습 보존은 아직 부족했고, 고밀도 메시를 가볍게 다듬고 색칠하는 작업이 남았습니다. 생성은 시작일 뿐이며 실제 게임 투입에는 리토폴로지와 텍스처링이라는 추가 숙제가 필요하다는 평가입니다([영상 5:00](https://youtu.be/ajpxd6vFD0s?t=300), [영상 5:18](https://youtu.be/ajpxd6vFD0s?t=318)).

## 핵심 요약

- Direct3D-V3는 영상 사례에서 단일 이미지로 매우 높은 메시 밀도의 3D 보스를 생성했습니다.
- 고블린 보스는 약 28.6만 개에서 647만 개로 메시 밀도가 증가해 얼굴과 갑옷 디테일이 좋아졌습니다.
- 최고 단계의 1,227만 개 메시도 시각적 이득이 작아 기본 단계를 선택했습니다.
- 애니메이션풍 인간 캐릭터는 한 장의 앞모습 정보에 묶여 뒷머리와 실루엣이 사라지는 멀티뷰 한계를 보였습니다.
- 647만 개 메시를 약 4만 개로 줄이는 리토폴로지와 22개 관절·11개 동작의 리깅이 필요했습니다.
- 구멍, 뒤집힌 면, 얼굴 뭉개짐, 텍스처 색상 불일치가 생성 이후 검수에서 발견되었습니다.
- AI 3D 생성 결과는 게임용 완성 에셋이 아니라 리토폴로지·UV·텍스처·리깅·LOD·엔진 검수의 입력으로 보는 편이 안전합니다.

## 결론

Direct3D-V3 사례가 보여 주는 가장 중요한 교훈은 “더 촘촘한 메시가 곧 더 좋은 게임 에셋은 아니다”라는 점입니다. 고블린처럼 한 장의 이미지에서 실루엣과 디테일이 잘 드러나는 대상에는 강력하지만, 머리카락·의상·뒷모습처럼 보이지 않는 정보를 복원해야 하는 캐릭터에는 멀티뷰 입력이나 수작업 보완이 필요합니다.

실제 게임 파이프라인에서는 생성 모델의 결과를 그대로 임포트하지 말고, 시각적 기준을 정한 뒤 리토폴로지, 텍스처링, 리깅, LOD, 근접 카메라 검수를 순서대로 통과시켜야 합니다. AI 모델의 성능을 평가할 때도 생성 이미지의 디테일뿐 아니라 최종 게임 에셋으로 전환하는 데 걸리는 전체 비용을 함께 계산해야 합니다.
