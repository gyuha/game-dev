---
title: "Little City: 블록을 놓으면 마을이 자라는 코드 생성 3D 샌드박스"
description: "Threads에서 소개된 Little City를 실제 GitHub 저장소 기준으로 살펴봅니다. Three.js와 TypeScript로 블록을 배치하고, 규칙에 따라 건물과 주민이 생성되는 구조를 정리합니다."
pubDate: 2026-12-02
category: resources
tags: ["오픈소스", "Three.js", "TypeScript", "도시 건설", "절차적 생성", "게임 디자인"]
heroImage: "./little-city-code-generated-city-builder-hero.webp"
source: "https://www.threads.com/share/BATP0j9MGU"
---

![블록 배치로 코드 생성 도시가 자라나는 Little City 대표 이미지](./little-city-code-generated-city-builder-hero.webp)

작은 블록 몇 개를 놓았을 뿐인데 주변 구조에 맞춰 집과 탑이 생기고, 길이 연결되고, 주민이 마을 안을 걸어 다닌다면 도시 건설 게임의 진입 장벽은 크게 낮아집니다.

Threads의 `@sandpia_com`은 이런 방향의 오픈소스 3D 도시 건설 샌드박스 게임 [Little City](https://github.com/yaoderek/littlecity.io)를 소개했습니다. 저장소 README에 따르면 Little City는 브라우저와 모바일에서 실행되는 작은 도시 건설 장난감이며, 사용자가 블록을 배치하면 주변 환경에 따라 마을이 자라고 주민들이 이주해 생활합니다.

이 프로젝트의 핵심은 거대한 에셋 라이브러리가 아닙니다. 마을의 아트가 코드로 그려지고, 배치된 블록과 주변 맥락을 분석해 지붕·벽·지지대·장식·사람의 움직임을 파생시키는 규칙 시스템입니다.

<!--more-->

## Sources

- [원본 Threads 포스트](https://www.threads.com/share/BATP0j9MGU)
- [Little City GitHub 저장소](https://github.com/yaoderek/littlecity.io)
- [Little City 플레이 페이지](https://littlecity.io/)
- [Little City 설계 문서](https://github.com/yaoderek/littlecity.io/blob/main/docs/superpowers/specs/2026-11-19-little-city-design.md)
- [Little City 규칙 카탈로그](https://github.com/yaoderek/littlecity.io/blob/main/docs/superpowers/specs/2026-11-19-little-city-rule-catalogue.md)
- [프레임을 막지 않는 성능 개선 계획](https://github.com/yaoderek/littlecity.io/blob/main/docs/superpowers/plans/2026-11-23-perf-never-block-a-frame.md)

## Little City가 만드는 경험

README는 Little City를 “작은 손그림 도시 건설 게임”으로 소개합니다. 플레이어는 블록을 놓고, 만들어진 마을을 날아다니며 둘러볼 수 있습니다. 전체 마을을 자동으로 생성하는 `Grow a town` 기능과 마을을 초기화하는 장난스러운 기능도 제공됩니다.

저장소가 목표로 삼는 경험은 경제·점수·퀘스트를 관리하는 전통적인 시뮬레이션 게임과 다릅니다. 설계 문서는 이를 **pure toy**에 가깝게 정의하며, 돈이나 승패 조건 없이 배치와 관찰 자체를 즐기는 구조를 목표로 합니다.

```mermaid
flowchart LR
    A[빈 섬] --> B[블록 배치]
    B --> C[주변 구조 분석]
    C --> D[건물·길·장식 생성]
    D --> E[주민·새·배·조명 움직임]
    E --> F[마을을 관찰하고 다시 배치]
    F --> B

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef logic fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef world fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef loop fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B input
    class C logic
    class D,E world
    class F loop
```

이 방향은 “도시를 효율적으로 운영한다”보다 “내가 놓은 조각이 어떤 장소로 변하는지 발견한다”에 초점을 둡니다. 따라서 생성 규칙은 정답을 계산하기 위한 내부 시스템이면서 동시에 플레이어가 발견하는 콘텐츠 카탈로그가 됩니다.

## 블록을 건물로 바꾸는 규칙 시스템

설계 문서는 블록을 단순한 장식 오브젝트가 아니라 구조를 만드는 기본 단위로 정의합니다. 각 블록은 위치와 종류를 가지고, `Auto` 종류를 선택하면 주변 환경에 맞는 구조적 종류를 스스로 선택합니다.

저장되는 것은 플레이어가 배치한 블록과 선택한 색상 같은 입력입니다. 반대로 해석된 종류, 구조 그룹, 지붕, 지지대, 장식, 애니메이션은 월드에서 파생되는 값입니다. 이 구분 덕분에 플레이어의 입력을 보존하면서도 같은 마을을 다시 계산할 수 있습니다.

```mermaid
flowchart TD
    A[플레이어가 저장한 블록] --> B[격자 위치·종류·색상]
    B --> C[인접 블록·지형·물·길 분석]
    C --> D[구조 그룹화]
    D --> E[역할 판정]
    E --> F[지붕·벽·지지대 생성]
    F --> G[장식·사람·애니메이션 생성]

    classDef saved fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef analyze fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef derive fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef result fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B saved
    class C,D analyze
    class E,F,G derive
```

예를 들어 같은 집 블록이라도 주변에 높은 탑이 있으면 예배당처럼 보일 수 있고, 등대 옆이면 관리인의 집이 될 수 있습니다. 물가와 부두에 가까우면 보트하우스나 창고가 되고, 광장과 길의 관계에 따라 상점이나 여관이 될 수 있습니다. 규칙 카탈로그는 이런 역할을 우선순위와 조건으로 관리합니다.

중요한 것은 규칙이 플레이어가 놓은 블록을 몰래 삭제하거나 다른 입력으로 바꾸지 않는다는 점입니다. 플레이어의 배치는 원본으로 남고, 주변 맥락에 따라 파생된 외형만 바뀝니다. 이 원칙이 지켜져야 “내가 만든 마을”이라는 감각이 유지됩니다.

## 3D 공간을 읽는 격자와 수직성

설계 문서는 Little City의 세계를 정사각형 격자로 다룹니다. 하나의 셀은 `(x, y, z)` 위치를 가지며, `y`가 높이를 나타냅니다. 블록은 한 셀을 차지하고, 여러 블록이 이어지면 하나의 구조로 병합됩니다.

지형은 시드에서 생성되며, 물·섬·언덕·절벽을 제공합니다. 블록을 위로 쌓을 수 있고, 아치나 다리 같은 구조에는 지지대가 자동으로 생성됩니다. 그래서 사용자가 모든 기둥과 받침을 직접 배치하지 않아도 수직적인 마을을 만들 수 있습니다.

```mermaid
flowchart TD
    A[정사각형 격자] --> B[지형 높이와 물]
    B --> C[지면 위 블록 배치]
    C --> D{구조가 연결되는가}
    D -->|예| E[하나의 구조로 병합]
    D -->|아니오| F[독립 구조 유지]
    E --> G[지붕·아치·지지대 파생]
    F --> G
    G --> H[사람이 걸을 수 있는 길과 표면 계산]

    classDef grid fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef terrain fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    classDef structure fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef decision fill:#FFF4E5,stroke:#D97706,color:#4A2500
    class A,B grid
    class C,E,F,G structure
    class D decision
    class H terrain
```

이 구조는 일반적인 타일 조회 방식과 다릅니다. 설계 문서는 각각의 모서리 조합마다 미리 만든 타일을 선택하는 방식과, 블록 그룹의 형태를 분석해 작은 파츠와 생성기를 조합하는 방식을 비교한 뒤 후자를 선택합니다. 덕분에 적은 수의 생성기와 부품으로 다양한 마을 형태를 표현할 수 있지만, 계산된 느낌을 줄이기 위한 손그림식 불규칙성도 함께 필요합니다.

## 아트 에셋 대신 코드로 그리는 마을

README는 마을의 아트 파일을 두지 않고 모든 선을 코드로 그린다고 설명합니다. 설계 문서도 잉크 선, 계단식 색조, 종이 질감, 시드 기반의 불완전함을 사용해 손그림 분위기를 만드는 방향을 제시합니다.

이 접근은 3D 모델과 텍스처를 많이 준비하는 방식과 다른 장단점이 있습니다.

### 장점

- 저장소에 대형 이미지·모델 에셋을 넣지 않아도 됩니다.
- 색상, 선 두께, 질감, 변형 정도를 규칙과 함께 조절할 수 있습니다.
- 새로운 건물 종류를 추가할 때 모델 제작보다 생성 규칙과 파츠 조합에 집중할 수 있습니다.
- 같은 시드를 사용하면 동일한 마을을 재현하기 쉽습니다.

### 주의할 점

- 생성 규칙이 많아질수록 우선순위와 충돌 해결이 어려워집니다.
- 코드로 만든 불규칙성이 진짜 손그림처럼 보이려면 의도적인 변형 범위를 설계해야 합니다.
- 건물·사람·장식이 모두 생성되면, 결과를 사람이 읽을 수 있는 시각적 계층으로 정리해야 합니다.

```mermaid
flowchart LR
    A[스타일 파라미터] --> D[코드 기반 지오메트리]
    B[월드 시드] --> D
    C[구조 규칙] --> D
    D --> E[잉크 선·색조·질감]
    E --> F[손그림풍 3D 마을]

    classDef source fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef generate fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef style fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B,C source
    class D generate
    class E style
    class F output
```

## 주민과 살아 있는 마을

Little City의 목표는 정적인 디오라마에 머물지 않는 것입니다. 설계 문서는 바람에 흔들리는 요소, 해 질 녘 조명, 새, 보트, 실제 경로를 따라 걷는 사람을 주요 애니메이션으로 제시합니다.

여기서 “사람이 이주해 생활한다”는 Threads 원문의 표현은 단순히 NPC를 화면에 배치한다는 뜻보다, 완성된 구조를 읽어 이동 경로와 생활 장면을 파생한다는 설계 방향으로 이해하는 것이 안전합니다. 저장소 문서는 건물의 문과 지붕 테라스, 길·광장·정원 같은 바닥 표면을 사람 이동의 연결 요소로 다룹니다.

```mermaid
flowchart TD
    A[건물과 지형 생성] --> B[걸을 수 있는 표면 추출]
    B --> C[길·광장·정원 연결]
    C --> D[건물 입구·출구·테라스 연결]
    D --> E[주민 경로 계산]
    E --> F[걷기·생활·장면 연출]

    classDef world fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef path fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef agent fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef scene fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B world
    class C,D path
    class E agent
    class F scene
```

이런 생명감은 NPC의 수만 늘린다고 만들어지지 않습니다. 플레이어가 배치한 구조에 맞는 경로가 생기고, 그 경로를 따라 주민이 움직이며, 저녁이 되면 조명과 장식이 바뀌어야 합니다. 즉 도시의 “살아 있음”은 AI 하나의 기능이 아니라 지형·건물·경로·시간대 시스템의 결합입니다.

## 결정론과 성능: 예쁜 결과를 매번 같은 비용으로 만들기

설계 문서의 중요한 제약 중 하나는 마을 로직에서 `Math.random()`이나 벽시계 시간을 사용하지 않는 것입니다. 대신 월드 시드, 규칙 ID, 셀 위치를 기반으로 한 시드 난수를 사용해 같은 입력이 같은 결과를 내도록 합니다.

```mermaid
flowchart LR
    A[월드 시드] --> D[시드 난수]
    B[규칙 ID] --> D
    C[셀 위치] --> D
    D --> E[장식·역할·변형 선택]
    E --> F[같은 입력 = 같은 마을]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef random fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B,C input
    class D,E random
    class F output
```

결정론은 저장·재현·테스트에 유리합니다. 먼 곳의 블록을 수정했다고 가까운 건물의 장식이 매번 달라지면 플레이어는 규칙을 학습할 수 없습니다. 반대로 같은 월드와 입력으로 같은 결과가 나오면, 생성 규칙을 발견하는 과정이 게임의 콘텐츠가 됩니다.

성능 측면에서는 첫 방문에 마을이 자라거나 블록을 배치할 때 모든 계산을 한 프레임에 몰아넣지 않는 것이 중요합니다. 저장소의 성능 계획은 성장 재생에 프레임별 시간 예산을 두고, 무거운 dressing 작업을 몇 프레임에 나누며, 고스트 미리보기와 사운드 초기화도 입력 이벤트를 막지 않도록 지연하는 방향을 설명합니다.

```mermaid
flowchart TD
    A[블록 배치 또는 마을 성장] --> B[즉시 처리: 형태 계산]
    B --> C{프레임 예산 잔여}
    C -->|있음| D[일부 장식·경로 처리]
    C -->|없음| E[다음 프레임으로 작업 이월]
    D --> F[화면 갱신]
    E --> F
    F --> G{남은 작업}
    G -->|예| C
    G -->|아니오| H[안정된 마을]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef immediate fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef budget fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B,D,E immediate
    class C,G budget
    class F,H output
```

이 방식은 최종 결과를 바꾸지 않고 계산 시점을 분산합니다. 플레이어는 한 프레임의 긴 멈춤 대신, 형태가 먼저 나타나고 장식과 주민이 잠시 뒤 따라오는 자연스러운 성장을 보게 됩니다.

## 실행 방법과 저장소 구조

README 기준으로 Little City는 Node.js 22.12 이상, TypeScript, Vite, Vitest, Playwright와 Three.js를 사용합니다. 저장소의 `main` 브랜치에는 소스가 있고, 빌드된 사이트는 `gh-pages` 브랜치에서 제공됩니다.

```sh
git clone https://github.com/yaoderek/littlecity.io.git
cd littlecity.io
npm install
npm run dev
```

검증은 다음 명령으로 실행할 수 있습니다.

```sh
npm run check
```

README는 `npm run check`가 타입 검사·린트·테스트를 수행한다고 안내합니다. 공개 저장소를 기반으로 실험할 때는 원본 프로젝트의 `.env.production`과 분석 키를 그대로 사용하지 말고, 자신의 배포 환경에 맞는 설정으로 교체해야 합니다.

## 오픈소스 프로젝트로서의 의미

Little City는 도시 건설 게임을 만드는 방법을 “많은 모델과 텍스처를 준비하는 일”에서 “작은 규칙과 생성기를 설계하는 일”로 옮깁니다. 이 접근은 다음과 같은 프로토타이핑에 특히 적합합니다.

- 블록 배치만으로 건물이 변하는 게임플레이 실험
- 절차적 생성과 손그림풍 렌더링의 결합
- NPC 경로와 도시 구조의 관계 검증
- 에셋 제작 비용을 낮춘 브라우저 게임 제작
- 규칙 카탈로그를 콘텐츠 업데이트처럼 확장하는 프로젝트

반대로 완전히 정해진 아트 디렉션이나 정밀한 건물별 연출이 핵심이라면, 코드 생성만으로 모든 요구를 충족하기는 어렵습니다. 생성 규칙이 늘어날수록 디버깅과 우선순위 관리가 콘텐츠 제작의 중요한 부분이 되기 때문입니다.

## 핵심 요약

1. Little City는 블록을 배치하면 주변 규칙에 따라 건물과 마을이 파생되는 브라우저 기반 3D 샌드박스입니다.
2. TypeScript와 Three.js를 사용하며, 마을의 아트를 코드로 생성해 에셋 의존성을 낮춥니다.
3. 플레이어 입력과 파생 결과를 분리해 블록 배치는 보존하고 지붕·지지대·장식·역할은 다시 계산합니다.
4. 격자·지형·수직 구조·길·광장·건물 연결이 주민 이동과 도시의 생명감을 함께 만듭니다.
5. 시드 기반 결정론은 같은 마을을 재현하고, 규칙을 발견 가능한 콘텐츠로 만듭니다.
6. 프레임별 시간 예산과 단계적 dressing은 마을 성장과 블록 배치 중 긴 멈춤을 줄입니다.
7. MIT 라이선스와 공개 소스 덕분에 직접 실행하고 규칙 기반 도시 생성 실험을 확장할 수 있습니다.

## 결론

Little City의 흥미로운 점은 도시를 완성된 건물의 집합으로 보지 않는다는 데 있습니다. 플레이어가 놓는 것은 단순한 블록이지만, 게임은 그 주변 관계를 읽어 집·상점·예배당·항구·다리와 주민의 생활 장면으로 확장합니다.

이 구조는 작은 게임을 만들 때 특히 강력한 아이디어를 줍니다. 콘텐츠를 하나씩 손으로 만드는 대신, 플레이어 입력을 보존하는 기본 데이터와 그 입력을 풍부하게 해석하는 규칙을 분리할 수 있습니다. Little City는 그 원리를 손그림풍 3D 도시와 브라우저 실행 환경에 적용한 오픈소스 실험으로 볼 수 있습니다.
