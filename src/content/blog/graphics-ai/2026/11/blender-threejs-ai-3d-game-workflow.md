---
title: "Blender와 Three.js로 AI 3D 게임 만들기: 레퍼런스 조사부터 브라우저 플레이까지"
description: "Amsterdam Canal Racer 사례와 원문 프롬프트를 바탕으로, AI 에이전트·Blender·GLB·Three.js를 연결해 실제 플레이 가능한 3D 게임을 만드는 워크플로를 정리합니다."
pubDate: 2026-11-28
category: graphics-ai
tags: ["Blender", "Three.js", "AI 게임 개발", "3D 게임", "GLB", "WebGL"]
heroImage: "./blender-threejs-ai-3d-game-workflow-hero.webp"
source: "https://www.threads.com/share/_8MpWzQ_V"
---

![Blender 와이어프레임에서 Three.js 암스테르담 운하 레이싱 게임으로 이어지는 제작 흐름 대표 이미지](./blender-threejs-ai-3d-game-workflow-hero.webp)

AI에게 3D 게임을 만들어 달라고 요청할 때 가장 어려운 부분은 코드 한 파일을 생성하는 일이 아닙니다. 실제로 플레이할 수 있는 공간을 만들려면 레퍼런스 조사, 3D 모델링, 재질과 조명, 카메라와 조작, 충돌 판정, 게임 규칙, 브라우저 성능까지 함께 연결해야 합니다.

최근 공유된 워크플로는 Blender와 Three.js를 조합해 이 과정을 진행하는 방법을 제안합니다. 먼저 AI가 참고할 웹 자료와 이미지를 조사하고, Blender Python으로 3D 모델과 텍스처를 만든 다음, GLB로 내보내 Three.js에서 플레이 가능한 게임으로 연결하는 방식입니다.

실제 사례로 소개된 `Amsterdam Canal Racer`는 암스테르담 운하를 달리는 브라우저 게임입니다. 플레이 페이지에서는 약 1,542m 회로, S1~S4 구간, 20개 회로 청크, WASD 비행, 자동 투어, 주야간 전환, 튜닝 메뉴, 렌더링 지표를 확인할 수 있습니다.

이 글에서는 원문의 프롬프트를 그대로 반복하는 대신, 각 단계가 왜 필요한지와 실제 프로젝트에서 어떤 구조로 분리해야 하는지 정리합니다.

<!--more-->

## Sources

