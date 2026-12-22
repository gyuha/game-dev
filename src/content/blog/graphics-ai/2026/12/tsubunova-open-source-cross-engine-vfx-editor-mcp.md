---
title: "TsubuNova: MCP로 제어하고 언리얼·유니티·고도로 내보내는 오픈소스 3D VFX 에디터"
description: "일본 개발자 HarukiExplorer가 MIT 라이선스로 공개한 오프라인 브라우저 기반 3D VFX 에디터 TsubuNova v4.0.0의 핵심 기능, 20종 MCP 도구 연동, UE·Unity·Godot 내보내기 구조, 그리고 Niagara·VFX Graph와의 현실적인 역할 분담(70/30)을 정리합니다."
pubDate: 2026-12-19
category: graphics-ai
tags: ["VFX", "AI 게임 개발", "MCP", "오픈소스", "Unreal Engine", "Unity", "Godot"]
heroImage: './tsubunova-open-source-cross-engine-vfx-editor-mcp-hero.webp'
source: 'https://x.com/BeyondTheBoxCN/status/2133759161036914880'
---

![어두운 3D 뷰포트 무대 위에 떠오른 시안·보라·금빛 에너지 리본, 발광 해파리, 얼음 결정 번개, 불꽃 충격파와 네온 나비 파티클 이펙트](./tsubunova-open-source-cross-engine-vfx-editor-mcp-hero.webp)

인디·1인 게임 개발자가 전투 타격감이나 스킬 연출을 넣으려다 가장 먼저 막히는 구간 중 하나가 **VFX(시각 효과)**입니다. Unreal Engine Niagara나 Unity VFX Graph는 표현력이 막강하지만, 간단한 폭발 링이나 마법진 하나를 만들 때도 수많은 모듈과 수식 노드를 뒤져야 합니다.

