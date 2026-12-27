---
title: '"Make it realistic" 대신 Claude에 요청해야 할 Three.js 6단계 렌더링 패스'
description: 'AI로 3D 브라우저 게임을 만들 때 "더 사실적으로 만들어 줘"라는 모호한 프롬프트가 실패하는 이유와, Threads에서 공유된 6가지 구체적 그래픽 패스(지오메트리·PBR·평면 반사·블룸·볼류메트릭 포그·컬러 그레이딩+비)를 Three.js 코드와 성능 가드레일과 함께 정리합니다.'
pubDate: 2026-12-28
category: graphics-ai
tags: ["AI 게임 개발", "Three.js", "게임 그래픽", "렌더링", "PBR", "Claude Code"]
heroImage: './threejs-ai-game-six-rendering-passes-beyond-make-it-realistic-hero.webp'
source: 'https://www.threads.com/@dimitri_swan/post/DhcOz68E9Ai'
---

![단순 블록아웃 자동차와 거리에서 6단계 렌더링 패스를 거쳐 비 오는 밤거리 시네마틱 씬으로 변모하는 모습을 표현한 대표 이미지](./threejs-ai-game-six-rendering-passes-beyond-make-it-realistic-hero.webp)

Claude나 Codex로 Three.js 3D 게임을 만들 때 가장 흔하게 실패하는 프롬프트가 있습니다. 바로 **"좀 더 사실적으로 만들어 줘(Make it realistic)"**입니다. 이 한 마디를 입력하면 AI는 조명 밝기를 조금 올리거나 머티리얼 색상을 어둡게 바꾸는 수준에서 멈추고, 화면은 여전히 장난감 같은 기본 WebGL 데모에 머뭅니다.