- [원문 Threads 게시물](https://www.threads.com/share/_8MpWzQ_V)
- [Amsterdam Canal Racer 플레이 페이지](https://amsterdam-racer.ai.studio/)
- [Three.js GLTFLoader 공식 문서](https://threejs.org/docs/pages/GLTFLoader.html)
- [Three.js WebGLRenderer 공식 문서](https://threejs.org/docs/pages/WebGLRenderer)
- [Blender glTF 2.0 공식 매뉴얼](https://docs.blender.org/manual/en/4.2/addons/import_export/scene_gltf2.html)

## 먼저 게임이 아니라 레퍼런스를 조사한다

원문에서 가장 강조하는 부분은 프롬프트를 입력하기 전에 참고할 웹사이트와 자료를 먼저 전수조사하게 하는 것입니다. AI에게 곧바로 “운하 레이싱 게임을 만들어 줘”라고 하면 표면적으로는 그럴듯한 장면을 만들 수 있지만, 실제 장소의 구조나 게임의 핵심 규칙을 놓칠 가능성이 큽니다.

조사 단계에서는 다음 항목을 분리해 수집하는 편이 좋습니다.

- 공간 레퍼런스: 건물, 다리, 수로, 도로, 랜드마크의 배치
- 게임 레퍼런스: 카메라 거리, 속도감, 체크포인트, 충돌 방식
- 시각 레퍼런스: 시간대, 색상, 재질, 수면 반사, 안개
- 조작 레퍼런스: 키보드, 마우스, 게임패드, 모바일 입력
- 기술 레퍼런스: Three.js, Blender MCP, GLB, 셰이더, 물리 라이브러리

```mermaid
flowchart TD
    A[게임 아이디어] --> B[참고 사이트와 이미지 조사]
    B --> C[공간·게임·시각·기술 레퍼런스 분류]
    C --> D[핵심 게임 루프와 공간 계약 작성]
    D --> E[Blender 제작 계획]
    D --> F[Three.js 런타임 계획]

    classDef idea fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef research fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef plan fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    class A idea
    class B,C research
    class D,E,F plan
```

조사 결과는 긴 설명으로만 남기기보다 구현에 사용할 수 있는 제약으로 바꾸는 것이 좋습니다.

```text
공간: 운하 폭은 보트가 두 대 교차할 수 있는 정도
루프: 체크포인트 4개를 통과해 한 바퀴 완주
카메라: 보트 뒤쪽 3인칭 추적 카메라
실패: 운하 밖으로 이탈하거나 제한 시간을 초과하면 리셋
피드백: 체크포인트 통과 시 색상과 사운드 변화
```

이런 계약이 있으면 AI가 예쁜 장면만 만드는 대신, 플레이어가 무엇을 하고 성공과 실패를 어떻게 판단하는지까지 구현할 수 있습니다.

## Blender는 공간과 에셋을 만드는 단계다

Blender를 사용하는 이유는 AI가 텍스트만으로 모든 3D 공간을 런타임에 생성해야 하기 때문이 아닙니다. 복잡한 형태를 편집하고, 재질과 조명을 조정하고, 여러 오브젝트를 하나의 전달 형식으로 묶는 작업에 적합하기 때문입니다.

원문은 Blender Python과 Blender MCP를 활용해 3D 모델과 텍스처를 만들도록 지시합니다. 이때 AI 에이전트가 맡을 수 있는 작업은 다음과 같습니다.

- 반복적인 건물·기둥·부두 배치
- 운하와 도로의 기본 지형 생성
- 카메라와 조명 배치
- 머티리얼 파라미터 설정
- 텍스처 이미지 연결
- 오브젝트 이름과 컬렉션 정리
- GLB 내보내기 스크립트 실행

```mermaid
flowchart LR
    A[레퍼런스 이미지] --> B[Blender Python 생성]
    B --> C[메시·카메라·조명]
    B --> D[재질·텍스처]
    C --> E[GLB 내보내기]
    D --> E
    E --> F[Three.js 로딩]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef blender fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef asset fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef runtime fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B blender
    class C,D,E asset
    class F runtime
```

### 모델과 게임 규칙을 분리한다

Blender 파일 안에 모든 게임 로직을 넣으려고 하면 수정 범위가 커집니다. Blender는 주로 공간과 시각 에셋을 만들고, 게임 규칙은 Three.js 런타임에서 처리하도록 나누는 것이 좋습니다.

| Blender에서 관리할 것 | Three.js에서 관리할 것 |
|---|---|
| 건물·다리·보트 메시 | 입력과 이동 |
| 재질과 텍스처 | 속도와 가속 |
| 조명과 카메라 기준점 | 충돌과 체크포인트 |
| 오브젝트 이름·태그 | 시간·점수·승패 |
| 애니메이션 클립 | HUD와 오디오 이벤트 |

예를 들어 Blender에서 `checkpoint_s1`부터 `checkpoint_s4`까지 Empty나 커스텀 프로퍼티를 만들어 두면, Three.js가 해당 오브젝트를 찾아 게임 규칙에 연결할 수 있습니다.

## GLB는 Blender와 웹 런타임 사이의 전달 형식이다

Blender의 glTF 2.0 내보내기는 메시, 재질, 텍스처, 카메라, 조명, 애니메이션 등을 전달할 수 있습니다. `.glb`는 관련 데이터를 하나의 바이너리 파일에 묶는 형식이므로 웹 프로젝트에서 복사하고 배포하기 쉽습니다.

다만 GLB 하나가 모든 문제를 해결하는 것은 아닙니다. 파일이 커지면 첫 로딩이 느려지고, 텍스처 해상도와 메시 수가 브라우저 성능에 직접 영향을 줍니다.

```mermaid
sequenceDiagram
    participant B as Blender
    participant F as GLB 파일
    participant T as Three.js
    participant R as 브라우저 렌더러

    B->>B: 메시·재질·텍스처 정리
    B->>F: glTF 2.0 / GLB 내보내기
    T->>F: GLTFLoader.loadAsync()
    F-->>T: scene·animations·cameras
    T->>T: 충돌용 프록시와 게임 태그 연결
    T->>R: 장면·카메라·조명 렌더링
```

Three.js에서는 `GLTFLoader`를 별도로 가져와 `.glb`를 로드합니다.

```js
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

const loader = new GLTFLoader();
const gltf = await loader.loadAsync("./assets/amsterdam-circuit.glb");

scene.add(gltf.scene);
const checkpoints = ["checkpoint_s1", "checkpoint_s2", "checkpoint_s3", "checkpoint_s4"]
  .map((name) => gltf.scene.getObjectByName(name));
```

압축된 메시나 텍스처를 사용하는 경우에는 `DRACOLoader`, `KTX2Loader`, `MeshoptDecoder` 같은 추가 디코더 설정이 필요할 수 있습니다. 따라서 AI에게 “GLB로 내보내 줘”라고만 하기보다, 어떤 압축을 사용했고 Three.js에서 어떤 로더를 등록해야 하는지까지 명시해야 합니다.

## Three.js에서 실제 게임으로 연결하는 단계

모델을 화면에 띄우는 것은 게임 제작의 시작일 뿐입니다. 실제 플레이 가능한 결과를 만들려면 렌더링 장면과 게임 상태를 연결해야 합니다.

```mermaid
flowchart TD
    A[GLB 장면 로드] --> B[보트·환경·체크포인트 참조]
    B --> C[입력 매핑]
    C --> D[속도·조향·카메라 업데이트]
    D --> E[충돌·회로 진행 판정]
    E --> F[HUD·사운드·카메라 피드백]
    F --> G[다음 프레임]
    G --> D

    classDef asset fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef control fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef game fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef feedback fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B asset
    class C,D control
    class E game
    class F,G feedback
```

### 조작과 이동

보트 레이싱처럼 방향과 속도가 중요한 게임은 입력값을 곧바로 위치에 더하기보다 가속도와 감쇠를 둬야 합니다.

```js
const acceleration = 18;
const drag = 0.92;
const maxSpeed = 50;

speed += throttle * acceleration * delta;
speed *= Math.pow(drag, delta * 60);
speed = Math.min(speed, maxSpeed);
boat.rotateY(steering * turnRate * delta);
boat.translateZ(speed * delta);
```

실제 프로젝트에서는 수면 방향, 선체 회전, 카메라 추적, 충돌 반응을 추가해야 합니다. 처음부터 물리 엔진을 완성하려 하기보다, 작은 맵에서 이동과 체크포인트를 먼저 검증한 뒤 수면 반사와 파도 효과를 추가하는 편이 안전합니다.

### 충돌과 체크포인트

환경 메시 전체를 정밀 충돌에 사용하면 비용이 커질 수 있습니다. 운하 벽, 다리, 부표에는 단순한 박스·캡슐·평면 프록시를 별도로 두고, 시각 메시와 충돌 메시를 분리하는 방식이 좋습니다.

```js
const checkpoint = {
  id: "S1",
  center: new THREE.Vector3(12, 0, -40),
  radius: 8,
  passed: false,
};

if (boat.position.distanceTo(checkpoint.center) < checkpoint.radius) {
  checkpoint.passed = true;
  race.advance();
}
```

## 게임 루프를 먼저 작게 완성한다

원문 프롬프트는 “작은 맵부터 완성하고 브라우저에서 직접 실행하며 오류와 그래픽 품질을 반복 개선하라”고 지시합니다. 이 순서가 중요한 이유는 그래픽과 게임플레이의 실패를 분리해서 확인할 수 있기 때문입니다.

```mermaid
stateDiagram-v2
    [*] --> Prototype
    Prototype --> PlayableLoop: 이동·카메라·체크포인트 구현
    PlayableLoop --> ReferencePass: 장소와 재질 개선
    ReferencePass --> PerformancePass: 드로 콜·삼각형·텍스처 측정
    PerformancePass --> PolishPass: 반사·파티클·조명·사운드
    PolishPass --> ReleaseCheck: 브라우저와 화면 크기 검증
    ReleaseCheck --> PlayableLoop: 문제 발견
    ReleaseCheck --> [*]: 배포 후보
```

첫 번째 목표는 아름다운 도시가 아니라 다음 질문에 답할 수 있는 작은 회로입니다.

1. 플레이어가 어디로 가야 하는가?
2. 속도와 조향을 이해할 수 있는가?
3. 체크포인트 통과가 명확한가?
4. 충돌했을 때 복구할 수 있는가?
5. 완주와 실패 상태가 존재하는가?

이 다섯 가지가 동작하면 그 위에 건물 디테일, 수면 반사, 날씨, 입자, 사운드, 트레일러를 올릴 수 있습니다.

## 레퍼런스 기반 그래픽을 개선하는 방법

그래픽 품질이 아쉽다고 해서 AI에게 “더 사실적으로 만들어 줘”라고만 요청하면 결과가 불안정할 수 있습니다. 원문은 구체적인 기술 이름을 사용해 요구하라고 제안합니다.

- **PBR Material**: 금속, 물, 유리, 벽돌의 재질 차이 표현
- **Procedural Modeling**: 반복 건물·타일·부두를 규칙으로 생성
- **GLSL Shader**: 물결, 불꽃, 마법, 반사 왜곡 표현
- **Planar Reflection**: 수면과 거울 표면의 반사
- **Particle System**: 물보라, 안개, 눈, 먼지 표현
- **Skeletal Animation**: 캐릭터와 보트의 움직임
- **LOD**: 거리에 따라 모델과 재질 복잡도 조절

```mermaid
flowchart LR
    A[기본 모델과 게임 루프] --> B[PBR 재질]
    B --> C[수면·반사 셰이더]
    C --> D[파티클과 날씨]
    D --> E[애니메이션]
    E --> F[LOD와 성능 최적화]

    classDef base fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef visual fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef optimize fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A base
    class B,C,D,E visual
    class F optimize
```

기술을 추가하는 순서도 중요합니다. 먼저 PBR 재질과 조명으로 기본 형태를 읽을 수 있게 만들고, 그다음 수면 반사와 파티클을 추가해야 합니다. 반사와 후처리부터 넣으면 원인이 불분명한 성능 저하와 시각적 노이즈가 발생하기 쉽습니다.

## 성능 측정은 마지막에 하지 않는다

`Amsterdam Canal Racer`의 화면에는 FPS, 드로 콜, 삼각형 수, 섹터 같은 렌더링 정보가 표시됩니다. 이 정보는 장면이 실제로 얼마나 무거운지 확인하는 데 유용합니다.

Three.js의 `WebGLRenderer.info`는 렌더링 과정의 통계와 GPU 메모리 관련 정보를 제공합니다. 특히 `renderer.info.render.calls`는 드로 콜 수, `renderer.info.render.triangles`는 렌더링된 삼각형 수를 확인하는 데 사용할 수 있습니다.

```js
const { calls, triangles } = renderer.info.render;
const { geometries, textures } = renderer.info.memory;

debugPanel.textContent = [
  `draw calls: ${calls}`,
  `triangles: ${triangles}`,
  `geometries: ${geometries}`,
  `textures: ${textures}`,
].join("\n");
```

관리할 항목은 다음과 같습니다.

- GLB 파일 크기와 첫 로딩 시간
- 장면의 메시와 머티리얼 수
- 프레임당 드로 콜과 삼각형 수
- 텍스처 해상도와 메모리 사용량
- 그림자와 반사 렌더 타깃 비용
- 파티클과 투명 오브젝트의 오버드로
- 저사양 GPU와 모바일 브라우저에서의 프레임 시간

최적화는 한 번에 모든 것을 줄이는 작업이 아닙니다. 먼저 가장 큰 비용을 측정하고, LOD·텍스처 압축·인스턴싱·그림자 해상도·반사 업데이트 주기 중 가장 효과적인 항목부터 조정해야 합니다.

## 음악과 트레일러까지 연결하기

원문은 배경음악을 Gemini API CLI의 Lyria로 만들고, FFmpeg로 트레일러를 편집하는 흐름도 소개합니다. 게임이 플레이 가능해진 뒤에는 다음 순서로 결과물을 만들 수 있습니다.

1. 실제 플레이 루트와 대표 장면을 정합니다.
2. 게임의 속도와 분위기에 맞는 배경음악을 생성합니다.
3. 브라우저 플레이를 캡처합니다.
4. 레이싱 시작, 체크포인트 통과, 충돌, 완주 장면을 짧게 편집합니다.
5. FFmpeg로 해상도와 길이를 맞춰 트레일러를 출력합니다.

이 단계에서도 자동 생성 결과를 그대로 사용하는 것보다, 음악과 영상의 라이선스·크레딧·플랫폼 요구사항을 확인해야 합니다. 특히 생성 서비스의 상업 이용 조건과 모델별 출력물 정책은 작업 시점에 다시 확인해야 합니다.

## 다양한 장르로 확장하는 프롬프트 구조

원문의 프롬프트는 장르별 기능을 추가하는 방식으로 확장됩니다.

| 장르 | 추가로 요구할 시스템 |
|---|---|
| RPG | NPC, 전투, 아이템, 스킬, 퀘스트 |
| 낚시 | 수면 반사, 입질, 물고기 움직임, 장비 상태 |
| 골프 | 공의 탄도, 바람, 지형, 퍼팅 판정 |
| 비행 | 구름, 기상 변화, 이착륙, 카메라 모드 |
| 공포 | 손전등, 공간 음향, 긴장감 있는 조명, 추적 AI |
| 농장 | 작물 성장, 계절 변화, 자원 관리, 작업 루프 |
| 서바이벌 | 적 이동 경로, 군집 AI, 수집·제작 |
| 방 탈출 | 오브젝트 상호작용, 퍼즐 상태, 힌트 시스템 |

공통 프롬프트 뒤에 장르 기능을 붙이는 방식은 재사용하기 쉽습니다. 다만 기능 목록을 한 번에 전부 넣으면 AI가 각각을 얕게 구현할 가능성이 높으므로, 작은 맵과 하나의 핵심 루프를 먼저 완성한 뒤 기능을 단계적으로 추가하는 편이 좋습니다.

## 핵심 요약

1. Blender와 Three.js를 조합하면 AI가 만든 3D 에셋을 실제 브라우저 게임으로 연결할 수 있습니다.
2. 가장 먼저 해야 할 일은 게임 코드 생성이 아니라 공간·게임·시각·기술 레퍼런스 조사입니다.
3. Blender는 모델·재질·조명·애니메이션을 만들고, Three.js는 입력·충돌·게임 규칙·HUD를 담당하도록 분리하는 것이 좋습니다.
4. GLB는 Blender에서 웹 런타임으로 메시·재질·텍스처를 전달하는 실용적인 형식이며, Three.js에서는 `GLTFLoader`로 로드합니다.
5. 작은 맵에서 이동·카메라·체크포인트·승패를 먼저 완성한 뒤 그래픽 품질을 단계적으로 높여야 합니다.
6. PBR, GLSL, 평면 반사, 파티클, 애니메이션, LOD는 구체적인 품질 개선 요청으로 사용할 수 있습니다.
7. FPS·드로 콜·삼각형·텍스처·지오메트리 수를 측정하면서 브라우저와 모바일 성능을 함께 검증해야 합니다.

## 결론

Blender와 Three.js를 이용한 AI 게임 제작의 핵심은 “한 번의 프롬프트로 완성품을 만든다”는 데 있지 않습니다. 레퍼런스를 조사하고, 작은 플레이 루프를 설계하고, Blender에서 공간과 에셋을 만들고, GLB로 전달한 뒤, Three.js에서 조작과 게임 규칙을 연결하는 반복 가능한 파이프라인을 만드는 데 있습니다.

`Amsterdam Canal Racer`는 이 흐름이 단순한 장면 데모를 넘어 실제로 돌아다닐 수 있는 회로, 체크포인트, 카메라 모드, 튜닝과 렌더링 지표를 가진 브라우저 경험으로 확장될 수 있음을 보여 줍니다.

처음 시도한다면 거대한 오픈월드보다 작은 경기장이나 전시 공간부터 시작하는 것이 좋습니다. 하나의 공간에서 모델 로딩, 카메라, 조작, 충돌, 조명, 성능 측정을 끝까지 연결한 뒤, 그 위에 날씨·반사·캐릭터·사운드·트레일러를 추가하면 AI를 활용한 3D 게임 제작을 훨씬 안정적으로 반복할 수 있습니다.
