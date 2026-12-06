---
title: "Charakuru v2.0.0: AI 에이전트로 한 장의 캐릭터 이미지를 VRM 아바타로 만드는 파이프라인"
description: "Charakuru v2.0.0의 Claude·Codex 연동과 Tripo Studio MCP 기반 7단계 제작 흐름을 살펴보고, 이미지 생성부터 메시·리깅·표정·VRM 1.0 내보내기까지의 검수 포인트를 정리합니다."
pubDate: 2026-12-07
category: graphics-ai
tags: ["AI 게임 개발", "VRM", "3D 아바타", "캐릭터 모델", "Blender", "MCP"]
heroImage: "./charakuru-ai-vrm-avatar-pipeline-hero.webp"
source: "https://x.com/Dstudio_ai/status/2129579807193350314"
---

![한 장의 캐릭터 일러스트가 4방향 이미지, 3D 메시, 리깅, 표정과 VRM 아바타로 변환되는 과정](./charakuru-ai-vrm-avatar-pipeline-hero.webp)

캐릭터 일러스트를 VRM 아바타로 만들려면 3D 모델 하나만 생성하면 끝나는 것이 아닙니다. 얼굴과 몸의 방향별 이미지, 메시 분할, UV와 텍스처, 본과 웨이트, 머리카락과 치마의 스프링 본, 표정과 입 모양, 실제 움직임 검수까지 이어져야 합니다.

X 게시물에서 소개한 `Charakuru v2.0.0`은 이 과정을 AI 에이전트가 수행하는 제작 키트입니다. Claude와 Codex를 선택할 수 있고, 최신 Tripo Studio MCP 방식으로 3D 모델 생성 단계를 연결한다고 발표했습니다. 공식 저장소 기준으로 최종 결과는 VRM 1.0 아바타이며, 방송 소프트웨어·뷰어·게임 등 VRM을 지원하는 환경에서 사용할 수 있습니다.

<!--more-->

## Sources

