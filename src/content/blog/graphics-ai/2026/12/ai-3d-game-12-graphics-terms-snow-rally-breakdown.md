---
title: 'AI 3D 게임에 그래픽 용어를 넣으면 벌어지는 일: 설원 랠리 12개·야간 버스 10개 프롬프트 통합 해부'
description: '유튜브 쇼츠 2편(비상계단 설원 랠리 12개 용어, 오웬 야간 시내버스 10개 프롬프트)을 교차 분석해 중복을 제거한 17가지 3D 그래픽 용어를 5개 렌더링 레이어로 정리하고, 환경별 선택 기준과 연출 팩트체크를 다룹니다.'
pubDate: 2026-12-28
category: graphics-ai
tags: ["AI 게임 개발", "게임 그래픽", "렌더링", "PBR", "셰이더", "최적화"]
heroImage: './ai-3d-game-12-graphics-terms-snow-rally-breakdown-hero.webp'
source: 'https://www.youtube.com/shorts/soLzh3xSoZw'
---

![단순한 백지 설원 프로토타입에서 핵심 3D 그래픽 패스를 거쳐 노을빛 설원 랠리 씬으로 변모하는 모습을 표현한 대표 이미지](./ai-3d-game-12-graphics-terms-snow-rally-breakdown-hero.webp)

AI 코딩 에이전트로 3D 게임을 만들 때 "진짜 같게 만들어 줘", "멋지게 만들어 줘"처럼 추상적으로 요청하면 하얀 바닥에 상자 자동차가 떠 있거나 엉뚱한 장식만 추가된 화면이 나오기 쉽습니다. 최근 유튜브 쇼츠에서 같은 문제의식을 다룬 두 영상이 연달아 주목받았습니다.