일본 개발자 [@HarukiExplorer](https://x.com/HarukiExplorer/status/2133236531192315952)가 공개한 [**TsubuNova**](https://github.com/HarukiExplorer/tsubunova)는 이 진입 장벽을 정면으로 낮추는 **오픈소스 오프라인 3D VFX 에디터**입니다. 브라우저(WebGL 2)에서 AI·API 키·게임 엔진·블렌더 없이도 파츠를 조합해 이펙트를 만들고, 필요할 때 **MCP(Model Context Protocol)**로 Codex나 Claude에 연결해 대화형으로 수정·비교·내보내기까지 할 수 있습니다.

> **출처 안내**: 이 글은 [@BeyondTheBoxCN의 X 소개 글](https://x.com/BeyondTheBoxCN/status/2133759161036914880)과 원작자 [@HarukiExplorer의 발표 글](https://x.com/HarukiExplorer/status/2133236531192315952)을 계기로, 2026년 12월 19일 기준 공식 GitHub 저장소 [`HarukiExplorer/tsubunova`](https://github.com/HarukiExplorer/tsubunova)(`v4.0.0`, ★82, Forks 8, MIT)의 `README.md`, `package.json`, `mcp/README.md`, `mcp/server.mjs`를 직접 확인해 정리했습니다. Niagara·VFX Graph와의 70/30 분담 관점은 `@BeyondTheBoxCN`의 실무 평가를 바탕으로 소개하며, 기능 수치와 내보내기 방식은 공식 문서를 기준으로 구분했습니다.

## 한눈에 보는 TsubuNova (`v4.0.0`)

- **실행 환경**: 로컬 브라우저(WebGL 2) 오프라인 실행, Windows x64 포터블 ZIP 및 macOS/Linux(`Node.js >= 22.15`) 지원
- **라이선스 / 언어**: **MIT** / JavaScript (UI 및 파츠 검색 4개 언어 지원: 영어, 일본어, 중국어 간체, **한국어**)
- **의존성**: 런타임 외부 의존성 없음(`devDependencies`에 `@modelcontextprotocol/*` 2.5.0과 `esbuild` 0.28.2만 포함)
- **내장 라이브러리**: 22개 카테고리 **240개 파츠**, **72개 조합(Combinations)** 프리셋
- **프로젝트 한도**: 프로젝트당 최대 **24개 레이어**, **8,192개 파티클**, JSON 크기 **64 KiB** (WebGL 2 인스턴싱 자동 적용)
- **외부 리소스**: 정적 OBJ/GLB 모델(최대 4 MiB, 2,048 정점, 3,072 삼각형), PNG/WebP/단순 SVG(65×65 그리드 변환, 최대 3장)
- **웹 데모**: 설치 없이 [공식 브라우저 데모](https://tsubunova-demo.h72067341.workers.dev/#weave)에서 바로 오빗·편집 후 JSON 또는 **Editable PNG** 저장 가능

---

## 주요 기능과 v4.0.0의 핵심 변화

TsubuNova는 단순한 파티클 생성기가 아니라, **시각 효과 제작 → 사운드 믹싱 → 품질·성능 점검 → 엔진 실시간 미리보기**까지 한 화면에 묶어 두었습니다.

### 1. Graph 트리거 체이닝과 Live Link (`v4.0.0` 신규)

- **Graph(이펙트 그래프)**: 레이어 간 부모-자식 트리거를 연결해(레이어당 부모 최대 1개) 섬광 타이밍을 옮기면 뒤따르는 번개나 스파크가 자동으로 따라 움직입니다.
- **Live Link**: 다운로드판 에디터에서 게임 프로젝트의 `TsubuNova.tnlive` 파일을 연결하면, **게임 씬이 Play Mode로 실행 중인 상태에서** 색상·모션·타이밍 편집 결과를 실시간으로 미리 볼 수 있습니다(데스크톱 Chrome/Edge 필요).

### 2. 노드 셰이더, 5종 재질, 연기 라이팅, 투사체(Cast)

- **코드 없는 노드 셰이더**: `Pulse` 같은 패턴을 불러와 파라미터를 조절하면 셰이더 코드와 노드로 동시에 유지됩니다.
- **5종 재질**: `Metal`, `Glass`, `Lava`, `Ice`, `Liquid` (유리·액체는 스타일라이즈드 셰이더, 셸과 불투명 바위 모두 지원).
- **연기 라이팅**: 볼류메트릭 연기에 `Moonlit smoke`, `Amber smoke` 등 조명 프리셋과 부드러운 그림자를 적용해 비교할 수 있습니다.
- **투사체(Cast)**: `Ember shot`, `Frost lance`, `Storm bolt`를 발사해 궤적·지연·착탄 시점을 조정하고, 현재 편집 중인 VFX를 착탄 이펙트로 바로 연결할 수 있습니다.

### 3. 사운드(SE) 믹서와 Editable PNG 공유

- **내장 사운드 믹서**: 최대 8개 테이크를 영상과 대조하며 EQ/컴프레서(`Impact`, `Flat`), 룸 센드, 레이어 솔로, `Sync hit to layer` 트림을 거쳐 **48 kHz WAV**로 내보냅니다. 별도 설정 시 오프라인 **Stable Audio 3 Small SFX** 또는 API 키 기반 **ElevenLabs SFX v3**(0.5~30초) 생성도 지원합니다.
- **Editable PNG**: 이펙트 PNG 파일 자체에 숨겨진 레이어, 셰이더 코드, 카메라 각도를 포함한 전체 프로젝트가 내장됩니다. 리사이즈 없이 원본 파일 그대로 공유해 에디터에 드래그하면 즉시 다시 편집할 수 있습니다.
- **품질·성능 검사**: 6개 시점·6개 각도 동시 비교, 오버랩(Overdraw) 맵, **Mobile → Create lighter version** 경량화, **9개 변형(Variations) 동시 비교**, 심지어 CLI로 **266방향 카메라 스윕 CSV** 검증까지 제공합니다.

---

## 엔진별 내보내기 구조: "네이티브 그래프"가 아닌 전용 런타임

실무에서 도입 전에 반드시 확인해야 할 점은 TsubuNova가 **Unreal Niagara 그래프나 Unity VFX Graph 에셋으로 직접 변환해 주는 것이 아니라, 각 엔진용 전용 런타임 컴포넌트·셰이더 패키지를 내보낸다**는 사실입니다.

| 대상 | 내보내기 산출물 | 비고 |
|---|---|---|
| **Unreal Engine 5.8** | C++ 플러그인 + 머티리얼 인스톨러 | 전용 런타임 구조 (`unreal/INSTALL.txt`) |
| **Unity 6** | C# 컴포넌트 + 셰이더 | Built-in, URP, HDRP 중 파이프라인별 ZIP 1종 |
| **Godot 4.8 .NET** | 재사용 가능한 3D 씬, Spatial 셰이더, 오빗 프리뷰 | `.NET 10 SDK` 필요 |
| **Flipbook** | 고정 시점 RGBA PNG 아틀라스 + JSON 프레임 타이밍 | 2×2 에지 스무딩, 2× 모션 블러 옵션 지원 |

```mermaid
flowchart TD
    A["TsubuNova 로컬 에디터<br>(240 파츠 · 72 조합 · 노드 셰이더 · SE)"] --> B["Unreal Engine 5.8<br>C++ 플러그인 + 머티리얼"]
    A --> C["Unity 6<br>C# 컴포넌트 + 셰이더<br>(Built-in / URP / HDRP)"]
    A --> D["Godot 4.8 .NET<br>3D 씬 + Spatial 셰이더"]
    A --> E["PNG Flipbook / MP4·WebM<br>2D 게임·UI용 RGBA 아틀라스 + JSON"]

    classDef core fill:#e0e7ff,stroke:#6366f1,color:#111827
    classDef engine fill:#dcfce7,stroke:#22c55e,color:#111827
    classDef sheet fill:#fef3c7,stroke:#f59e0b,color:#111827

    class A core
    class B,C,D engine
    class E sheet
```

내보낸 이펙트는 게임 코드에서 `SetTargetLocation(worldPoint)`, `SetRadius(1.5f)`, `Play()` 같은 API로 하나의 이펙트를 여러 타깃에 재사용할 수 있으며, **모든 ZIP에 원본 프로젝트 파일이 함께 포함**되어 수정 후 재내보내기가 간편합니다.

---

## MCP 연동: 브라우저·API 키 없이 Codex·Claude로 VFX 제어

TsubuNova의 MCP 서버(`mcp/server.mjs`)는 `stdio` 방식으로 동작하며 **브라우저나 게임 엔진, 별도 생성 API 키 없이** 클라이언트가 사용 중인 모델(Codex, Claude Code, Claude Desktop 등)이 직접 이펙트를 설계·렌더링·비교·내보내기하도록 연결합니다.

```mermaid
flowchart TD
    A["사용자 (Codex / Claude)"] -->|"자연어 지시<br>'색을 더 차갑게, 폭발을 날카롭게'"| B["LLM 에이전트<br>(MCP 클라이언트)"]
    B -->|"stdio MCP 호출<br>(tsubunova_* 20종)"| C["TsubuNova MCP 서버<br>(mcp/server.mjs)"]
    C --> D["헤드리스 렌더링·품질 검사<br>리비전 저장 및 엔진 ZIP 내보내기"]
    D -->|"다각도 프리뷰 이미지<br>및 fx-... 리비전 ID 반환"| B

    classDef user fill:#fef3c7,stroke:#f59e0b,color:#111827
    classDef ai fill:#f3e8ff,stroke:#a855f7,color:#111827
    classDef mcp fill:#dbeafe,stroke:#3b82f6,color:#111827
    classDef out fill:#dcfce7,stroke:#22c55e,color:#111827

    class A user
    class B ai
    class C mcp
    class D out
```

### `mcp/server.mjs`에 포함된 MCP 도구 20종

- **조회·탐색 (3)**: `tsubunova_list`, `tsubunova_get`, `tsubunova_list_parts`
- **생성·편집 (5)**: `tsubunova_create`, `tsubunova_compose`, `tsubunova_edit`, `tsubunova_material`, `tsubunova_cast`
- **변형·품질 검증 (4)**: `tsubunova_variations`, `tsubunova_apply_variation`, `tsubunova_compare`, `tsubunova_analyze_quality`
- **프리뷰·렌더 (3)**: `tsubunova_preview`, `tsubunova_preview_multiview`, `tsubunova_render_sequence`
- **내보내기 (5)**: `tsubunova_export_ue`, `tsubunova_export_unity`, `tsubunova_export_godot`, `tsubunova_export_flipbook`, `tsubunova_export_sound`

에디터에서 **MCP → Share current project**를 누르면 `fx-…` ID가 생성되어 대화창에 넘길 수 있고, 반대로 에이전트가 만든 리비전은 **MCP → Refresh list**로 에디터에 바로 불러올 수 있습니다.

### 빠른 설치 및 MCP 등록 (macOS / Linux 기준)

로컬 에디터 실행:

```bash
# Node.js 22.15 이상 필요
git clone https://github.com/HarukiExplorer/tsubunova.git
cd tsubunova
node server.mjs
# 브라우저에서 http://127.0.0.1:4317/ 열기
```

Codex / Claude Code에 MCP 등록(프로젝트 루트에서 실행):

```bash
# Codex
codex mcp add tsubunova -- "$(command -v node)" "$PWD/mcp/server.mjs"

# Claude Code
claude mcp add --transport stdio --scope user tsubunova -- "$(command -v node)" "$PWD/mcp/server.mjs"
```

---

## 현실적인 도입 판단: Niagara·VFX Graph와의 70/30 분담

`@BeyondTheBoxCN`이 짚은 핵심 질문은 **"TsubuNova가 UE Niagara나 Unity VFX Graph를 완전히 대체할 수 있는가?"**입니다. 공식 문서의 제약 사항과 맞대어 보면 답이 분명합니다.

```mermaid
flowchart TD
    A["게임 VFX 작업 전체"] --> B["일상 표준 이펙트 (약 70%)<br>폭발 링 · 마법진 · 베기 스파크<br>아이템 반짝임 · 얼음/번개 · UI 플립북"]
    A --> C["엔진 심층 결합 이펙트 (약 30%)<br>지면 뎁스 버퍼 실시간 충돌·반사<br>캐릭터 본(Bone) 추적 화염<br>씬 바람장·플레이어 스탯 실시간 연동"]
    B --> D["TsubuNova + MCP로<br>빠르게 양산·변형·내보내기"]
    C --> E["네이티브 UE Niagara /<br>Unity VFX Graph에서 정밀 제작"]

    classDef root fill:#e0e7ff,stroke:#6366f1,color:#111827
    classDef fast fill:#dcfce7,stroke:#22c55e,color:#111827
    classDef deep fill:#fee2e2,stroke:#ef4444,color:#111827

    class A root
    class B,D fast
    class C,E deep
```

- **TsubuNova의 공식 물리 제약**: 바닥·구체·경사로 또는 레이어당 정적 OBJ/GLB 양면 메시 1개(프로젝트당 충돌 삼각형 최대 `4,096`개)를 함께 내보낼 수 있지만, 공식 `README.md`는 **"게임 씬 지오메트리와 독립적으로 동작하며 실제 충돌은 게임이 처리해야 한다"**고 명시합니다.
- **권장 파이프라인**:
  1. **70% 표준 VFX**: 프로토타이핑, 스킬 기본기, 폭발·마법진·베기·아이템 광채, 2D/UI용 플립북은 TsubuNova의 240개 파츠·72개 조합과 MCP 다각도 프리뷰로 빠르게 양산합니다.
  2. **30% 핵심 시그니처 VFX**: 씬 뎁스 버퍼 충돌, 스켈레탈 메시 본 추적, 글로벌 바람장, 런타임 물리·스탯과 강하게 얽히는 궁극기나 환경 효과는 네이티브 Niagara / VFX Graph에서 직접 다듬습니다.

---

## 요약: 언제 써 보면 좋을까?

1. **VFX 전담 아티스트가 없는 1인·소규모 팀**: 별도 설치나 API 키 없이 브라우저 데모로 바로 감을 잡고, 312개 편집 가능 프로젝트 ZIP이나 72개 64프레임 PNG 시트만 내려받아도 즉시 전력화가 가능합니다.
2. **에이전트 기반 개발 워크플로우를 쓰는 팀**: 20종의 `tsubunova_*` MCP 도구 덕분에 "더 차갑게, 9개 변형 비교 후 Unity URP로 내보내 줘" 같은 반복 조정을 자동화할 수 있습니다.
3. **도입 전 체크포인트**: 프로젝트의 대상 엔진 버전(UE 5.8, Unity 6, Godot 4.8 .NET)과 전용 런타임 플러그인 구조가 기존 렌더링·최적화 파이프라인에 맞는지 먼저 작은 스킬 이펙트 1종으로 테스트해 보는 것을 권장합니다.