- [X 게시물: Charakuru v2.0.0 출시](https://x.com/Dstudio_ai/status/2129579807193350314)
- [Charakuru 공식 저장소](https://github.com/nanocle/Charakuru)
- [Charakuru 한국어 README](https://github.com/nanocle/Charakuru/blob/main/README.ko.md)
- [Charakuru 시작하기 문서](https://github.com/nanocle/Charakuru/blob/main/docs/getting-started.md)
- [Charakuru Codex 설정 문서](https://github.com/nanocle/Charakuru/blob/main/docs/setup-codex.md)

## Charakuru v2.0.0이 해결하려는 문제

X 게시물은 `きゃらくる / Charakuru v2.0.0` 출시와 함께 Claude 지원, Codex와 Claude 선택, 최신 Tripo Studio MCP 방식으로의 전환을 핵심 변경점으로 소개합니다([게시물 원문](https://x.com/Dstudio_ai/status/2129579807193350314)).

공식 README는 Charakuru를 한 장의 전신 캐릭터 이미지에서 VRM 1.0 아바타를 만드는 키트로 설명합니다. PC에서 실행하는 제작 앱과 AI 에이전트가 따르는 Skills로 구성되며, 에이전트는 이미지 생성, Tripo 3D 모델 제작, 모델 조립, 본 설정, 흔들리는 부위 설정, 표정 제작을 순서대로 수행합니다.

중요한 점은 완전 자동 생성이 아니라 단계별 확인 구조입니다. 에이전트가 한 단계를 끝내면 사용자가 앱에서 결과를 확인하고, 수정 요청을 보낸 뒤 다음 단계로 넘어갑니다. 머리 메시만 다시 만들거나 특정 이미지 한 장만 다시 그리는 부분 재작업도 가능합니다.

```mermaid
flowchart LR
    A[전신 캐릭터 이미지] --> B[Charakuru 제작 앱]
    B --> C[Claude 또는 Codex]
    C --> D[Skills 기반 작업 수행]
    D --> E[Tripo·Blender·VRM 도구]
    E --> F[단계별 결과 검수]
    F -->|수정 요청| C
    F -->|통과| G[VRM 1.0 내보내기]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef app fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef tool fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef check fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B,C,D app
    class E tool
    class F check
    class G output
```

## 7단계 제작 파이프라인

Charakuru의 제작 과정은 공식 README에서 7단계로 나뉩니다. 각 단계는 다음 단계의 입력이 되므로, 마지막에 한꺼번에 고치는 것보다 현재 단계에서 오류를 잡는 편이 효율적입니다.

### 1. Source: 보존할 특징 정의

먼저 전신 캐릭터 이미지를 불러오고, 반드시 유지해야 할 특징을 텍스트로 기록합니다. 눈 색이 서로 다르거나, 특정 리본·문양·헤어스타일이 중요하다면 이 단계에서 명시해야 이후 이미지 생성과 모델링의 기준이 됩니다.

### 2. Images: 머리와 몸의 4방향 이미지 생성

에이전트는 머리와 몸을 각각 앞·왼쪽·오른쪽·뒤에서 본 이미지로 그립니다. 총 8장을 원본과 나란히 확인하고, 문제가 있는 이미지를 표시해 다시 그리도록 요청할 수 있습니다.

이 단계는 단순한 자료 생성이 아니라 멀티뷰 일관성을 확보하는 단계입니다. 앞모습에는 보이지만 뒤에서는 보이지 않는 장식, 머리카락의 연결, 옷의 좌우 구조를 확인해야 다음 3D 메시가 특정 방향에만 맞는 문제를 줄일 수 있습니다.

### 3. Mesh check: Tripo 메시 확인

8방향 이미지를 바탕으로 Tripo가 머리와 몸의 3D 메시를 만듭니다. 앱에서 모델을 회전해 확인하고, 버텍스·폴리곤·재질 수를 확인한 뒤 머리와 몸을 사용할지 결정합니다. 머리만 또는 몸만 다시 생성할 수도 있습니다.

### 4. Proportions: 분할·UV·텍스처·조립

선택한 모델을 머리와 몸으로 나누고 UV와 텍스처를 만든 뒤 하나의 캐릭터로 조립합니다. 사용자는 머리와 몸의 크기와 위치를 조정하며, 자유 시점·정면·측면과 높이 스케일을 이용해 비율을 확인합니다.

### 5. Rigging: 본·웨이트·스프링 본

표준 본과 머리카락·치마처럼 흔들리는 부위의 본을 설정합니다. 팔, 팔꿈치, 무릎, 몸통 회전, 머리 기울이기를 움직여 관절 변형을 확인하고, 스프링 본이 자연스럽게 움직이는지도 검사합니다.

### 6. Expressions: 표정과 입 모양

웃음, 화남, 슬픔, 놀람, 눈 깜빡임과 윙크를 하나씩 확인합니다. 표정 강도를 조절하고 A·I·U·E·O 입 모양과 자동 깜빡임도 확인합니다. 이상이 있으면 표정만 다시 제작할 수 있습니다.

### 7. Test: 동작과 메타데이터 확인

걷기와 대기 같은 동작으로 몸과 얼굴이 함께 자연스럽게 움직이는지 확인합니다. 사용자 VRMA 동작도 시험할 수 있으며, VRM 모델 이름·작성자·이용 조건을 입력한 뒤 완성 상태로 표시합니다.

```mermaid
flowchart TD
    A[1. Source<br>원본·보존 특징] --> B[2. Images<br>머리·몸 4방향씩]
    B --> C[3. Mesh check<br>Tripo 메시 회전 검사]
    C --> D[4. Proportions<br>분할·UV·텍스처·비율]
    D --> E[5. Rigging<br>본·웨이트·스프링 본]
    E --> F[6. Expressions<br>표정·입 모양]
    F --> G[7. Test<br>동작·메타데이터·완료]
    B -->|이미지 재생성| B
    C -->|머리 또는 몸만 재생성| C
    F -->|표정 다시 제작| F

    classDef source fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef image fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef mesh fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef rig fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef final fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A source
    class B image
    class C,D mesh
    class E,F rig
    class G final
```

## AI 에이전트가 Blender를 조작하는 방식

Charakuru의 특징은 사용자가 Blender를 직접 열어 본을 배치하고 VRM을 내보내는 것이 아니라, 에이전트가 Blender를 조작하도록 절차를 모아 둔 점입니다. 공식 README는 Blender가 본, 스프링 본, 표정과 VRM 내보내기에 사용되지만 제작자는 앱에서 결과를 확인한다고 설명합니다.

이 구조에서 Skills는 단순한 프롬프트가 아닙니다. 메시 분할, UV, 텍스처, 본, 웨이트, 흔들리는 부위, 표정 제작의 순서와 설정을 반복 가능한 작업 절차로 묶습니다. 사용자는 각 단계의 결과를 보고 “머리카락을 다시 만들기”, “눈 표정만 수정하기”처럼 범위를 좁혀 요청할 수 있습니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as Claude·Codex
    participant T as Tripo Studio MCP
    participant B as Blender·VRM 도구
    participant App as Charakuru 앱
    U->>App: 전신 이미지와 특징 입력
    U->>A: 다음 단계 요청 복사
    A->>T: 머리·몸 메시 생성 요청
    T-->>A: 3D 모델 반환
    A->>B: 분할·UV·리깅·표정 작업
    B-->>App: 결과 화면 표시
    App-->>U: 단계별 검수
    U->>A: 통과 또는 부분 수정 요청
    A->>B: 필요한 단계만 재작업
```

## 실제 사용에 필요한 환경

공식 저장소의 요구사항은 Windows 또는 macOS PC, Claude Code 또는 Codex, Tripo Studio 계정, 사용 권한이 있는 전신 캐릭터 이미지입니다. Tripo로 3D 모델을 생성할 때 크레딧이 사용됩니다.

에이전트가 준비하는 구성 요소에는 Node.js, Blender, Blender용 VRM 애드온, Tripo Studio MCP가 포함됩니다. Claude Code를 사용하는 경우 이미지 생성에 Claude in Chrome도 필요하다고 안내합니다. Codex 설정 문서는 Codex를 에이전트로 선택하는 설정 경로를 별도로 설명합니다.

설치 요청은 다음처럼 시작할 수 있습니다.

```text
Set up the kit from https://github.com/nanocle/Charakuru and start the app.
```

앱은 로컬 PC에서 실행되며 기본 주소는 `http://127.0.0.1:8766/app/`입니다. Tripo Studio MCP 로그인은 사용자가 직접 수행해야 하고, 앱에서 처음으로 사용할 에이전트와 이미지 생성 방식을 선택합니다.

## 최종 결과와 라이선스

공식 README는 완성 모델이 약 10만 폴리곤이며, Tripo의 Smart Mesh로 만든 쿼드 기반 메시를 사용한다고 설명합니다. 본과 스프링 본, 표정을 포함한 VRM 1.0 파일로 내보낼 수 있어 방송 소프트웨어, VRM 뷰어, 게임과 같은 호환 환경에 활용할 수 있습니다.

라이선스는 다음 조건을 확인해야 합니다.

- 개인 또는 업무 용도로 무료 사용이 가능합니다.
- 연간 매출 또는 총 모금액이 1억 엔 이상인 사업자는 업무 사용 전에 별도 계약이 필요합니다.
- Charakuru로 만든 모델은 판매·배포할 수 있습니다.
- 키트 자체를 재배포하거나 다른 제품·서비스에 포함하는 것은 허용되지 않습니다.
- 번들 에셋만 따로 추출해 재배포할 수 없습니다.

즉, 제작된 VRM 캐릭터의 권리와 제작 키트 자체의 재배포 권리는 구분해야 합니다. 자신의 캐릭터를 판매하는 것과 Charakuru 키트를 상품에 포함해 재배포하는 것은 서로 다른 행위입니다.

```mermaid
flowchart TD
    A[Charakuru로 VRM 제작] --> B{무엇을 배포하는가?}
    B -->|자신이 만든 VRM 모델| C[판매·배포 가능<br>라이선스 조건 확인]
    B -->|Charakuru 키트 자체| D[재배포 금지]
    B -->|번들 에셋만 추출| E[별도 추출·재배포 금지]
    C --> F{매출 또는 총 모금액<br>1억 엔 이상 사업자?}
    F -->|예| G[업무 사용 전 별도 계약]
    F -->|아니오| H[조건 내 무료 사용]

    classDef start fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef decision fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef allowed fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    classDef blocked fill:#FDECEF,stroke:#C2416C,color:#4A1728
    class A start
    class B,F decision
    class C,H allowed
    class D,E,G blocked
```

## 핵심 요약

- Charakuru v2.0.0은 Claude와 Codex를 선택해 사용할 수 있는 AI VRM 아바타 제작 키트입니다.
- 최신 Tripo Studio MCP 방식으로 3D 모델 생성 단계를 연결하고, Blender는 에이전트가 조작합니다.
- 전신 이미지에서 시작해 4방향 이미지, 머리·몸 메시, UV·텍스처, 비율, 리깅, 스프링 본, 표정, 테스트까지 7단계로 진행합니다.
- 각 단계 결과를 사용자가 확인하며, 이미지·머리 메시·몸 메시·표정만 부분적으로 다시 만들 수 있습니다.
- 최종 결과는 본·스프링 본·표정을 포함한 VRM 1.0 파일로 내보낼 수 있습니다.
- Windows·macOS, Node.js, Blender, VRM 애드온, Tripo Studio 계정과 사용 권한이 있는 전신 이미지가 필요합니다.
- 제작한 VRM 모델과 Charakuru 키트 자체의 라이선스는 다르므로 재배포 조건을 확인해야 합니다.

## 결론

Charakuru v2.0.0의 핵심은 AI가 캐릭터를 한 번에 완성한다는 데 있지 않습니다. 3D 모델 제작에 필요한 여러 단계를 Skills로 정리하고, 에이전트가 Blender와 Tripo를 조작하며, 사용자는 각 단계의 결과를 확인하는 검수 루프를 만든 점이 핵심입니다.

VRM 아바타를 직접 만들 때 가장 부담스러운 리깅·스프링 본·표정·내보내기 작업을 에이전트가 대신 수행할 수 있지만, 원본 이미지의 권리와 각 단계의 품질 검수는 여전히 사용자의 책임입니다. 캐릭터 한 장을 준비한 뒤 작은 테스트 아바타부터 만들어 보고, 멀티뷰·비율·관절 변형·표정·VRM 호환성을 순서대로 확인하는 방식이 현실적인 시작점입니다.
