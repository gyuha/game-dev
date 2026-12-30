---
title: 'AI 3D 게임을 확 바꾸는 25가지 게임 개발 용어: 조명·PBR·수면·카메라·게임 필까지'
description: 'Stefan 3D AI의 영상 "25 Words to Make Your AI Game Look Better"(16분)를 타임스탬프 기준으로 정리해, 조명·PBR·인스턴싱·수면 셰이더·후처리부터 카메라 댐핑·코요테 타임·히트스톱까지 25개 핵심 용어와 실전 AI 활용 팁을 다룹니다.'
pubDate: 2026-12-31
category: graphics-ai
tags: ["AI 게임 개발", "게임 그래픽", "렌더링", "PBR", "셰이더", "게임 필"]
heroImage: './ai-3d-game-25-graphics-and-game-feel-words-hero.webp'
source: 'https://www.youtube.com/watch?v=YKhldkWFodg'
---

![밋밋한 저폴리 백지 섬 프로토타입에서 HDRI 조명, 풀 인스턴싱, 파도·코스틱스·평면 반사, 반딧불이 파티클, 등대 볼류메트릭 포그가 어우러진 3D 플랫포머 씬으로 변화하는 모습을 표현한 대표 이미지](./ai-3d-game-25-graphics-and-game-feel-words-hero.webp)