- **사례 1 — 설원 랠리 12개 용어**: 채널 **비상계단**의 [AI 게임에 그래픽 용어 12개 넣은 결과](https://www.youtube.com/shorts/soLzh3xSoZw) (개발자 `@JulienBrevalun`의 설원 주행 시연 소개)
- **사례 2 — 야간 시내버스 10개 프롬프트**: 채널 **오웬 | 게으른 빌더**의 [AI 게임이 사실적으로 바뀌는 프롬프트 10개](https://www.youtube.com/shorts/4oWWHMVM_Uk) (상자 버스 프로토타입을 비 오는 밤거리로 바꾸는 10단계 정리)

두 영상을 나란히 놓고 보면 흥미로운 패턴이 드러납니다. **배경은 '낮·노을 설원'과 '비 오는 야간 도심'으로 완전히 다르지만, 핵심 그래픽 용어 5개가 정확히 겹치고 나머지 용어는 환경(자연 지형 vs 도시 야경)에 따라 갈립니다.** 이 글에서는 두 사례의 중복을 정리한 **총 17가지 3D 그래픽 용어**를 실제 게임 엔진 파이프라인 5단계로 통합하고, 연출 시연과 실무 적용 사이의 한계까지 함께 짚어 봅니다.

---

## 1. 두 쇼츠 교차 분석: 공통 5개 핵심 vs 환경별 특화 용어

두 영상이 제시한 22개(12 + 10) 키워드에서 겹치는 항목을 추리면 **5개의 공통 핵심 패스**가 남고, 나머지는 장면의 성격에 맞춰 분기됩니다.

```mermaid
flowchart TD
    CORE["공통 핵심 5종<br>HDRI(환경 조명) · Planar reflection<br>Volumetric light · Particles · Motion blur"] --> SNOW["설원·자연 환경 특화 7종<br>Procedural noise · Normal maps · Roughness map<br>Ambient occlusion · Soft shadows<br>Subsurface scattering · Color grade"]
    CORE --> CITY["야간·도심 환경 특화 5종<br>High poly meshes · Texture mapping<br>GPU instancing · PBR materials<br>Emissive maps"]

    classDef core fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef snow fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef city fill:#ede7f6,stroke:#4527a0,color:#1a1033;

    class CORE core;
    class SNOW snow;
    class CITY city;
```

| 구분 | 설원 랠리 (12개) | 야간 시내버스 (10개) |
| --- | --- | --- |
| **출발 상태** | 백지 설원 바닥 + 단순 자동차 | 상자(Box) 형태의 버스 프로토타입 |
| **핵심 분위기** | 노을빛 자연 설원·빙판 호수 | 비 오는 밤·네온 간판 상가 거리 |
| **지오메트리·배치 강조점** | `Procedural noise`로 자연 지형 기복 생성 | `High poly meshes`로 차체 교체, `GPU instancing`으로 상가 거리 대량 배치 |
| **재질·발광 강조점** | `Normal`, `Roughness`, `Subsurface scattering`으로 눈·얼음 질감 분리 | `Texture mapping`, `PBR materials`로 도장 광택, `Emissive maps`로 간판 발광 |
| **공통 5종 활용** | 노을 `HDRI sky`, 빙판 반사, 눈보라, 노을 빛줄기, 랠리 모션 블러 | `Night HDRI`, 젖은 도로 반사, 비·연기, 헤드라이트 빛줄기, 주행 모션 블러 |

---

## 2. 통합 17가지 그래픽 용어: 5단계 렌더링 파이프라인

실제 게임 엔진이나 AI 코딩 프롬프트에 적용할 때는 영상에 나온 순서대로 나열하기보다 **지오메트리 → 표면·재질 → 조명·반사 → 대기·파티클 → 카메라·후처리**의 5개 레이어로 묶어 단계별로 지시하는 편이 훨씬 안정적입니다.

```mermaid
flowchart TD
    L1["1. 지오메트리·씬 구성<br>High poly meshes · Procedural noise · GPU instancing"] --> L2["2. 표면·재질<br>Texture mapping · PBR materials · Normal maps<br>Roughness map · Emissive maps · Subsurface scattering"]
    L2 --> L3["3. 조명·반사<br>HDRI(Sky/Night) · Ambient occlusion<br>Soft shadows · Planar reflection"]
    L3 --> L4["4. 대기·파티클<br>Particles / Particle system · Volumetric light"]
    L4 --> L5["5. 카메라·후처리<br>Motion blur · Color grade"]

    classDef geo fill:#fce4ec,stroke:#c2185b,color:#2b0a16;
    classDef surf fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef light fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef atm fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef post fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class L1 geo;
    class L2 surf;
    class L3 light;
    class L4 atm;
    class L5 post;
```

### 통합 치트시트 (17개 용어)

| 레이어 | 그래픽 용어 | 출처 | 해결하는 문제 | AI 프롬프트·엔진 적용 핵심 |
| --- | --- | --- | --- | --- |
| **1. 지오메트리** | **High poly meshes** | 버스 | 상자·원시 도형처럼 어색한 실루엣 | 핵심 주인공 오브젝트(차량·캐릭터)의 메시 디테일과 곡면 분할 상향 |
| **1. 지오메트리** | **Procedural noise** | 설원 | 종이처럼 평평한 바닥 | Perlin/Simplex/FBM 노이즈로 자연 지형 기복과 눈 결 생성 |
| **1. 지오메트리** | **GPU instancing** | 버스 | 텅 빈 배경·건물 배치 시 드로우콜 폭증 | 상가·가로등·나무 등 반복 에셋을 단일 드로우콜 인스턴싱으로 대량 배치 |
| **2. 표면·재질** | **Texture mapping** | 버스 | 단색 폴리곤 벽과 도로 | UV 매핑 기반으로 아스팔트·벽돌·창문 등 실제 표면 텍스처 적용 |
| **2. 표면·재질** | **PBR materials** | 버스 | 장난감 같은 인위적 광택 | Metallic/Roughness 물리 기반 셰이더로 차체 도장·금속 반사 구현 |
| **2. 표면·재질** | **Normal maps** | 설원 | 평면 도로에 깊이감이 없음 | 바퀴 자국(tire rut)과 표면 요철을 폴리곤 증가 없이 법선 맵으로 표현 |
| **2. 표면·재질** | **Roughness map** | 설원 | 얼음·눈·타이어가 같은 광택 | 얼음·물웅덩이(0.05~0.15)와 눈·고무(0.7~0.9)의 거칠기 분리 |
| **2. 표면·재질** | **Emissive maps** | 버스 | 밤거리인데 간판·등화류가 꺼져 보임 | 네온 간판·헤드라이트·신호등에 자체 발광 맵 적용(Bloom과 함께 사용) |
| **2. 표면·재질** | **Subsurface scattering** | 설원 | 눈더미가 딱딱한 석고처럼 보임 | 눈·얼음 가장자리로 빛이 투과해 푸른빛이 감도는 산란 근사 |
| **3. 조명·반사** | **HDRI (Sky / Night)** | 공통 | 단색 배경과 밋밋한 직사광 | 노을(`HDRI sky`) 또는 야간(`Night HDRI`) 환경 맵(IBL)으로 전체 색온도·반사 통일 |
| **3. 조명·반사** | **Ambient occlusion** | 설원 | 차량이 바닥에 붕 떠 보임 | 차체 하부·타이어 접지 부위에 접촉 음영(SSAO/베이크 AO) 추가 |
| **3. 조명·반사** | **Soft shadows** | 설원 | 면도날처럼 날카로운 부자연스러운 그림자 | PCF/PCSS 기반 부드러운 그림자 경계(펜엄브라) 적용 |
| **3. 조명·반사** | **Planar reflection** | 공통 | 밋밋한 회색 얼음 호수·젖은 아스팔트 | 수면·빙판·젖은 도로 기준 대칭 카메라 반사(해상도 0.5x 권장) |
| **4. 대기·파티클** | **Particles** | 공통 | 정적이고 어색한 환경 효과 | 설원 눈보라 스프레이, 야간 빗줄기·배기가스 연기를 파티클 시스템으로 구현 |
| **4. 대기·파티클** | **Volumetric light** | 공통 | 공기가 텅 비어 공간감이 약함 | 숲 사이 노을 빛줄기 및 야간 헤드라이트 원뿔형 빛줄기 연출 |
| **5. 후처리** | **Motion blur** | 공통 | 빠르게 달려도 느려 보임 | 카메라 속도 벡터·휠 회전 잔상으로 주행 속도감 부여 |
| **5. 후처리** | **Color grade** | 설원 | 요소마다 색감이 따로 놈 | ACES Filmic 톤매핑 + 3D LUT로 전체 씬의 시네마틱 톤 통합 |

---

## 3. 시연 영상 팩트체크: 연출과 실무 사이의 경계

두 영상 모두 짧은 시간 안에 그래픽 용어의 위력을 직관적으로 보여 주지만, 소규모 개발자가 AI 에이전트에 그대로 적용하기 전에 반드시 짚어야 할 현실적 제약이 있습니다.

1. **소스코드·실행 빌드 미공개**: 설원 랠리 원본 게시물에는 실행 가능한 웹 데모나 저장소가 공개되지 않았고, 야간 버스 쇼츠 역시 댓글로 프롬프트를 배포하는 구조라 "단어 10~12개 입력만으로 저 영상과 동일한 실시간 게임이 나온다"는 주장은 독립 검증되지 않았습니다.
2. **지오메트리 교체는 셰이더와 별개**: 설원 랠리 시연에서는 1단계 `Procedural noise` 직후부터 저폴리 나무와 지형 모델 자체가 크게 바뀌어 연출 시연에 가깝다는 지적이 나왔습니다. 반대로 야간 버스 영상이 맨 앞에 **`High poly meshes`와 `GPU instancing`을 별도 단계로 분리해 놓은 점**이 실제 파이프라인에 더 가깝습니다. 실무에서는 AI에게 셰이더만 요구하지 말고, **에셋·메시 품질 교체와 인스턴싱 배치 단계를 먼저 분리해 지시**해야 합니다.
3. **WebGL·모바일 성능 예산 관리**: 17개 용어를 한 번에 켜면 브라우저(Three.js)나 모바일 환경에서는 프레임이 급격히 떨어집니다. 특히 `High poly meshes`(정점 수 폭증), `Planar reflection`(드로우콜 최대 2배), `Subsurface scattering`(프래그먼트 연산 증가), `Volumetric light`(풀스크린 레이마칭 비용), `Motion blur`(속도 버퍼 패스)는 무거운 축에 속합니다.
   - **기본 뼈대 (가성비 우선)**: `GPU instancing` + `PBR(Texture·Normal·Roughness)` + `HDRI` + `AO` + `Color grade` (야간 씬이라면 `Emissive maps` 추가)
   - **고비용 효과 대체**: `Planar reflection`은 0.5x 저해상도 또는 SSR/큐브맵으로, `Volumetric light`는 반투명 라이트 콘 메시로, `SSS`는 저비용 프레넬 근사로 대체하는 편이 안전합니다.

---

## 마무리

두 쇼츠를 함께 비교해 보면 결론은 명확합니다. **AI로 3D 게임 비주얼을 끌어올리는 핵심은 감각적인 형용사가 아니라, ① 형태·배치(`High poly`, `Procedural noise`, `GPU instancing`) → ② 재질(`PBR`, `Normal`, `Roughness`, `Emissive`) → ③ 조명·반사(`HDRI`, `AO`, `Planar reflection`) → ④ 대기·후처리(`Particles`, `Volumetric light`, `Motion blur`, `Color grade`)로 이어지는 정확한 엔진 어휘와 순서**입니다.

지금 작업 중인 3D 프로토타입이 있다면, 먼저 씬의 성격(낮·자연 vs 밤·도시)에 맞춰 위 17개 목록에서 **핵심 6~8개만 골라 레이어 순서대로 적용**하며 프레임률 변화를 점검해 보시길 권합니다.

### 참고 자료
- 원문 YouTube Shorts 1: [비상계단 — AI 게임에 그래픽 용어 12개 넣은 결과](https://www.youtube.com/shorts/soLzh3xSoZw)
- 원문 YouTube Shorts 2: [오웬 | 게으른 빌더 — AI 게임이 사실적으로 바뀌는 프롬프트 10개](https://www.youtube.com/shorts/4oWWHMVM_Uk)
- 함께 보면 좋은 글: ["Make it realistic" 대신 Claude에 요청해야 할 Three.js 6단계 렌더링 패스](/blog/graphics-ai/2026/12/threejs-ai-game-six-rendering-passes-beyond-make-it-realistic/)
