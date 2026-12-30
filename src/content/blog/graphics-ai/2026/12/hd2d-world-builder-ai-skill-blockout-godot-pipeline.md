---
title: 'HD-2D World Builder: 한 문장에서 걸어 다닐 수 있는 HD-2D 맵까지 검증하는 AI 에이전트 스킬'
description: '오픈소스 프로젝트 Return7-T/hd2d-world-builder(v0.4.0, MIT)의 6단계 HD-2D 레벨 제작 워크플로, 오프라인 Three.js·Godot 화이트박스 생성기, 7종 자동 검증 스크립트, 8종 조명 프리셋과 현실적 적용 범위를 정리합니다.'
pubDate: 2026-12-30
category: graphics-ai
tags: ["HD-2D", "AI 게임 개발", "Godot", "Blender", "Three.js", "레벨 디자인"]
heroImage: './hd2d-world-builder-ai-skill-blockout-godot-pipeline-hero.webp'
source: 'https://github.com/Return7-T/hd2d-world-builder'
---

![화이트박스 3D 블록아웃에서 픽셀 텍스처와 따뜻한 등불 조명, 미니어처 피사계 심도가 어우러진 HD-2D 마을 디오라마로 완성되는 과정을 표현한 대표 이미지](./hd2d-world-builder-ai-skill-blockout-godot-pipeline-hero.webp)

*옥토패스 트래블러* 스타일의 **HD-2D** 맵을 AI 코딩 에이전트나 생성 도구로 만들 때 가장 흔히 겪는 실패는 "컨셉 아트에서 곧장 건물 모델링과 텍스처로 넘어가는 것"입니다. 겉보기에 그럴듯한 마을을 만들어도 막상 캐릭터를 걸어 보게 하면 다리 아래 통과 높이가 부족해 끼이거나, 계단 연결이 끊어져 다른 층으로 순간 이동하거나, 전경 지붕이 주인공과 랜드마크를 가려 버리는 문제가 뒤늦게 터집니다.

