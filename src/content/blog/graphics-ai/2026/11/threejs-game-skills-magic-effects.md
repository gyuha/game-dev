---
title: "Three.js 게임 마법 효과를 만드는 AI 에이전트 스킬 9가지"
description: "Gemini와 Three.js로 만든 게임 마법 효과 사례를 통해, 게임플레이·셰이더·에셋·QA를 AI 에이전트 스킬로 연결하는 방법을 살펴봅니다."
pubDate: 2026-11-28
category: graphics-ai
tags: ["Three.js", "WebGL", "AI 게임 개발", "게임 이펙트", "코딩 에이전트"]
heroImage: "./threejs-game-skills-magic-effects-hero.webp"
source: "https://www.threads.com/share/_6q2oNWek"
---

![Three.js와 AI 에이전트 스킬로 구현한 게임 마법 효과 대표 이미지](./threejs-game-skills-magic-effects-hero.webp)

게임의 마법 효과는 파티클 하나를 띄우는 일로 끝나지 않습니다. 어떤 타이밍에 발동하고, 플레이어에게 무엇을 예고하며, 적중 순간 어떤 피드백을 주고, 효과가 끝난 뒤 어떻게 정리되는지까지 게임플레이와 함께 설계해야 합니다.

최근 Threads에는 Gemini와 Three.js를 이용해 20개의 게임 마법 효과를 만든 사례가 공유되었습니다. 이 사례에서 더 흥미로운 부분은 효과의 개수보다, 게임을 만드는 과정을 여러 전문 에이전트 스킬로 나누었다는 점입니다.

이 글에서는 해당 사례와 공개된 `threejs-game-skills` 저장소를 바탕으로, AI에게 “멋진 마법 효과를 만들어 줘”라고 요청하는 것과 실제로 플레이 가능한 게임 시스템을 만드는 것의 차이를 정리합니다.

<!--more-->

## 핵심은 마법 효과가 아니라 작업 분해다

공개된 저장소는 Three.js 브라우저 게임 제작을 위한 에이전트 스킬 모음입니다. 하나의 거대한 프롬프트로 모든 일을 처리하기보다, 게임 디렉터 역할을 하는 진입점이 작업을 게임플레이, 그래픽, UI, 디버깅, QA 같은 전문 영역으로 분배하는 구조입니다.

```mermaid
flowchart TD
    A[게임 아이디어와 요구사항] --> B[threejs-game-director]
    B --> C[게임플레이 시스템]
    B --> D[AAA 그래픽과 셰이더]
    B --> E[게임 UI]
    B --> F[디버그와 프로파일링]
    B --> G[QA와 릴리스 검증]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef router fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef skill fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B router
    class C,D,E,F,G skill
```

이런 분해가 중요한 이유는 각 작업의 성공 조건이 다르기 때문입니다.

- 게임플레이는 입력, 이동, 충돌, 카메라, 핵심 루프가 실제로 동작해야 합니다.
- 그래픽은 셰이더, 조명, 재질, 파티클, 후처리의 시각적 일관성이 필요합니다.
- UI는 HUD와 메뉴가 게임 화면을 가리지 않으면서 상태를 전달해야 합니다.
- QA는 단순히 빌드가 되는지뿐 아니라 브라우저, 화면 크기, 프레임 성능, 실제 플레이 흐름을 확인해야 합니다.

## 공개된 9개 스킬의 역할

저장소의 메인 진입점은 `threejs-game-director`입니다. 이 스킬은 요청을 해석하고 필요한 전문 스킬을 조합하는 역할을 합니다.

### 1. 게임의 동작을 만드는 스킬

`threejs-gameplay-systems`는 플레이 가능한 루프를 만드는 데 초점을 둡니다. 설계 브리프와 핵심 루프를 먼저 정의하고, 엔티티·입력·카메라·충돌·물리·게임 감각을 연결합니다.

마법 효과를 예로 들면 다음 질문에 답해야 합니다.

1. 플레이어가 어떤 입력으로 주문을 발동하는가?
2. 발동 전 적에게 위험 범위를 보여 주는가?
3. 투사체인가, 즉시 적중인가, 지속 영역인가?
4. 적중 시 피해와 경직은 언제 적용되는가?
5. 시각 효과가 끝났을 때 게임 오브젝트와 이벤트를 어떻게 정리하는가?

### 2. 보이는 결과를 만드는 스킬

`threejs-aaa-graphics-builder`는 장면의 시각적 품질을 관리합니다. 모델과 재질뿐 아니라 셰이더, VFX, 조명, 렌더링 예산까지 다룹니다.

