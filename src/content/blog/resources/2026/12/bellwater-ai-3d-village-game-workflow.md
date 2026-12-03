---
title: "Bellwater: AI로 3일 만에 만든 3D 마을 게임에서 배운 제작 스킬의 역할"
description: "사냥·농사·자원 관리가 있는 3D 마을 게임 Bellwater 제작 사례를 통해 AI 스킬이 건축 순서, 캐릭터 스케일, 통과 가능한 문과 UI 가독성을 어떻게 통제하는지 살펴봅니다."
pubDate: 2026-12-03
category: resources
tags: ["AI 게임 개발", "3D 게임", "게임 프로토타이핑", "게임 제작 워크플로", "게임 스킬"]
heroImage: "./bellwater-ai-3d-village-game-workflow-hero.webp"
source: "https://youtube.com/shorts/hEwQS3oQ9dk?si=wX4fWSb8bmKIkymG"
---

![AI 제작 스킬과 3D 마을 게임의 건축·농사·사냥 시스템을 보여 주는 대표 이미지](./bellwater-ai-3d-village-game-workflow-hero.webp)

3D 게임을 AI로 빠르게 만들 때 가장 어려운 부분은 아이디어를 화면에 띄우는 일이 아닙니다. 집을 세웠을 때 지붕이 공중에 뜨지 않아야 하고, 문은 캐릭터가 실제로 통과할 수 있어야 하며, 농사와 자원 관리가 서로 연결되어야 합니다.

`Bellwater` 제작 사례를 소개한 Shorts 영상은 AI를 이용해 사냥, 농사, 자원 관리와 성장 요소가 있는 3D 마을 게임을 3일 만에 만들었다고 설명합니다. 이 사례의 핵심은 단순히 짧은 프롬프트를 입력한 것이 아니라, AI에게 게임 제작 규칙을 전달하는 스킬을 사용했다는 점입니다.

<!--more-->

## Sources

