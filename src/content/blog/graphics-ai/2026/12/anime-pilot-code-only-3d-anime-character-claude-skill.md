---
title: 'Anime Pilot: Blender 없이 코드와 4면도로 3D 애니메이션 캐릭터를 빚는 Claude Code 스킬'
description: 'X에서 화제가 된 오픈소스 저장소 andrewtdiz/anime-pilot의 코드 기반 3D 애니메이션 캐릭터 생성 원리(253,000 트라이앵글, 셰이더 눈, 헤드리스 오버레이 비교 루프)와 엔진 무관 Claude Code 스킬(anime-character-in-code) 활용법을 정리합니다.'
pubDate: 2026-12-28
category: graphics-ai
tags: ["AI 게임 개발", "3D 생성", "캐릭터 모델", "Claude Code", "오픈소스", "워크플로우"]
heroImage: './anime-pilot-code-only-3d-anime-character-claude-skill-hero.webp'
source: 'https://x.com/shimis_88/status/2137107467171684405'
---

![직교 단면 가이드라인과 와이어프레임에서 셀 셰이딩 3D 애니메이션 캐릭터로 완성되는 과정을 표현한 대표 이미지](./anime-pilot-code-only-3d-anime-character-claude-skill-hero.webp)

AI 코딩 에이전트로 3D 게임을 만들 때 캐릭터 모델링은 가장 넘기 어려운 벽으로 꼽힙니다. AI 3D 생성기(Tripo, Meshy 등)는 리깅·토폴로지 수정이 까다롭고, 반대로 코드만으로 인체를 빚으면 원시 도형을 얹어 놓은 듯한 조잡한 결과가 나오기 쉽기 때문입니다.