Three.js에서 특별한 마법 효과를 만들 때는 기본 재질의 색만 바꾸기보다 시간에 따라 변하는 셰이더와 파티클을 조합하는 편이 효과적입니다. `ShaderMaterial`은 커스텀 GLSL 셰이더를 사용할 수 있게 해 주므로, 에너지 구체의 표면 변형이나 충격파의 확산처럼 재질 자체가 움직이는 효과를 구현할 수 있습니다.

```mermaid
flowchart LR
    A[주문 설계] --> B[발동 예고]
    B --> C[셰이더와 파티클]
    C --> D[충돌과 피드백]
    D --> E[잔상과 정리]

    classDef phase fill:#FFF4E5,stroke:#D97706,color:#4A2500
    class A,B,C,D,E phase
```

다만 셰이더가 화려하다고 게임 효과가 좋아지는 것은 아닙니다. 발동 예고와 적중 피드백이 게임플레이 타이밍과 맞아야 합니다. 그래픽 스킬과 게임플레이 스킬을 분리하되, 둘 사이의 계약은 명확하게 유지해야 합니다.

### 3. 화면과 상태를 연결하는 스킬

`threejs-game-ui-designer`는 HUD, 메뉴, 오버레이, 아이콘, 반응형 레이아웃을 담당합니다. 마나, 쿨다운, 조준 상태, 주문 충전 단계처럼 효과와 직접 연결되는 정보는 VFX만으로 전달하기 어렵습니다.

예를 들어 강력한 주문이라면 다음 상태를 UI와 월드 효과 양쪽에서 보여 줄 수 있습니다.

- 충전 중: 버튼 또는 게이지의 진행 상태
- 발동 가능: 입력 안내와 캐릭터 주변의 준비 효과
- 쿨다운 중: 남은 시간을 보여 주는 UI와 약해진 아이콘
- 적중 성공: 피해 숫자, 화면 흔들림, 짧은 색상 피드백

## API가 없어도 시작할 수 있는 구조

저장소에는 외부 생성 서비스를 연결하는 선택적 스킬도 포함되어 있습니다.

- `threejs-3d-generator`: Tripo 기반 3D 모델 생성과 텍스처·리깅·애니메이션
- `threejs-image-generator`: Gemini 기반 콘셉트 이미지, 텍스처, 데칼, 하늘, 아이콘 생성
- `threejs-audio-generator`: ElevenLabs 기반 효과음, 음악, 앰비언스, 음성 생성

중요한 점은 이 서비스들이 필수 조건이 아니라는 것입니다. API 키가 없을 때는 코드로 만든 기하 도형, 셰이더, 파티클, 기본 오디오를 사용해 게임 루프를 먼저 완성할 수 있습니다.

```mermaid
flowchart TD
    A[게임 효과 요청] --> B{외부 API 사용 가능?}
    B -->|예| C[3D·이미지·오디오 생성 서비스]
    B -->|아니오| D[코드 기반 기하·셰이더·파티클]
    C --> E[에셋 정규화]
    D --> E
    E --> F[게임플레이 시스템에 연결]

    classDef start fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef decision fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef provider fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef fallback fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    classDef result fill:#FDECEF,stroke:#C2416C,color:#4A1728
    class A start
    class B decision
    class C provider
    class D fallback
    class E,F result
```

이 방식은 프로토타입을 시작하는 비용을 낮춥니다. 먼저 코드만으로 주문의 사거리와 피해, 충돌, 지속 시간을 검증하고, 이후 필요한 효과만 생성 에셋으로 교체할 수 있습니다.

## 마법 효과를 시스템으로 설계하는 방법

효과 하나를 독립적인 장면 데모로 만들면 처음에는 보기 좋지만, 실제 게임에 붙이는 순간 문제가 생깁니다. 재사용과 정리를 고려해 다음처럼 효과의 생명주기를 분리하는 편이 안전합니다.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> Charging: 입력 시작
    Charging --> Casting: 충전 완료
    Charging --> Ready: 입력 취소
    Casting --> Active: 발동
    Active --> Impact: 충돌 또는 판정
    Impact --> Recovery: 피해·피드백 처리
    Recovery --> Ready: 오브젝트 반환
    Active --> Expired: 지속 시간 종료
    Expired --> Ready: 오브젝트 반환
