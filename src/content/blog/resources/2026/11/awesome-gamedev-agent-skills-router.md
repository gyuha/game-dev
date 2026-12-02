---
title: "awesome-gamedev-agent-skills: 게임 엔진에 맞는 AI 스킬을 자동으로 고르는 라우터"
description: "Godot·Unity·Unreal·Three.js·Bevy·Roblox 등 12개 엔진을 지원하는 79개 게임 개발 스킬과 라우터의 구조, 설치 방법, 검증 결과를 정리합니다."
pubDate: 2026-11-29
category: resources
tags: ["AI 게임 개발", "게임 개발 도구", "코딩 에이전트", "Godot", "Unity", "Unreal Engine", "Three.js"]
heroImage: "./awesome-gamedev-agent-skills-router-hero.webp"
source: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills"
---

![게임 엔진과 개발 작업에 맞는 AI 스킬을 자동으로 연결하는 라우터 대표 이미지](./awesome-gamedev-agent-skills-router-hero.webp)

AI 코딩 에이전트에게 게임을 만들어 달라고 할 때 자주 생기는 문제는 필요한 지식이 부족해서가 아닙니다. 오히려 엔진 API, 장르 설계, 입력, 물리, UI, 저장, 최적화, 배포 등 너무 많은 지식이 한꺼번에 섞인다는 데 있습니다.

Godot 프로젝트에 Unity 예제를 적용하거나, Three.js 프로젝트에 Unreal 방식의 개념을 끌어오면 코드는 그럴듯해 보여도 실제 프로젝트에서는 바로 사용할 수 없습니다. 스킬을 많이 설치해도 에이전트가 어떤 내용을 먼저 읽어야 하는지 판단하지 못하면 컨텍스트만 커지고 선택 정확도는 떨어질 수 있습니다.

`gamedev-skills/awesome-gamedev-agent-skills`는 이 문제를 “게임 엔진과 작업을 감지해 필요한 최소 스킬을 선택하는 라우터”로 해결하려는 저장소입니다. README 기준으로 12개 엔진을 대상으로 79개의 스킬과 라우터를 제공하며, 엔진 기초·공통 개발 분야·장르·제작 워크플로를 조합합니다.

<!--more-->

## Sources