최근 X([@shimis_88 포스트](https://x.com/shimis_88/status/2137107467171684405))에서 **Blender를 열지도, 기성 3D 모델을 가져오지도 않고 Claude Opus가 오직 코드와 4면도(정면·측면·후면·두상 턴어라운드)만으로 완성한 3D 애니메이션 캐릭터** 프로젝트가 소개되며 큰 관심을 모았습니다. 원저자 `@andrew_dizenzo`는 결과물뿐만 아니라 제작에 사용한 프롬프트, 참고 원화, 그리고 다른 엔진에서도 재사용할 수 있는 **Claude Code 스킬(`anime-character-in-code`)**까지 [andrewtdiz/anime-pilot](https://github.com/andrewtdiz/anime-pilot) 저장소에 MIT 라이선스로 공개했습니다.

이 글에서는 저장소의 실제 코드 구조와 `SKILL.md`, 레퍼런스 문서를 바탕으로 이 프로젝트가 어떻게 "감으로 맞추는 AI 모델링"의 한계를 돌파했는지, 그리고 Unity·Godot·Three.js·Unreal 프로젝트에 이 방법론을 어떻게 적용할 수 있는지 정리합니다.

---

## 1. Anime Pilot 저장소 팩트 체크: 정말 100% 코드인가?

공식 저장소([andrewtdiz/anime-pilot](https://github.com/andrewtdiz/anime-pilot), MIT 라이선스)를 직접 확인해 보면, 저장소 안에 사전 제작된 `.glb`나 `.fbx` 모델 파일은 존재하지 않습니다. [Clay Engine](https://clayengine.com)(v0.5.8) 환경에서 `clay run` 또는 `clay bake models/pilot.ts`를 실행하면 **TypeScript 수치 테이블에서 약 45초 만에 253,000 트라이앵글 규모의 `assets/models/pilot.glb`(15MB)을 직접 베이크**합니다.

- **신체·의상(`models/figure.ts`, `coat.ts`, `form.ts`)**: 도면에서 측정한 높이·너비·깊이 단면(slice) 테이블을 스플라인으로 이어 솔리드와 시트를 생성합니다. 예를 들어 `models/coat.ts`의 `HEM` 수치 하나만 바꾸고 다시 베이크하면 코트 기장이 즉시 달라집니다.
- **머리카락(`models/hair.ts`)**: 턴어라운드 원화에서 추적한 점들을 따라 가닥(strand) 단위로 지오메트리를 생성합니다.
- **눈과 툰 셰이딩(`src/player/face.ts`, `toon.ts`)**: **눈 텍스처를 쓰지 않고 셰이더 내부의 수학 곡선으로 직접 렌더링**해 클로즈업에서도 깨지지 않으며, 시선 이동에 따른 하이라이트 슬라이딩과 눈 깜빡임을 구현합니다.
- **리깅·보행·물리(`models/rig.ts`, `gaits.ts`, `src/player/springs.ts`)**: 정점별 본 가중치를 코드로 계산하고, 산책부터 전력질주까지 6단계 보행 속도를 짧은 파라미터 테이블로 제어하며, 머리카락과 코트는 스프링 물리로 흔들립니다.

### 저자가 솔직하게 밝힌 "코드로 즉석 계산하지 않은 요소"

저자는 `README.md`와 `prompt/README.md`에서 순수 코드 생성의 경계도 투명하게 명시했습니다.

1. **참고 원화(`prompt/character/`)**: 정면·측면·후면·두상 4면도와 각 뷰의 노멀맵 이미지를 기준으로 픽셀 좌표를 측정했습니다(이 참고 원화들은 MIT 라이선스 적용 대상에서 제외됩니다).
2. **소형 텍스처 3장(`assets/textures/`)**: 코트 주름, 벨트·바지 프린트는 `tools/`의 Python(Pillow) 스크립트로 생성했고, 엠블럼 1장을 별도 이미지로 사용했습니다.
3. **본 네이밍 규격**: 기존 애니메이션 클립 호환을 위해 본 이름과 기본 자세 방향은 Clay 스타터 마네킹 규격을 따랐습니다.

---

## 2. 핵심 비결: "비슷해 보인다"를 버린 헤드리스 오버레이 루프

`SKILL.md` 첫 문장이 이 프로젝트의 성패를 가른 핵심 원리를 정확히 요약합니다.

> **도면을 측정해 수치 테이블로 적고, 그 수치로 각 부위를 계산한 뒤, 창을 띄우지 않고 헤드리스로 렌더링해 원화 위에 겹쳐 보고(overlay), 틀린 숫자를 고친다.**

AI에게 "좀 더 애니메이션스럽게", "턱선을 조금 갸름하게"처럼 인상 비평으로 피드백하면 수정할 때마다 다른 부위가 망가지기 쉽습니다. 반면 `anime-character-in-code` 스킬은 **정량 측정(`scripts/compare.py`) + 헤드리스 고정 카메라 렌더링 + 픽셀 오버레이 비교**를 1분 이내의 짧은 루프로 자동화합니다.

```mermaid
flowchart TD
    A["1. 직교 4면도 준비<br>정면·측면·후면 + 두상 턴어라운드"] --> B["2. 픽셀 → 미터 수치화<br>compare.py measure로 단면·관절 좌표 추출"]
    B --> C["3. 코드로 파트별 빌드<br>단면 테이블 → 메시·본 가중치 베이크"]
    C --> D["4. 헤드리스 스튜디오 촬영<br>고정 시드·장망원/직교 카메라로 PNG 출력"]
    D --> E["5. 원화 오버레이 비교<br>어긋난 부위의 특정 수치 1개만 수정"]
    E --> C

    classDef prep fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef build fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef verify fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class A,B prep;
    class C,D build;
    class E verify;
```

### 10단계 제작 순서와 서브에이전트 분업 규칙

`SKILL.md`는 변경 비용이 큰 상위 구조부터 고정하는 10단계 순서를 강제합니다.

1. **레퍼런스 확보**: 원근감 없는 직교(orthographic) 전신 정·측·후면 + 두상 4면도
2. **렌더 루프 먼저 구축**: 모델링 전에 1분 안에 빌드→촬영→비교가 끝나는 커맨드부터 완성
3. **스켈레톤**: 도면의 관절 위치에 맞춰 뼈대 고정
4. **맨몸(Bare body) 솔리드**: 의상을 맨몸 위에 얹거나 잘라내야 뚫림(clipping)이 없음
5. **툰 셰이더 조기 적용**: 플랫 컬러 + 1단 셀 셰이딩 + 일정 두께 외곽선을 먼저 깔아야 형태 판단이 정확함
6. **두상과 얼굴**: 캐릭터 호감도를 결정하므로 의상 전에 먼저 승인
7. **머리카락 → 의상 → 소품** 순서로 교체 (항상 전신 실루엣을 화면에 유지)
8. **접촉 음영(Contact shade), 봉제선, 프린트**
9. **보행·대기 모션 → 머리카락·의상 스프링 물리**
10. **실제 게임 씬의 조명과 카메라에서 최종 검수**

특히 Claude Code에서 멀티 서브에이전트를 쓸 때는 **스켈레톤·맨몸·기본 팔레트를 메인 에이전트가 먼저 고정한 뒤**, 얼굴·머리카락·상의·코트·하의·모션 파트를 각각 서브에이전트에 위임하고 동일한 스케일·도면·렌더 커맨드·체크리스트를 공유하도록 설계되어 있습니다.

---

## 3. 애니메이션 룩을 결정짓는 셰이딩·조형 원칙

스킬 문서(`SKILL.md`, `references/shading.md`, `references/face.md`)에는 3D 모델이 "어색한 CG"가 아니라 "애니메이션 작화"처럼 보이게 만드는 실무 노하우가 압축되어 있습니다.

- **조명이 아니라 '작화'처럼**: 사실적인 피부 그라데이션을 피하고, 플랫 컬러에서 단호한 1단계 경계로 그림자로 넘어갑니다.
- **그림자에 색을 넣는다**: 흰 코트에는 라벤더, 검은 옷에는 짙은 블루, 피부에는 장밋빛 그림자를 씁니다. 회색 그림자는 화면을 탁하게 만듭니다.
- **얼굴은 거의 평면에 그린 작화**: 사실적인 코·광대 음영이 얼굴을 파먹지 않도록 깨끗하고 밝은 톤을 유지하고, 측면(profile)에서만 코 실루엣이 자연스럽게 살아나도록 형태를 조절합니다.
- **거리와 무관한 균일한 외곽선**: 검은색 단색 대신 인접한 재질 색을 섞은 어두운 톤으로 일정 두께의 아웃라인을 유지합니다.

---

## 4. 다른 게임 엔진(Three.js, Unity, Godot, Unreal)에서도 쓸 수 있나?

예제 구현은 Clay Engine(TypeScript)이지만, `.claude/skills/anime-character-in-code/` 스킬 문서와 `scripts/compare.py`는 **엔진 무관(engine-agnostic)**으로 작성되어 있습니다. `references/iterate.md`에는 주요 엔진별 헤드리스 자동 촬영 커맨드까지 정리되어 있습니다.

```mermaid
flowchart TD
    S["anime-character-in-code 스킬<br>(compare.py + 수치 테이블 방법론)"] --> E1["Three.js / Babylon<br>Playwright 헤드리스 Chromium + WebGL 스튜디오"]
    S --> E2["Unity<br>-batchmode -executeMethod Studio.Shoot<br>(※ -nographics 제외)"]
    S --> E3["Godot 4<br>--write-movie shots/f.png --fixed-fps 60<br>(※ --headless 제외)"]
    S --> E4["Unreal / Blender<br>-RenderOffscreen 또는 blender -b --python"]

    classDef core fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef eng fill:#e1f5fe,stroke:#0277bd,color:#082032;

    class S core;
    class E1,E2,E3,E4 eng;
```

### 내 프로젝트에 스킬 적용하기

저장소를 클론해 바로 실험하거나, 다른 프로젝트의 `.claude/skills/`(또는 전역 `~/.claude/skills/`)로 스킬 폴더만 복사해 사용할 수 있습니다.

```sh
# 1. 저장소 클론
git clone https://github.com/andrewtdiz/anime-pilot.git

# 2. 내 프로젝트로 Claude Code 스킬 복사
mkdir -p /path/to/my-game/.claude/skills
cp -r anime-pilot/.claude/skills/anime-character-in-code /path/to/my-game/.claude/skills/

# 3. 도면 픽셀 → 미터 치수 측정 (Python + Pillow 필요)
python .claude/skills/anime-character-in-code/scripts/compare.py measure reference/front.png --height 1.70 --rows 40
```

---

## 5. 실무 도입 시 확인해야 할 현실적 한계

영상 데모와 저장소 품질은 인상적이지만, 실제 게임 프로덕션에 적용하기 전에 다음 세 가지는 냉정하게 따져봐야 합니다.

1. **폴리곤 예산(253,000 트라이앵글)**: `anime-pilot`의 베이크 결과는 25만 트라이앵글(15MB GLB)로, 모바일·웹 다중 캐릭터 씬에 그대로 넣기에는 매우 무겁습니다. 실게임 투입 시 단면 분할 수(segment)를 줄이거나 LOD 베이크 버전을 별도로 생성해야 합니다.
2. **반복 토큰·시간 비용**: 원문 프롬프트 하나로 한 번에 완성된 것이 아니라, 저자가 `prompt/README.md`에 명시했듯 **수차례의 피드백과 오버레이 비교 라운드**를 거쳐 다듬어진 결과물입니다. 4면도 품질이 들쭉날쭉하면 측정 기준을 정면 도면으로 통일하는 사전 정리 작업이 필수입니다.
3. **라이선스 구분**: 코드와 스킬은 MIT 라이선스이지만, `prompt/character/`의 참고 원화 이미지는 MIT 적용 대상이 아니므로 본인 프로젝트에서는 반드시 직접 제작하거나 권리가 확보된 4면도 원화로 교체해야 합니다.

---

## 마무리

`anime-pilot`이 보여주는 가장 큰 가치는 "AI가 Blender 없이 3D 캐릭터를 만들었다"는 화제성보다, **비정형적인 3D 캐릭터 제작을 '측정 → 수치 테이블 → 헤드리스 촬영 → 오버레이 검증'이라는 소프트웨어 엔지니어링 루프로 바꾼 점**에 있습니다.

AI 코딩 에이전트로 스타일라이즈드·셀 셰이딩 3D 캐릭터를 만들고 있다면, 프롬프트를 길게 고치기 전에 먼저 이 저장소의 `anime-character-in-code` 스킬과 `compare.py` 오버레이 루프부터 프로젝트에 이식해 보시길 권합니다.

### 참고 자료
- 원문 X 포스트: [shimis (@shimis_88) — Anime Pilot 소개](https://x.com/shimis_88/status/2137107467171684405)
- 공식 GitHub 저장소: [andrewtdiz/anime-pilot (MIT)](https://github.com/andrewtdiz/anime-pilot)
- 내장 Claude Code 스킬: [anime-character-in-code/SKILL.md](https://github.com/andrewtdiz/anime-pilot/blob/mainline/.claude/skills/anime-character-in-code/SKILL.md)
- 사용 엔진: [Clay Engine](https://clayengine.com)