최근 Threads([@dimitri_swan 포스트](https://www.threads.com/@dimitri_swan/post/DhcOz68E9Ai))에서 같은 자동차와 같은 거리 씬을 두고 **"Make it realistic" 대신 6가지 렌더링 패스를 순서대로 요청해 영화 같은 화면으로 바꾸는 공식**이 공유되며 큰 공감을 얻었습니다. 핵심은 모호한 미적 형용사를 **그래픽스 파이프라인의 구체적인 기술 용어 6단계로 분해해 한 번에 하나씩 쌓아 올리는 것**입니다.

이 글에서는 원문이 제시한 6단계 패스가 각각 Three.js에서 어떤 기술로 구현되는지, 바로 적용할 수 있는 프롬프트 순서와 코드 예시, 그리고 WebGL 프레임 예산을 지키기 위한 실무 최적화 포인트를 정리합니다.

---

## 1. "Make it realistic"을 대체하는 6단계 렌더링 패스

실사감(Realism)은 단일 옵션이 아니라 **기하 디테일 → 표면 물리 → 빛의 반사·산란 → 대기·후처리**가 겹쳐서 만들어지는 결과입니다. AI에게 6단계를 분리해 지시하면 각 단계의 변화가 명확히 보이고, 문제가 생겨도 해당 패스만 되돌리기 쉽습니다.

```mermaid
flowchart TD
    P1["1. Detailed Geometry<br>베벨·실루엣 분할·소품 디테일"] --> P2["2. PBR Textures<br>Roughness/Normal/Metalness + HDRI IBL"]
    P2 --> P3["3. Planar Reflections<br>젖은 노면·수면 실시간 평면 반사"]
    P3 --> P4["4. Emissive Bloom<br>헤드라이트·네온 선택적 HDR 블룸"]
    P4 --> P5["5. Volumetric Fog<br>지수 안개 + 가로등·헤드라이트 빛기둥"]
    P5 --> P6["6. Color Grading + Rain<br>ACES Filmic 톤매핑 + 비 파티클·물결"]

    classDef geo fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef mat fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef post fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef env fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class P1 geo;
    class P2,P3 mat;
    class P4,P5 post;
    class P6 env;
```

### 1단계: Detailed Geometry (디테일한 지오메트리)
현실의 물체에는 수학적으로 완벽히 날카로운 90도 모서리가 거의 없습니다. 박스 두 개로 만든 자동차에 아무리 좋은 셰이더를 입혀도 장난감처럼 보입니다.
- **요청 포인트**: 차체 엣지 베벨(bevel/chamfer), 휠아치·타이어 트레드·사이드미러·유리창 프레임 분리, 거리의 연석·맨홀·가로등 기둥·전선 같은 실루엣 브레이커 추가.

### 2단계: PBR Textures (물리 기반 재질 + 환경 조명)
단색 `MeshStandardMaterial`만 쓰면 모든 표면이 플라스틱처럼 보입니다.
- **요청 포인트**: Albedo 외에 **Normal Map(미세 요철)**, **Roughness Map(마른 아스팔트 0.85 vs 젖은 웅덩이 0.08)**, **Metalness Map(차체 도장·크롬)**을 분리하고, `PMREMGenerator`로 환경 맵(IBL)을 반드시 연결해 금속과 유리가 주변 하늘·건물을 반사하게 만듭니다.

### 3단계: Planar Reflections (평면 반사)
비 오는 밤거리에서 영화 같은 분위기를 만드는 일등 공신은 **젖은 아스팔트에 길게 늘어지는 가로등과 차량 테일라이트의 반사**입니다.
- **구현 방식**: 순수 Three.js에서는 `three/addons/objects/Reflector.js`(또는 React Three Fiber 생태계의 `MeshReflectorMaterial`)로 노면 기준 대칭 카메라 렌더 타깃을 생성합니다.
- **주의**: 거울처럼 100% 선명하면 어색하므로, 노면의 Roughness/Normal 맵과 섞어 **웅덩이 영역만 선명하고 마른 아스팔트는 흐리게** 블렌딩해야 자연스럽습니다.

### 4단계: Emissive Bloom (선택적 발광 블룸)
화면 전체가 뿌옇게 번지는 블룸은 오히려 퀄리티를 망칩니다. **헤드라이트, 테일라이트, 네온 간판처럼 HDR 밝기(1.0 초과)를 가진 발광체만** 빛이 번져야 합니다.
- **핵심 설정**: 발광 머티리얼에 `toneMapped: false`와 `emissiveIntensity: 2.0~4.0`을 주고, `UnrealBloomPass`의 `threshold`를 `1.0` 이상으로 설정하면 일반 표면은 깔끔하게 유지되면서 광원만 선명하게 빛납니다.

### 5단계: Volumetric Fog (볼류메트릭 포그와 빛기둥)
공기가 완전히 투명하면 원근감이 죽고 CG 티가 강하게 납니다.
- **구현 방식**: 기본 거리 감쇠는 `THREE.FogExp2`로 깔고, 가로등과 자동차 헤드라이트 앞에는 반투명 프레넬(Fresnel) 감쇠 + 노이즈 셰이더를 입힌 **가벼운 라이트 콘(Light Cone) 메시**를 배치합니다. 실시간 볼류메트릭 레이마칭보다 훨씬 가벼우면서도 시각적 체감 효과가 큽니다.

### 6단계: Color Grading + Rain (컬러 그레이딩과 비)
마지막으로 모든 패스를 한 장의 필름처럼 묶는 단계입니다.
- **구현 포인트**: 렌더러에 `THREE.ACESFilmicToneMapping`과 `OutputPass`를 적용해 하이라이트가 하얗게 날아가지 않고 부드럽게 롤오프되게 만들고, 살짝 차가운 블루-틸(그림자)과 따뜻한 앰버(가로등·실내등) 대비를 줍니다. 여기에 `InstancedMesh` 또는 `Points` 기반의 비 파티클과 노면 물결(ripple)을 얹어 정지 화면에 생동감을 불어넣습니다.

---

## 2. Three.js 선택적 HDR 블룸 + ACES 톤매핑 최소 구현

Claude에게 4~6단계를 요청할 때 가장 자주 꼬이는 부분이 **톤매핑 순서와 블룸 임계값(threshold)**입니다. 최신 Three.js(`three/addons/postprocessing/`) 기준의 표준 구성은 다음과 같습니다.

```ts
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js';

// 1. 렌더러: ACES Filmic 톤매핑 + sRGB 출력
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.05;
renderer.outputColorSpace = THREE.SRGBColorSpace;

// 2. HDR 포스트프로세싱 파이프라인 (HalfFloat RenderTarget 권장)
const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));

// threshold = 1.0 → 밝기 1.0 초과 발광체만 선택적으로 블룸
const bloomPass = new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth, window.innerHeight),
  0.45, // strength
  0.35, // radius
  1.0   // threshold
);
composer.addPass(bloomPass);
composer.addPass(new OutputPass()); // 마지막에 톤매핑·색공간 변환 수행

// 3. 헤드라이트/테일라이트용 선택적 발광 머티리얼
const tailLightMat = new THREE.MeshStandardMaterial({
  color: new THREE.Color(0x220000),
  emissive: new THREE.Color(0xff1e1e),
  emissiveIntensity: 3.2,
  toneMapped: false, // HDR 값 유지 → 블룸 대상
});
```

---

## 3. Claude Code / Codex에 단계별로 던지는 6연속 프롬프트

한 번의 프롬프트에 6가지를 몰아 넣으면 셰이더 충돌이나 검은 화면 버그가 났을 때 원인 추적이 어렵습니다. **1패스 = 1프롬프트 = 1회 화면 확인** 리듬으로 진행하는 편이 훨씬 안정적입니다.

1. *"현재 자동차와 거리 블록아웃을 유지한 채, 차체 엣지 베벨·휠아치·사이드미러·연석·가로등 디테일을 추가해 실루엣을 보강해 줘."*
2. *"모든 주요 머티리얼을 PBR(`MeshStandardMaterial`)로 전환하고, 노면에 마른 아스팔트와 젖은 웅덩이가 구분되는 Roughness/Normal 맵과 PMREM 환경 맵(IBL)을 적용해 줘."*
3. *"도로 노면에 `Reflector` 기반 평면 반사를 추가해 줘. 반사 렌더 타깃은 화면 해상도의 0.5배로 제한하고 노면 Roughness와 블렌딩해 거울처럼 과하지 않게 처리해 줘."*
4. *"`EffectComposer`에 `UnrealBloomPass`(threshold 1.0 이상)와 `OutputPass`를 연결하고, 헤드라이트·테일라이트·간판만 `toneMapped: false`와 `emissiveIntensity > 2.0`으로 선택적 블룸이 걸리게 해 줘."*
5. *"`FogExp2`로 원경 대기감을 추가하고, 가로등과 자동차 헤드라이트 앞에 프레넬 감쇠가 적용된 반투명 볼류메트릭 라이트 콘을 배치해 줘."*
6. *"`ACESFilmicToneMapping` 기반의 야간 블루-앰버 컬러 그레이딩을 다듬고, `InstancedMesh` 기반 비 파티클과 웅덩이 물결 애니메이션을 추가해 줘. 60fps 유지 여부도 함께 점검해 줘."*

---

## 4. WebGL 프레임 예산을 지키기 위한 실무 가드레일

6가지 패스를 무작정 최고 품질로 켜면 브라우저에서 즉시 15fps 이하로 떨어질 수 있습니다.

- **Planar Reflection 비용 통제**: 평면 반사는 씬을 한 번 더 렌더링하므로 드로우콜이 최대 2배로 늘어납니다. 반사 텍스처 해상도를 **0.5배(예: 512×512)**로 낮추고, 반사 카메라의 레이어(`camera.layers`)에서 원경 건물·작은 파티클을 제외해 렌더링 부하를 줄이세요.
- **Volumetric Fog는 근사(Fake)가 정답**: 브라우저 WebGL에서 풀스크린 볼류메트릭 레이마칭은 GPU 부하가 매우 큽니다. `FogExp2` + 가벼운 라이트 콘 메시 조합이 1/10 비용으로 비슷한 시네마틱 인상을 냅니다.
- **비 파티클 드로우콜 1회 유지**: 빗방울을 개별 메시로 생성하지 말고 단일 `InstancedMesh`나 `THREE.Points` + 버텍스 셰이더 루프로 처리해 드로우콜을 1회로 고정해야 합니다.

---

## 마무리

AI 코딩 에이전트는 **"더 멋지게, 더 사실적으로"** 같은 추상적 지시에는 약하지만, **구체적인 그래픽스 패스 이름과 파라미터 기준**을 주면 놀라울 정도로 정확하게 구현합니다.

다음에 Three.js나 웹 3D 게임의 비주얼이 밋밋하게 느껴진다면 "Make it realistic"을 지우고 **지오메트리 → PBR/IBL → 평면 반사 → 선택적 블룸 → 볼류메트릭 포그 → 컬러 그레이딩+비** 순서로 한 단계씩 쌓아 올려 보세요.

### 참고 자료
- 원문 Threads 포스트: [Dimitri Swan (@dimitri_swan) — "Make it realistic" won't fix your AI game](https://www.threads.com/@dimitri_swan/post/DhcOz68E9Ai)
- Three.js 공식 문서: [Post-processing & Tone Mapping](https://threejs.org/docs/)