- [awesome-gamedev-agent-skills 공식 저장소](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
- [버전 지원표](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/docs/VERSION-SUPPORT.md)
- [평가 결과](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/evals/RESULTS.md)
- [라우터 스킬](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/router/SKILL.md)

## 저장소의 핵심 구조

이 저장소는 모든 정보를 하나의 거대한 게임 개발 문서에 넣지 않습니다. 스킬을 다음 네 가지 층으로 분리하고, 요청에 따라 필요한 조합만 읽도록 합니다.

```mermaid
flowchart TD
    A[사용자 요청과 프로젝트 파일] --> B[엔진 감지]
    B --> C[개발 분야 분류]
    C --> D[장르 분류]
    D --> E[워크플로 분류]
    E --> F[최소 스킬 조합]
    F --> G[에이전트가 코드 작성·검증]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef route fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B,C,D,E,F route
    class G output
```

### 엔진 스킬

프로젝트 파일을 보고 어떤 엔진인지 판단합니다.

- Godot: `project.godot`
- Unity: `Assets/`와 `ProjectSettings/ProjectVersion.txt`
- Unreal: `*.uproject`
- Phaser·PixiJS·Three.js: `package.json` 의존성
- Bevy: `Cargo.toml`의 Bevy 의존성
- Ebitengine: `go.mod`의 Ebitengine 의존성
- Defold: `game.project`
- LÖVE: `conf.lua` 또는 `main.lua`의 `love.*`
- pygame: `pygame` import
- Roblox: `.rbxl(x)` 또는 Rojo 프로젝트 파일

라우터는 엔진을 최대 하나로 선택하도록 설계되어 있습니다. 여러 엔진이 섞인 저장소라면 실제 실행 진입점과 의존성을 확인한 뒤 대상 프로젝트를 구분해야 합니다.

### 분야 스킬

엔진에 종속되지 않는 개념은 별도의 discipline 스킬로 제공합니다.

- `create-game-assets`: 일관된 게임 아트와 에셋 제작
- `game-ai`: 적·NPC AI, FSM, 인식, 조향, A* 경로 탐색
- `procedural-gen`: 시드 기반 생성, 던전, 노이즈, 전리품
- `save-systems`: 저장 슬롯, 자동 저장, 마이그레이션
- `shader-programming`: 디졸브, 아웃라인, Fresnel, 포스트 프로세싱
- `physics-tuning`: 고정 타임스텝, CCD, 감쇠, 솔버 반복
- `input-systems`: 액션 매핑, 데드존, 입력 버퍼, 리바인딩
- `game-feel`: 화면 흔들림, 히트스톱, 넉백, 트윈
- `game-ui-ux`: HUD, 메뉴, 스케일링, 안전 영역, 접근성
- `camera-systems`: 팔로우, 데드존, 오빗, 1인칭 시점
- `performance-optimization`: CPU/GPU 병목, 드로 콜, 풀링, GC 스파이크

### 장르 스킬

플랫폼 게임, 로그라이크, RPG, FPS, 타워 디펜스, 카드 게임, 비주얼 노벨, 생존 제작, 퍼즐처럼 전체 구조가 필요한 장르는 별도 스킬로 조합합니다.

### 워크플로 스킬

게임잼, 빠른 프로토타입, Steam 배포, itch.io 배포, GDD 작성 같은 제작 과정과 출시 작업은 워크플로 스킬로 분리됩니다.

## 라우터는 어떻게 스킬을 고르는가

라우터는 사용자가 스킬 이름을 직접 입력하지 않아도 되도록 설계되었습니다. 예를 들어 다음 요청을 보겠습니다.

```text
Godot에서 플레이어에게 이중 점프를 추가해 줘.
```

라우터는 프로젝트의 `project.godot`를 보고 Godot을 선택한 뒤, 요청의 “이중 점프”를 2D 이동과 플랫폼 게임 작업으로 분류합니다. 결과적으로 Godot 이동 스킬과 플랫폼 장르 스킬을 조합하고, 불필요한 Unity나 Unreal 문서는 읽지 않습니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant R as Router
    participant P as 프로젝트 파일
    participant S as 선택된 스킬
    participant A as AI 에이전트

    U->>R: "Godot 이중 점프 추가"
    R->>P: 엔진 지문과 버전 확인
    P-->>R: project.godot / Godot 버전
    R->>R: 엔진·분야·장르 분류
    R->>S: Godot 이동 + 플랫폼 스킬 로드
    S-->>A: API·구현 규칙·검증 절차
    A-->>U: 코드 수정과 테스트 결과
```

라우터 스킬 문서가 설명하는 순서는 다음과 같습니다.

1. 프로젝트 지문으로 엔진과 버전을 감지합니다.
2. 요청에서 개발 분야, 장르, 워크플로를 분류합니다.
3. 소유권 규칙에 따라 최소 조합을 결정합니다.
4. 엔진 버전에 맞는 공식 문서와 API를 확인합니다.
5. 선택된 스킬의 본문만 읽습니다.
6. 엔진 기초 → 분야 → 장르 → 워크플로 순서로 조합합니다.

이 구조는 “스킬을 많이 설치하는 것”과 “현재 작업에 필요한 지식을 정확히 불러오는 것”을 분리합니다.

## 12개 엔진을 어떻게 다루는가

### Godot

Godot 그룹은 GDScript, 노드와 씬, 시그널, 2D 이동, TileMap, 물리, UI, 애니메이션, 셰이더, 리소스, 오디오, 멀티플레이어, 내보내기, C#과 headless 테스트를 다룹니다.

### Unity

Unity 그룹은 C# 스크립팅, Input System, 2D·3D 물리, 애니메이션, ScriptableObject, Tilemap, NavMesh, 빌드 파이프라인, 빌드 크기 분석을 다룹니다.

### Unreal Engine

Unreal 그룹은 Blueprint, C++ 게임플레이, Enhanced Input, Behavior Tree·Blackboard·EQS, Niagara, 패키징을 다룹니다.

### 웹 엔진

Phaser, PixiJS, Three.js를 별도로 다룹니다. Three.js에는 장면 설정, GLTF/GLB 로딩, 재질과 조명 스킬이 있습니다. Three.js 스킬은 다른 엔진의 API 예제를 섞지 않고, 버전이 고정된 웹 런타임을 기준으로 작성됩니다.

### 기타 엔진

Ebitengine, Bevy, pygame, LÖVE, Defold, Roblox도 포함됩니다. Roblox는 Luau, DataStore, UI, 네트워킹, 캐릭터, 물리, Studio 워크플로, 시뮬레이터 경제처럼 플랫폼 특유의 영역을 세분화합니다.

```mermaid
flowchart LR
    A[엔진 감지] --> B[엔진 전용 API]
    A --> C[공통 분야 스킬]
    A --> D[장르 조합]
    B --> E[프로젝트에 맞는 구현]
    C --> E
    D --> E

    classDef detect fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef skill fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A detect
    class B,C,D skill
    class E output
```

## 스킬 소유권 규칙이 필요한 이유

한 요청이 여러 스킬에 걸치는 경우가 많습니다. 예를 들어 “Unreal Behavior Tree로 적 AI를 만들어 줘”라는 요청에는 일반 AI 설계와 Unreal 에셋 구현이 모두 포함됩니다.

저장소는 이런 경우 어떤 스킬이 주도권을 가져야 하는지 규칙으로 정합니다.

- 엔진에 독립적인 Behavior Tree 코드: `ai-behavior-trees-utility-ai`가 주도
- Unreal Behavior Tree·Blackboard·EQS: `unreal-behavior-trees`가 주도
- Godot 테스트와 CI: `godot-gdscript-headless-testing`가 주도
- 메뉴 구조와 HUD 원칙: `game-ui-ux`가 주도하고 엔진 UI 스킬이 API를 담당
- 물리 안정성과 엔진 API: `physics-tuning`이 원칙을, 엔진 물리 스킬이 API를 담당

```mermaid
flowchart TD
    A[공유 요청] --> B{무엇이 핵심인가?}
    B -->|엔진 독립 로직| C[공통 분야 스킬]
    B -->|엔진 에셋·API| D[엔진 스킬]
    C --> E[원칙·설계]
    D --> F[실제 코드·도구]
    E --> G[통합 구현]
    F --> G

    classDef request fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef decision fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef owner fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef result fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A request
    class B decision
    class C,D,E,F owner
    class G result
```

이 규칙이 없으면 동일한 개념을 서로 다른 스킬이 각각 설명하고, 에이전트가 충돌하는 구현을 선택할 수 있습니다. 소유권은 중복을 없애기보다, 중복이 생겼을 때 어느 문서가 기준이 되는지 정하는 장치입니다.

## 버전 지원표를 읽는 방법

게임 엔진 API는 버전에 따라 바뀝니다. 이 저장소는 버전 지원표에 새 프로젝트를 위한 기준 버전을 명시하고, 2026년 11월 11일에 공식 릴리스 페이지를 기준으로 확인했다고 기록합니다.

주요 기준은 다음과 같습니다.

- Godot 4.7.2 stable
- Unity 6.3 LTS / 6000.3
- Unreal Engine 5.8.4 hotfix
- Phaser 4.2.1
- PixiJS 8.22.0
- Three.js r187 / npm 0.187.0
- Bevy 0.20.1
- Ebitengine 2.10.6 / Go 1.25+
- pygame-ce 2.5.8
- LÖVE 11.5
- Defold 1.14.1
- Roblox rolling API / Luau 0.746

이 버전은 기존 프로젝트에 강제로 적용하는 업그레이드 대상이 아니라 새 프로젝트의 작성 기준입니다. 기존 프로젝트는 `project.godot`, `package.json`, `Cargo.toml`, lockfile 등에서 선언한 버전을 유지해야 합니다.

```mermaid
flowchart TD
    A[프로젝트 버전 읽기] --> B{기준 버전과 비교}
    B -->|같거나 호환| C[해당 스킬 API 사용]
    B -->|더 오래됨| D[낮은 버전 문서와 API 확인]
    B -->|더 최신| E[중간 릴리스와 마이그레이션 문서 확인]
    D --> F[실제 엔진 빌드 검증]
    E --> F
    C --> F

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef decision fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef action fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef verify fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B decision
    class C,D,E action
    class F verify
```

가장 중요한 규칙은 “버전을 먼저 읽는다”는 것입니다. 예를 들어 Godot 4 프로젝트에 Godot 3 문법을 섞거나, Bevy minor 버전이 다른 예제를 조합하면 코드가 맞지 않을 수 있습니다.

## 설치 방법

가장 간단한 설치 방법은 Skills CLI를 사용하는 것입니다.

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills
```

전체를 설치하기 전에 목록을 확인하려면 `--list`를 사용할 수 있고, 모든 프로젝트에 전역 설치하려면 `-g`, 특정 에이전트를 대상으로 하려면 `-a <agent>`를 사용할 수 있습니다.

Claude Code에서는 별도의 플러그인 방식도 제공합니다.

```bash
claude plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills
claude plugin install gamedev@awesome-gamedev-agent-skills
```

한 엔진만 사용한다면 라우터와 해당 엔진 번들만 설치하는 편이 좋습니다.

```bash
claude plugin install router@awesome-gamedev-agent-skills
claude plugin install godot@awesome-gamedev-agent-skills
```

에이전트가 모든 스킬의 설명을 목록으로 읽는 방식이라면, 너무 많은 스킬을 설치할 때 설명이 잘릴 수 있습니다. 저장소는 Claude Code의 스킬 목록 예산을 고려해 필요한 번들만 설치하거나 목록 예산을 조정하라고 안내합니다.

## 아트 제작 스킬이 다른 점

`create-game-assets`는 단순히 이미지 하나를 생성하는 스킬이 아닙니다. 시각적 목표를 정하고, 플레이어·적·타일·아이콘이 하나의 스타일을 공유하도록 에셋 패밀리를 만들고, 결과를 게임 안에서 확인하는 흐름을 포함합니다.

```mermaid
flowchart LR
    A[아트 방향 정의] --> B[스타일 가이드]
    B --> C[캐릭터·적·타일·아이콘 패밀리]
    C --> D[엔진 임포터 적용]
    D --> E[게임 안에서 시각 QA]
    E --> F[라이선스와 출처 기록]

    classDef plan fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef create fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef check fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef done fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B plan
    class C,D create
    class E check
    class F done
```

이 방식은 생성 AI의 결과가 각각 예쁘지만 서로 어울리지 않는 문제를 줄입니다. 게임 에셋은 개별 이미지의 품질보다 한 화면에 함께 놓였을 때의 일관성이 중요하기 때문입니다.

## 평가 결과를 어떻게 해석할 것인가

저장소의 평가 결과는 366개의 프롬프트를 사용한 모델 판단 평가입니다. 237개는 스킬을 선택해야 하는 요청, 79개는 근접 오탐 요청, 30개는 2~3개 조합 요청, 20개는 스킬이 필요 없는 요청으로 구성되었습니다.

README가 인용하는 대표 수치는 다음과 같습니다.

- Opus 5.5의 v2 설명 기준 “should trigger” 정확도: 98.7%
- Haiku 5.5의 v2 설명 기준 “should trigger” 정확도: 97.9%
- 366개 blind test에서 필요한 스킬이 올바르게 로드된 비율: 98.7%

다만 이 결과는 실제 사용자 연구가 아니라 모델이 판단한 한 번의 평가입니다. 저장소도 평가 결과가 모델 판단이며, 프롬프트를 한 에이전트가 작성했고, 각 셀은 한 번 실행됐다는 한계를 명시합니다.

또한 Unity Editor, Unreal Editor, Roblox Studio, Godot C# 빌드는 평가에서 실행하지 않았다고 기록되어 있습니다. 따라서 수치를 모든 개발 환경의 품질 보증으로 해석하기보다, 라우터 설명과 스킬 경계가 어느 정도 작동하는지 보는 참고 자료로 받아들이는 것이 좋습니다.

## 실제 프로젝트에 적용하는 순서

새 프로젝트에 이 저장소를 적용할 때는 전체 설치와 전체 엔진 검증을 한꺼번에 시도하지 않는 편이 좋습니다.

1. 프로젝트의 엔진과 버전을 먼저 확인합니다.
2. `--list`로 설치할 스킬 목록을 확인합니다.
3. 라우터와 현재 엔진 번들, 필요한 분야 스킬만 설치합니다.
4. 작은 작업 하나를 요청해 선택된 스킬을 확인합니다.
5. 에이전트가 작성한 코드를 실제 엔진 빌드나 headless 테스트로 검증합니다.
6. 장르나 배포 작업으로 확장할 때만 추가 스킬을 설치합니다.

```mermaid
flowchart TD
    A[기존 프로젝트 열기] --> B[엔진·버전 감지]
    B --> C[라우터 + 엔진 스킬 설치]
    C --> D[작은 기능 요청]
    D --> E[선택된 스킬과 코드 검토]
    E --> F[실제 빌드·테스트]
    F --> G{다음 관심사?}
    G -->|UI·AI·저장·최적화| H[분야 스킬 추가]
    G -->|장르·배포| I[장르·워크플로 스킬 추가]
    H --> D
    I --> D

    classDef project fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef setup fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef verify fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    classDef expand fill:#FFF4E5,stroke:#D97706,color:#4A2500
    class A,B project
    class C,D setup
    class E,F verify
    class G,H,I expand
```

## 핵심 요약

1. `awesome-gamedev-agent-skills`는 12개 엔진을 대상으로 79개 게임 개발 스킬과 라우터를 제공합니다.
2. 프로젝트 파일에서 엔진과 버전을 감지하고, 요청에서 분야·장르·워크플로를 분류합니다.
3. 엔진 기초, 공통 분야, 장르, 배포 작업을 조합하되 현재 요청에 필요한 최소 스킬만 읽도록 설계되었습니다.
4. Godot·Unity·Unreal·Three.js·Bevy·Roblox 등 엔진별 API와 공통 게임 설계 지식을 분리합니다.
5. 버전 지원표는 새 프로젝트 기준이며 기존 프로젝트의 버전을 강제로 변경하지 않습니다.
6. 평가 결과는 유망하지만 모델 판단 기반의 제한된 실험이므로 실제 엔진 빌드와 테스트를 대체하지 않습니다.
7. 전체 스킬을 무조건 설치하기보다 라우터와 현재 엔진 번들부터 설치하는 것이 컨텍스트 관리에 유리합니다.

## 결론

게임 개발용 AI 에이전트에서 중요한 것은 스킬의 개수만이 아닙니다. 현재 프로젝트가 어떤 엔진과 버전을 사용하는지, 요청이 어떤 분야와 장르에 속하는지, 어떤 지식이 실제 코드 작성 전에 필요한지를 정확하게 선택하는 것이 더 중요합니다.

`awesome-gamedev-agent-skills`는 이 선택 과정을 라우터로 분리하고, 엔진 API와 공통 게임 개발 개념을 조합 가능한 작은 문서로 나눕니다. 덕분에 Godot 프로젝트에는 Godot 문법과 씬 규칙을, Three.js 프로젝트에는 장면·GLB·재질 규칙을, Roblox 프로젝트에는 Luau·네트워킹·DataStore 규칙을 선택적으로 불러올 수 있습니다.

처음 도입한다면 모든 스킬을 한꺼번에 설치하기보다 자신의 엔진과 작은 기능 하나를 기준으로 시작하는 것이 좋습니다. 그 기능이 실제 엔진에서 빌드되고 플레이되는지 확인한 뒤 UI, AI, 저장, 최적화, 장르, 배포 스킬을 단계적으로 추가하면 컨텍스트가 커져도 작업 방향을 잃지 않는 AI 게임 개발 환경을 만들 수 있습니다.