MIT 라이선스로 공개된 **[Return7-T/hd2d-world-builder](https://github.com/Return7-T/hd2d-world-builder)**(`v0.4.0`, GitHub 546★)는 이 문제를 정면으로 해결하는 **AI 코딩 에이전트용 Skill 패키지 + 오프라인 블록아웃 생성기 + 자동 검증 스크립트 + Godot 프리뷰 템플릿**입니다. 핵심 철학은 단순합니다. **"건물을 예쁘게 깎기 전에, 먼저 동선을 비교하고 미터 단위 3D 화이트박스(Blockout)를 직접 걸어 보며 통과·시야·높이를 검증하라"**는 것입니다.

---

## 1. 6단계 HD-2D 레벨 제작 파이프라인

이 Skill(`skills/hd2d-world-builder/SKILL.md`)은 AI 어시스턴트가 한 번에 결과물을 쏟아내지 못하도록, 단계별 산출물과 사용자 승인 게이트를 둔 **6단계 프롬프트 흐름**([docs/en/prompts.md](https://github.com/Return7-T/hd2d-world-builder/blob/main/docs/en/prompts.md))으로 구성됩니다.

```mermaid
flowchart TD
    S1["1. 동선 비교 (Compare routes)<br>동일 카메라 각도로 2~3개 배치안 비교<br>첫 랜드마크 시야·귀환 동선 차이 제시"] --> S2["2. 미터 단위 설계도화 (Plan)<br>문 높이 기준 스케일 확정<br>world.json · routes.json 작성"]
    S2 --> S3["3. 화이트박스 시주 (Blockout)<br>check-world.mjs → blockout.mjs<br>plan.svg · 오프라인 HTML · GLB · Godot 프로젝트 생성"]
    S3 --> S4["4. 편집 가능한 정밀 모델링 (Modeling)<br>승인된 레이아웃·충돌 보존하며 Blender 교체<br>check-clearance.py · check-modeling.mjs"]
    S4 --> S5["5. 픽셀 텍스처·표면 작업 (Surfaces)<br>캐릭터 픽셀 밀도 기준 UV·타일링·투명 소품 분리<br>check-stage.mjs · audit-art.mjs"]
    S5 --> S6["6. 실기 조명·DOF·파티 검증 (Play Review)<br>Godot 4.8 Forward+ 8종 조명 · DOF(F키)<br>파티 주행·전경 가림·오클루전 실루엣 확인"]

    classDef plan fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef block fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef art fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef play fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class S1,S2 plan;
    class S3 block;
    class S4,S5 art;
    class S6 play;
```

특히 1단계에서 **"입구에서 종탑은 보이지만 다리를 건너고 같은 다리 아래를 지나 돌아가야 도착하는 마을"** 같은 공간 아이디어를 주면, AI가 2~3개의 대안 동선을 먼저 비교해 선택을 기다린 뒤 `world.json`과 `routes.json`으로 내리는 구조가 인상적입니다.

---

## 2. Node.js 18+로 바로 실행하는 화이트박스 & 4종 샘플 맵

설치 과정이 가볍습니다. 저장소의 `skills/hd2d-world-builder` 폴더를 프로젝트의 에이전트 스킬 디렉터리에 넣거나, Node.js 18+ 환경에서 내장된 4종 샘플 맵을 바로 빌드해 볼 수 있습니다(Three.js가 `templates/web/vendor/three.min.js`에 오프라인 번들되어 있습니다).

```sh
# 1) 맵 데이터 및 동선 정합성 검사
node scripts/check-world.mjs examples/terraces/world.json

# 2) 4종 샘플 맵 화이트박스 빌드 (오프라인 HTML + plan.svg + GLB + Godot 프로젝트)
node scripts/blockout.mjs examples/terraces/world.json ../demo-port
node scripts/blockout.mjs examples/grove/world.json ../demo-forest
node scripts/blockout.mjs examples/basin/world.json ../demo-basin
node scripts/blockout.mjs examples/estuary/world.json ../demo-estuary

# 3) 동선 전체에서 플레이어·랜드마크 카메라 가림 여부 검사
node scripts/check-views.mjs examples/basin/world.json --route all
```

빌드된 폴더의 `index.html`을 브라우저로 열면 **WASD 이동 + Space 조감도 전환**으로 즉시 걸어 다닐 수 있습니다.

| 샘플 맵 | 지형 및 동선 특징 |
| --- | --- |
| `terraces` | 다리 위를 건넌 뒤 같은 다리 아래를 통과하는 입체 교차 항구 마을 |
| `grove` | 평지 기반 단독 가옥 중심의 기본 숲 지형 |
| `basin` (`v0.4.0`) | 깊은 연못을 중심으로 동쪽 계단과 서쪽 경사로가 순환 루프를 이루는 오아시스 시장 |
| `estuary` (`v0.4.0`) | 수로를 가로지르는 목재 데크에서 전망대로 분기되는 조석림 |

---

## 3. 자동 검증 스크립트와 Godot 4.8 프리뷰 템플릿

`hd2d-world-builder`가 단순한 프롬프트 모음집과 다른 결정적 지점은 **AI의 감각적 답변 대신 파일·기하학 기반 검증 스크립트를 단계마다 물려 놓았다는 점**입니다.

```mermaid
flowchart TD
    W["world.json · routes.json"] --> C1["check-world.mjs<br>레이아웃·층간 연결·규칙(rules.json) 검사"]
    W --> C2["check-views.mjs<br>동선별 플레이어·랜드마크 시야 가림 검사"]
    G["Blender / 정밀 GLB"] --> C3["check-clearance.py (Blender)<br>동선상 바닥 지지·머리 위 통행 여유(Clearance) 검사"]
    G --> C4["check-modeling.mjs / check-stage.mjs<br>레이아웃 보존·UV·베이스컬러 텍스처 점검"]
    G --> C5["audit-art.mjs<br>현재 GLB vs 승인된 blockout.glb 비교<br>중복 지오메트리·UV 의심 구간 탐지"]
    A["픽셀 아틀라스"] --> C6["inspect-atlas.py<br>스프라이트 시트·투명 영역 점검"]

    classDef in fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef chk fill:#fff3e0,stroke:#ef6c00,color:#1f1300;

    class W,G,A in;
    class C1,C2,C3,C4,C5,C6 chk;
```

### Godot 4.8 Forward+ 실기 프리뷰 기능
생성된 `project.godot`을 **Godot 4.8 Forward+**로 열면 `templates/godot/`에 포함된 조명·셰이더 키트로 즉시 화면을 비교할 수 있습니다.

- **숫자키 `1`~`8` — 8종 조명 프리셋 전환**: `1` 중성 주광(기본), `2` 설원 황혼, `3` 숲 그늘, `4` 해안 일조, `5` 흐린 날, `6` 등불 야경, `7` 동굴, `8` 건조 일조를 동일 카메라 각도에서 즉시 비교합니다.
- **`F` 키 — 피사계 심도(DOF) 독립 토글**: 조명과 분리해 블러 효과를 켜고 끌 수 있으며, 조감도 전환 시 자동으로 꺼집니다.
- **HD-2D 전용 셰이더 템플릿**: 전경 오브젝트 뒤에 캐릭터가 가려질 때 실루엣을 띄워 주는 `occluded_silhouette.gdshader`, 픽셀 지면·수면용 `pixel_ground.gdshader` / `pixel_water.gdshader`가 함께 포함됩니다.

---

## 4. 도입 전 알아야 할 현실적 범위와 한계

저장소 문서가 아주 투명하게 선을 긋고 있는 지점들을 놓치지 말아야 합니다.

1. **생성기가 최종 아트를 자동으로 뽑아 주지는 않음**: README의 오아시스 시장 비교 이미지에서도 명확히 밝히듯, `blockout.mjs`가 자동으로 만들어 주는 것은 **걸어 다닐 수 있는 화이트박스·GLB·Godot 프리뷰**까지입니다. 완성된 HD-2D 마을 화면은 그 위에 **별도의 Blender 정밀 모델링, 픽셀 텍스처 제작, Godot 머티리얼 세팅**을 거쳐야 합니다.
2. **야외(Outdoor) 맵 중심 · Godot 데스크톱 검증**: 현재 워크플로는 주로 야외 필드를 대상으로 하며, 화이트박스는 브라우저·Godot에서, 최종 씬은 **Godot 데스크톱**에서 검증되었습니다. **Unity와 Unreal Engine 전체 파이프라인은 아직 검증되지 않았습니다.**
3. **스킬 내부 문서는 중국어 기반**: 설치되는 `SKILL.md` 본문은 중국어로 작성되어 있지만, 에이전트에게 한국어나 영어로 지시하고 원하는 언어로 응답받도록 요청하면 그대로 동작합니다(영문·일문 문서도 `docs/en/`, `docs/ja/`에 함께 제공됩니다).

---

## 마무리

`hd2d-world-builder`의 진짜 가치는 HD-2D 풍의 예쁜 스크린샷을 한 방에 뽑아 주는 데 있지 않습니다. **AI 에이전트가 가장 약한 "3D 공간 감각·층간 통행·카메라 가림·에셋 재사용 감사"를 `world.json` 스키마와 7종 자동 검증 스크립트, 6단계 승인 게이트로 구조화한 레퍼런스 아키텍처**라는 점에 있습니다.

Godot과 Blender 기반으로 HD-2D RPG나 쿼터뷰 인디 게임을 준비하고 있다면, 이 Skill을 그대로 프로젝트에 붙여 `terraces`나 `basin` 샘플을 먼저 걸어 보거나, `check-views.mjs`와 `audit-art.mjs`의 검증 패턴을 자체 AI 레벨 파이프라인에 이식해 보시길 권합니다.

### 참고 자료
- GitHub 저장소: [Return7-T/hd2d-world-builder (MIT License)](https://github.com/Return7-T/hd2d-world-builder)
- 영문 README: [README.en.md](https://github.com/Return7-T/hd2d-world-builder/blob/main/README.en.md)
- 6단계 프롬프트 가이드: [docs/en/prompts.md](https://github.com/Return7-T/hd2d-world-builder/blob/main/docs/en/prompts.md)
- 메인 Skill 정의: [skills/hd2d-world-builder/SKILL.md](https://github.com/Return7-T/hd2d-world-builder/blob/main/skills/hd2d-world-builder/SKILL.md)