- [영상: AI로 3일 만에 만든 3D 마을 게임, Bellwater 제작 스킬 공개](https://youtube.com/shorts/hEwQS3oQ9dk?si=wX4fWSb8bmKIkymG)

## Bellwater가 보여 주는 3D 마을 게임의 범위

영상에 따르면 Bellwater는 한 사람이 AI를 활용해 3일 만에 제작한 3D 마을 게임입니다. 짧은 영상에서 언급된 게임 요소는 사냥, 농사, 자원 관리, 성장 시스템입니다([영상 0:00](https://youtu.be/hEwQS3oQ9dk?t=0)).

여기서 중요한 것은 “3일 만에 완성된 상용 게임”이라고 해석하면 안 된다는 점입니다. 영상 후반부에서 게임 자체는 아직 공개 전이라고 밝히고 있습니다([영상 0:38](https://youtu.be/hEwQS3oQ9dk?t=38)). 따라서 이 사례는 출시 품질을 증명하는 사례라기보다, AI를 이용한 초기 프로토타이핑과 제작 지침의 효과를 보여 주는 사례로 보는 편이 정확합니다.

```mermaid
flowchart LR
    A[3D 마을 아이디어] --> B[건축·생활 시스템]
    B --> C[사냥]
    B --> D[농사]
    B --> E[자원 관리]
    C --> F[성장 루프]
    D --> F
    E --> F
    F --> G[플레이 가능한 프로토타입]

    classDef idea fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef system fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef loop fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A idea
    class B,C,D,E system
    class F loop
    class G output
```

## 3D 건축에서 스킬이 필요한 이유

영상은 3D 게임에서 집 하나 짓는 일이 생각보다 어렵다고 지적합니다. 지붕이 공중에 뜨거나 문이 막혀 주민이 들어가지 못하는 문제가 대표적인 예입니다([영상 0:07](https://youtu.be/hEwQS3oQ9dk?t=7)). 겉으로 보기에 그럴듯한 모델을 생성하는 것과, 게임 월드에서 실제로 사용할 수 있는 건물을 배치하는 것은 다른 문제입니다.

이때 영상에서 공개한 집 제작 스킬은 외형부터 만들지 않습니다. 먼저 문 높이와 캐릭터 키를 정하고, 주민이 문을 통과하는지부터 보장하라고 지시합니다([영상 0:15](https://youtu.be/hEwQS3oQ9dk?t=15)). 이 순서는 장식 중심의 생성이 아니라 플레이어와 오브젝트 사이의 상호작용을 우선하는 방식입니다.

```mermaid
flowchart TD
    A[캐릭터 키 정의] --> B[문 높이·폭 정의]
    B --> C[충돌 영역과 통과 경로 확인]
    C --> D{주민이 통과하는가?}
    D -->|아니오| E[문·충돌·스케일 수정]
    E --> B
    D -->|예| F[기초 배치]
    F --> G[기둥 배치]
    G --> H[지붕 배치]
    H --> I[외형 장식과 재질 추가]

    classDef scale fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef check fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef fix fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef build fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef finish fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B scale
    class C,D check
    class E fix
    class F,G,H build
    class I finish
```

이 원칙은 다른 3D 오브젝트에도 적용할 수 있습니다. 계단은 캐릭터의 발 높이와 맞아야 하고, 작업대는 상호작용 지점이 손 위치와 어긋나지 않아야 하며, 침대나 의자는 캐릭터 애니메이션이 사용할 공간을 남겨야 합니다. 즉 스킬은 “집을 예쁘게 만들어라”가 아니라 “게임 규칙 안에서 통과·충돌·상호작용이 먼저 성립하게 만들어라”라고 요구해야 합니다.

## 기초·기둥·지붕 순서가 중요한 이유

영상은 집을 짓는 장면을 기초, 기둥, 지붕 순서로 만들도록 스킬에 적었다고 설명합니다([영상 0:26](https://youtu.be/hEwQS3oQ9dk?t=26)). 이 순서는 단순한 작업 목록이 아니라 공간 구조를 안정시키는 의존성 순서입니다.

- **기초**는 건물이 놓일 지면과 바닥 높이를 결정합니다.
- **기둥**은 벽과 지붕이 참조할 수 있는 수직 기준을 만듭니다.
- **지붕**은 기둥과 벽의 경계가 정해진 뒤 배치해야 부유하거나 관통하는 문제가 줄어듭니다.
- **장식**은 플레이 공간과 충돌 구조가 확정된 뒤 추가해야 합니다.

AI 에이전트에게 이 순서를 명시하면 한 번의 거대한 생성 요청보다 단계별 검증이 쉬워집니다. 각 단계가 끝날 때 스크린샷, 충돌 검사, 플레이어 이동 확인을 넣으면 생성 결과가 틀렸을 때 어느 단계에서 문제가 생겼는지 추적할 수 있습니다.

```mermaid
flowchart LR
    A[지면·기초] --> B[수직 구조·기둥]
    B --> C[벽·개구부]
    C --> D[지붕]
    D --> E[재질·장식]
    E --> F[이동·충돌·상호작용 테스트]
    F -->|실패| B
    F -->|통과| G[다음 건물 또는 게임 루프 연결]

    classDef base fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef structure fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef polish fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef test fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef done fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A base
    class B,C,D structure
    class E polish
    class F test
    class G done
```

## AI 스킬은 프롬프트보다 작업 계약에 가깝다

영상은 집 제작 스킬을 AI에게 주는 작업 설명서라고 표현합니다([영상 0:15](https://youtu.be/hEwQS3oQ9dk?t=15)). 일반 프롬프트가 결과물의 모양을 설명한다면, 스킬은 작업 순서, 우선순위, 금지해야 할 실패, 검증 방법을 반복해서 적용할 수 있는 형태로 묶습니다.

3D 건축 스킬을 설계한다면 다음 항목을 명시할 수 있습니다.

1. 기준 캐릭터의 높이와 이동 캡슐을 먼저 정의한다.
2. 문과 통로의 최소 크기를 캐릭터 기준으로 계산한다.
3. 기초·기둥·벽·지붕 순서로 생성한다.
4. 각 단계마다 지면 접촉과 충돌 영역을 확인한다.
5. 마지막에 재질, 조명, 장식, UI를 추가한다.
6. 낮은 대비의 배경에서도 메뉴와 상호작용 표시가 보이는지 테스트한다.

이런 계약이 있으면 AI가 매번 다른 방식으로 건물을 만들더라도 최소한의 플레이 가능성 기준을 공유할 수 있습니다. 반대로 “예쁜 중세 마을을 만들어 줘”만 전달하면 스크린샷은 그럴듯해도 실제 이동·충돌·상호작용은 빠질 수 있습니다.

## 여러 AI 도구를 역할별로 나누기

영상에서는 Bellwater 제작에 캐릭터, 3D, 음악, 효과음에 서로 다른 AI 도구를 사용했다고 설명합니다. 자막에서 언급된 도구는 캐릭터에 Tripo 3D, 음악에 Raps, 효과음에 ElevenLabs이며, 하나의 모델이 게임의 모든 부분을 만들었다고 말하지 않습니다([영상 0:33](https://youtu.be/hEwQS3oQ9dk?t=33)).

이런 분업은 도구별 강점을 이용하는 대신, 결과물을 하나의 게임 규칙과 스타일 안에서 통합해야 한다는 과제를 남깁니다. 캐릭터 모델의 키와 문 높이가 맞지 않으면 애니메이션과 건축이 충돌하고, 음악과 효과음의 음량·분위기가 따로 놀면 게임의 인상이 흐려집니다.

```mermaid
flowchart TD
    A[게임 규칙·스타일 가이드] --> B[3D 월드·건축]
    A --> C[캐릭터 제작]
    A --> D[음악 제작]
    A --> E[효과음 제작]
    B --> F[스케일·충돌 통합]
    C --> F
    D --> G[볼륨·분위기 통합]
    E --> G
    F --> H[플레이테스트]
    G --> H
    H --> I[수정 지시를 스킬에 반영]

    classDef guide fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef tool fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef integrate fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef test fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef loop fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A guide
    class B,C,D,E tool
    class F,G integrate
    class H test
    class I loop
```

## UI 가독성도 제작 스킬의 범위다

영상은 메뉴가 밝은 풀밭 위에서도, 어두운 물 위에서도 읽혀야 한다는 규칙을 소개합니다([영상 0:28](https://youtu.be/hEwQS3oQ9dk?t=28)). 이는 3D 마을 게임에서 UI를 월드와 분리된 마지막 장식으로 보지 않고, 다양한 배경과 함께 검증해야 한다는 뜻입니다.

실제 적용에서는 다음을 테스트할 수 있습니다.

- 밝은 지형·어두운 지형·수면 위에서 텍스트와 아이콘의 대비를 비교합니다.
- 선택 상태와 비활성 상태를 색상만으로 구분하지 않습니다.
- 카메라가 회전하거나 줌될 때 메뉴가 월드 오브젝트에 가려지지 않는지 확인합니다.
- 농사·사냥·건축처럼 서로 다른 게임 루프에서 동일한 조작 안내가 일관되게 보이는지 확인합니다.

## 핵심 요약

- Bellwater는 사냥, 농사, 자원 관리와 성장 요소를 포함한 3D 마을 게임 제작 사례입니다.
- 영상에서 말하는 3일은 AI를 활용한 프로토타이핑 사례이지, 누구나 동일한 기간에 출시 품질 게임을 만들 수 있다는 보장은 아닙니다.
- 건축 스킬은 외형보다 캐릭터 키, 문 크기, 통과 가능성, 충돌을 먼저 정의합니다.
- 집은 기초·기둥·지붕 순서로 만들고 각 단계에서 플레이 가능성을 검증해야 합니다.
- 캐릭터·3D·음악·효과음에 여러 AI 도구를 사용하더라도 최종 게임 규칙과 스타일 통합은 별도의 작업입니다.
- UI 대비와 배경별 가독성도 AI 제작 스킬에 포함해야 합니다.

## 결론

Bellwater 사례에서 가장 재사용할 만한 결과물은 3일이라는 숫자가 아니라 제작 스킬의 설계 방식입니다. AI에게 결과물의 외형만 요청하는 대신 기준 치수, 생성 순서, 실패 조건, 검증 절차를 작업 계약으로 제공하면 3D 게임 프로토타입의 반복 수정 비용을 줄일 수 있습니다.

다만 영상 자체가 게임의 공개 전 상태임을 밝히고 있으므로, 실제 프로젝트에서는 반드시 플레이테스트와 충돌 검증을 거쳐야 합니다. “AI가 마을을 만들어 준다”보다 “AI가 검증 가능한 작은 제작 단계를 빠르게 반복한다”라고 이해하는 것이 이 사례를 현실적으로 활용하는 방법입니다.