```

구현할 때는 효과마다 다음 데이터를 분리해 두는 것이 좋습니다.

```ts
type SpellEffectConfig = {
  duration: number;
  damage: number;
  radius: number;
  color: number;
  impactType: "projectile" | "area" | "beam";
};
```

시각 표현은 이 설정을 읽어 동작하고, 피해 판정은 별도의 게임플레이 시스템이 처리하도록 나누면 테스트하기 쉽습니다. 그래픽 효과가 사라졌다고 해서 피해 판정까지 자동으로 사라지거나, 반대로 화면에는 끝났는데 충돌 영역이 남아 있는 문제를 줄일 수 있습니다.

## QA가 마지막 단계가 아닌 이유

`threejs-debug-profiler`와 `threejs-qa-release`가 별도 스킬로 포함된 것은 자연스럽습니다. 브라우저 게임은 화면에 보이는 결과만으로 품질을 판단하기 어렵기 때문입니다.

확인해야 할 항목은 다음과 같습니다.

- 효과가 반복 발동될 때 오브젝트와 이벤트가 누적되지 않는가?
- 화면 크기를 바꿔도 UI와 이펙트가 서로 겹치지 않는가?
- 낮은 픽셀 비율이나 모바일 환경에서 셰이더 비용이 과도하지 않은가?
- WebGL 셰이더 컴파일 오류가 발생했을 때 대체 재질이나 오류 로그가 있는가?
- 실제 입력으로 이동·조준·발동·적중·재사용이 끝까지 가능한가?

```mermaid
flowchart TD
    A[효과 구현] --> B[브라우저 실행]
    B --> C[입력 기반 플레이 테스트]
    C --> D[렌더러 정보와 프레임 확인]
    D --> E{문제 없음?}
    E -->|아니오| F[디버그·프로파일링]
    F --> A
    E -->|예| G[스크린샷·빌드·릴리스 확인]

    classDef build fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef test fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef fix fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef done fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B build
    class C,D,E test
    class F fix
    class G done
```

Three.js의 `WebGLRenderer`는 드로 콜과 삼각형 수 같은 렌더링 정보를 제공하므로, 효과가 많아졌을 때 단순한 체감이 아니라 실제 지표로 비용을 확인할 수 있습니다.

## 비용과 모델 버전은 따로 확인해야 한다

Threads 원문에서는 Gemini API의 비용을 언급하며 특정 입력·출력 단가를 소개합니다. 하지만 모델명과 가격 정책은 바뀔 수 있으므로, 게시물에 적힌 숫자를 고정된 사실로 받아들이기보다 작업 시점의 Google 공식 가격표를 확인해야 합니다.

특히 대량으로 콘셉트 이미지를 만들거나 에이전트가 긴 코드를 반복 생성하는 경우에는 다음을 관리하는 것이 좋습니다.

- 개발 초기에 API 사용량과 토큰 비용 기록하기
- 생성 결과를 캐시해 같은 에셋을 반복 요청하지 않기
- 코드 기반 대체 효과로 플레이 테스트를 먼저 끝내기
- 최종 품질이 필요한 에셋에만 외부 생성 API 사용하기

## 정리

이 사례에서 배울 점은 Gemini가 마법 효과를 한 번에 만들어 준다는 것이 아닙니다. 더 중요한 것은 게임 제작을 다음과 같은 검증 가능한 단계로 쪼개는 방식입니다.

1. 게임플레이 스킬로 주문의 규칙과 핵심 루프를 정의합니다.
2. 그래픽 스킬로 셰이더, 파티클, 조명, 재질을 설계합니다.
3. 필요할 때만 3D·이미지·오디오 생성 스킬을 연결합니다.
4. UI 스킬로 쿨다운과 발동 상태를 전달합니다.
5. 디버그와 QA 스킬로 반복 발동, 반응형 화면, 렌더링 비용을 검증합니다.

결국 좋은 게임 마법 효과는 화려한 한 장면이 아니라, 입력부터 판정과 정리까지 끊김 없이 이어지는 작은 시스템입니다. AI 에이전트 스킬을 사용할 때도 이 원칙은 같습니다. 먼저 플레이 가능한 구조를 만들고, 그 위에 시각적 품질을 단계적으로 올리는 편이 빠르고 안전합니다.

## 참고 자료

- [원문 Threads 게시물](https://www.threads.com/share/_6q2oNWek)
- [threejs-game-skills 공식 저장소](https://github.com/majidmanzarpour/threejs-game-skills)
- [Three.js ShaderMaterial 문서](https://threejs.org/docs/pages/ShaderMaterial)
- [Three.js WebGLRenderer 문서](https://threejs.org/docs/pages/WebGLRenderer)
- [Google Gemini API 공식 가격표](https://ai.google.dev/gemini-api/docs/pricing)