AI 코딩 에이전트로 3D 게임을 만들었을 때 SNS의 데모와 내 결과물 사이에 큰 차이가 나는 이유는 모델 성능보다 **AI에게 건네는 게임 개발 어휘의 구체성**에 있습니다. 3D AI 크리에이터 **Stefan 3D AI**는 16분 분량의 영상([25 Words to Make Your AI Game Look Better](https://www.youtube.com/watch?v=YKhldkWFodg))에서 단순한 3D 플랫포머 프로토타입에 **25가지 핵심 용어(+ 보너스 1종)**를 하나씩 적용하며 전/후 화면이 어떻게 달라지는지 단계별로 시연합니다.

앞서 다룬 [설원 랠리·야간 버스 17개 렌더링 용어 정리](/blog/graphics-ai/2026/12/ai-3d-game-12-graphics-terms-snow-rally-breakdown/)가 주행 씬의 셰이더 파이프라인에 집중했다면, 이번 영상은 **수면(`Gerstner waves`, `Caustics`) · 식생(`Vertex animation`) · 상호작용(`Decals`)**은 물론이고 **카메라와 조작감(`Camera damping`, `Coyote time`, `Hit stop`, `Squash and stretch`)**까지 아우른다는 점에서 실무 참고 가치가 높습니다.

---

## 1. 25개 용어 전체 지도: 5단계 레이어로 정리하기

영상은 3D 플랫포머 씬을 **조명·그림자 → PBR 재질·표면 → 인스턴싱·수면·파티클 → 색보정·고급 라이팅 → 카메라·게임 필**의 5개 단계로 끌어올립니다.

```mermaid
flowchart TD
    L1["1. 조명·그림자 (0:48)<br>HDR lighting · Soft shadows · Ambient occlusion"] --> L2["2. PBR·표면 디테일 (3:18)<br>PBR materials · Normal map · Procedural noise<br>Subsurface scattering · Decals"]
    L2 --> L3["3. 인스턴싱·수면·파티클 (7:33)<br>GPU instancing · Vertex animation · Gerstner waves<br>Caustics · Planar reflections · GPU particles"]
    L3 --> L4["4. 색보정·고급 라이팅 (10:08)<br>Tone mapping · Color grading · Global illumination<br>Fresnel rim light · Emissive bloom · Volumetric fog"]
    L4 --> L5["5. 카메라·게임 필 (13:20)<br>Depth of field · Camera damping<br>Squash and stretch · Coyote time · Hit stop<br>(+ 보너스: Secondary motion)"]

    classDef l1 fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef l2 fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef l3 fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;
    classDef l4 fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef l5 fill:#fce4ec,stroke:#c2185b,color:#2b0a16;

    class L1 l1;
    class L2 l2;
    class L3 l3;
    class L4 l4;
    class L5 l5;
```

---

## 2. 단계별 25가지 용어 상세 정리 (타임스탬프 기준)

### 1단계: 조명과 그림자 ([0:48](https://youtu.be/YKhldkWFodg?t=48))

| 번호 | 용어 | 시점 | 역할 및 실전 포인트 |
| --- | --- | --- | --- |
| 1 | **HDR lighting (HDRI)** | [0:54](https://youtu.be/YKhldkWFodg?t=54) | 360도 환경 맵을 광원이자 배경으로 사용해 맑은 낮·야간 분위기를 즉시 전환 |
| 2 | **Soft shadows** | [1:18](https://youtu.be/YKhldkWFodg?t=78) | 날카로운 직선 그림자 대신 부드러운 경계의 그림자로 공간감 확보 |
| 3 | **Ambient occlusion (AO)** | [1:39](https://youtu.be/YKhldkWFodg?t=99) | 오브젝트 틈새·접지 부위의 깊이 음영. 실시간 생성과 텍스처 베이크 중 최적화 기준에 맞춰 선택 |

> **에셋 교체 팁 ([2:16](https://youtu.be/YKhldkWFodg?t=136))**: 영상에서는 본격적인 재질 작업 전에 코드로 만든 단순 도형을 AI 3D 생성 모델(영상에서는 스폰서 도구인 Tripo H 3.5 하이폴리·Tripo P2 로우폴리·Smart UV를 예시로 사용)로 교체해 기본 실루엣을 먼저 확보합니다.

### 2단계: PBR 재질과 표면 디테일 ([3:18](https://youtu.be/YKhldkWFodg?t=198))

| 번호 | 용어 | 시점 | 역할 및 실전 포인트 |
| --- | --- | --- | --- |
| 4 | **PBR materials** | [3:25](https://youtu.be/YKhldkWFodg?t=205) | 컬러 텍스처 외에 거칠기(Roughness)·금속성(Metallic)·투명도 맵을 더해 가죽·금속·털 질감을 영역별로 분리 |
| 5 | **Normal map** | [4:44](https://youtu.be/YKhldkWFodg?t=284) | 광원 회전에 실시간으로 반응하는 표면 요철(바위·모래·털). 정적 조명만 쓴다면 베이크로 대체 가능 |
| 6 | **Procedural noise** | [5:36](https://youtu.be/YKhldkWFodg?t=336) | 단색·반복 타일 바닥 위에 여러 톤을 자연스럽게 섞어 평면의 인위적인 반복감 제거 |
| 7 | **Subsurface scattering** | [6:30](https://youtu.be/YKhldkWFodg?t=390) | 나뭇잎·피부·밀랍처럼 빛이 내부를 투과해 은은하게 비치는 깊이감 표현 |
| 8 | **Decals** | [6:53](https://youtu.be/YKhldkWFodg?t=413) | 모래·눈 발자국, 탄흔, 벽면 얼룩 등을 스티커처럼 덧입히는 기법. 매우 가벼워 웹·모바일 최적화에 유리 |

### 3단계: 인스턴싱 · 수면 · 파티클 ([7:33](https://youtu.be/YKhldkWFodg?t=453))

| 번호 | 용어 | 시점 | 역할 및 실전 포인트 |
| --- | --- | --- | --- |
| 9 | **GPU instancing** | [7:38](https://youtu.be/YKhldkWFodg?t=458) | 풀잎처럼 수천 개가 반복되는 오브젝트를 프레임 저하 없이 대량 렌더링 |
| 10 | **Vertex animation** | [8:09](https://youtu.be/YKhldkWFodg?t=489) | 풀·나뭇잎·나무의 바람 흔들림을 스켈레톤 없이 정점 셰이더로 가장 가볍게 구현 |
| 11 | **Gerstner waves** | [8:41](https://youtu.be/YKhldkWFodg?t=521) | 자연스러운 파도 곡면을 만드는 클래식 수면 기법(표면 포말 Foam을 함께 요청하면 완성도 상승) |
| 12 | **Caustics** | [9:01](https://youtu.be/YKhldkWFodg?t=541) | 얕은 연못·수영장 바닥에 일렁이는 수중 빛 무늬(깊은 바다보다 얕은 수면에서 효과적) |
| 13 | **Planar reflections** | [9:27](https://youtu.be/YKhldkWFodg?t=567) | 수면에 주변 지형과 하늘을 선명하게 비추는 평면 반사 |
| 14 | **GPU particles** | [9:44](https://youtu.be/YKhldkWFodg?t=584) | 반딧불이·먼지·불티 등 대량의 부유 입자를 GPU에서 저비용으로 시뮬레이션 |

### 4단계: 색보정과 고급 라이팅·후처리 ([10:08](https://youtu.be/YKhldkWFodg?t=608))

| 번호 | 용어 | 시점 | 역할 및 실전 포인트 |
| --- | --- | --- | --- |
| 15 | **Tone mapping** | [10:19](https://youtu.be/YKhldkWFodg?t=619) | HDRI와 여러 조명을 합쳤을 때 색이 과포화되거나 날아가는 현상을 정규화 |
| 16 | **Color grading** | [10:41](https://youtu.be/YKhldkWFodg?t=641) | 게임 전체의 색감 통일. **실전 팁**: Claude에게 실시간 슬라이더 패널을 만들게 해 직접 보며 튜닝 |
| 17 | **Global illumination (GI)** | [11:20](https://youtu.be/YKhldkWFodg?t=680) | 붉은 벽에 반사된 빛이 옆 오브젝트에 붉은빛을 물들이는 간접광 바운스(항상 필수는 아니지만 분위기 강화에 유효) |
| 18 | **Fresnel rim light** | [11:51](https://youtu.be/YKhldkWFodg?t=711) | 캐릭터 외곽선을 따라 얇은 하이라이트를 둘러 특히 야간 씬에서 실루엣 분리 |
| 19 | **Emissive bloom** | [12:18](https://youtu.be/YKhldkWFodg?t=738) | 자체 발광 오브젝트 주변에 부드러운 빛 번짐을 추가해 조명 포인트 강조 |
| 20 | **Volumetric fog** | [12:53](https://youtu.be/YKhldkWFodg?t=773) | 등대 빛줄기나 지면 안개에 공간감 부여. **성능 비용이 매우 크므로** 필요한 국소 영역에만 신중히 적용 |

### 5단계: 카메라와 게임 필(Game Feel) ([13:20](https://youtu.be/YKhldkWFodg?t=800))

| 번호 | 용어 | 시점 | 역할 및 실전 포인트 |
| --- | --- | --- | --- |
| 21 | **Depth of field (DOF)** | [13:26](https://youtu.be/YKhldkWFodg?t=806) | 원경 블러로 주인공 시선 집중 및 거리감 강조(젤다 시리즈처럼 인게임 컷신에 특히 효과적) |
| 22 | **Camera damping** | [14:12](https://youtu.be/YKhldkWFodg?t=852) | 캐릭터를 직결 추적하지 않고 미세한 지연을 두어 부드럽고 자연스러운 카메라 추종 구현 |
| 23 | **Squash and stretch** | [14:41](https://youtu.be/YKhldkWFodg?t=881) | 점프·착지 시 캐릭터가 탄력 있게 찌그러지고 늘어나는 과장 모션 추가 |
| 24 | **Coyote time** | [14:59](https://youtu.be/YKhldkWFodg?t=899) | 절벽 끝에서 발이 떨어진 직후 몇 프레임 동안 점프 입력을 허용해 플랫포머 조작감 대폭 개선 |
| 25 | **Hit stop** | [15:15](https://youtu.be/YKhldkWFodg?t=915) | 타격·충돌·핵심 이벤트 순간에 아주 짧게 시간을 멈추거나 느리게 해 손맛 극대화 |

> **보너스 26번째 용어 — Secondary motion ([15:40](https://youtu.be/YKhldkWFodg?t=940))**: 캐릭터가 점프할 때 모자나 귀가 본체보다 한 박자 늦게 따라 흔들리는 보조 물리 애니메이션입니다. 영상에서는 Claude가 보조 물리 영향 영역을 주황색 웨이트로 칠해 적용하는 예시를 보여 줍니다.

---

## 3. 실전 적용 시 성능·튜닝 체크포인트

25개 용어를 한 번에 프롬프트에 쏟아붓기보다 **성능 가성비가 높은 기본 세트**와 **고비용 선택 효과**를 구분해 단계적으로 요청하는 편이 안전합니다.

```mermaid
flowchart TD
    B["기본 필수 세트 (저비용·고체감)<br>HDRI · Soft shadows · PBR + Normal + Procedural noise<br>GPU instancing · Vertex animation · Tone mapping · Color grading<br>Camera damping · Coyote time · Hit stop"] --> O["장면별 선택 세트 (비용 주의)<br>수면 씬: Gerstner waves + Caustics + Planar reflections<br>야간·컷신: Fresnel rim light + Emissive bloom + DOF<br>최상위 옵션: GI · Subsurface scattering · Volumetric fog"]

    classDef base fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;
    classDef opt fill:#fff3e0,stroke:#ef6c00,color:#1f1300;

    class B base;
    class O opt;
```

- **실시간 튜닝 패널 활용**: `Color grading`, `Bloom`, `DOF`, `Camera damping`처럼 수치 감각이 중요한 항목은 매번 프롬프트로 숫자를 고치지 말고, 영상에서 소개한 것처럼 **AI에게 간단한 디버그 슬라이더 패널을 먼저 만들게 한 뒤** 최적 값을 찾아 코드에 고정하는 워크플로가 훨씬 빠릅니다.
- **스폰서 구간 구분**: 영상 중반부(`2:16`~`3:17`)의 Tripo AI 소개 및 추천 코드는 유료 도구 프로모션 구간이므로, 프로젝트 예산에 따라 Blender MCP나 무료 3D 에셋 DB([OpenGame GCD](/blog/resources/2026/12/opengame-gcd-2375-free-3d-characters-mcp-guide/)) 등으로 자유롭게 대체할 수 있습니다.

---

## 마무리

이 영상의 가장 큰 가치는 **"보기에 좋은 게임"을 넘어 "만져 보면 좋은 게임"까지 AI 프롬프트 어휘를 확장해 주었다는 점**입니다. 그래픽 셰이더 20종으로 화면의 첫인상을 끌어올린 뒤, 마지막 5종(`DOF`, `Camera damping`, `Squash and stretch`, `Coyote time`, `Hit stop`)과 `Secondary motion`을 얹는 순간 프로토타입이 비로소 실제 게임처럼 느껴지기 시작합니다.

### 참고 자료
- 원문 YouTube 영상: [Stefan 3D AI — 25 Words to Make Your AI Game Look Better](https://www.youtube.com/watch?v=YKhldkWFodg)
- 함께 보면 좋은 글: [AI 3D 게임에 그래픽 용어를 넣으면 벌어지는 일: 설원 랠리 12개·야간 버스 10개 프롬프트 통합 해부](/blog/graphics-ai/2026/12/ai-3d-game-12-graphics-terms-snow-rally-breakdown/)
