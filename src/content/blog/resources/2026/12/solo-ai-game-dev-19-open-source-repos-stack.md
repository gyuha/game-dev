---
title: "1인 AI 게임 스튜디오를 만드는 오픈소스 저장소 19선: 엔진·아트·테스트·스튜디오 4계층 스택"
description: "X(@theozguratillay)에서 정리한 1인 AI 게임 개발용 무료 GitHub 저장소 19종(원문 표기 20종, 7번 누락)을 GitHub API로 전수 검증하고, 엔진·아트/오디오·플레이/테스트·스튜디오 4개 레이어별 조합 전략을 정리합니다."
pubDate: 2026-12-09
category: resources
tags: ["AI 게임 개발", "오픈소스", "게임 개발 도구", "MCP", "게임 스킬", "게임 프로토타이핑"]
heroImage: "./solo-ai-game-dev-19-open-source-repos-stack-hero.webp"
source: "https://x.com/theozguratillay/status/2130572358456893509"
---

![엔진, 아트와 오디오, 플레이 테스트, 통합 스튜디오 4개 계층의 오픈소스 도구가 하나로 연결된 1인 AI 게임 스튜디오를 표현한 대표 이미지](./solo-ai-game-dev-19-open-source-repos-stack-hero.webp)

혼자서 AI 코딩 에이전트로 게임을 만들려 할 때 가장 먼저 마주하는 장벽은 “도구가 너무 많고 제각각 흩어져 있다”는 점입니다. 엔진 연결용 MCP, Blender 자동화 스킬, 픽셀 이펙트 라이브러리, 로컬 음악 모델, 브라우저 자동 테스트 도구까지 매번 검색해 조합하다 보면 정작 게임 프로토타입을 시작하기도 전에 지치기 쉽습니다.

X(`@theozguratillay`)에 올라온 큐레이션 게시물은 이 생태계를 **엔진 · 아트/음악 · 게임플레이/테스트 · 스튜디오** 4개 계층으로 묶어 “에이전트에게 쥐여 주면 1인 게임 스튜디오가 되는 무료 저장소 목록”으로 정리했습니다. 원문은 20개라고 표기했지만 7번 번호가 비어 있어 실제 나열된 저장소는 **19개**입니다. 이 글에서는 2026년 12월 9일 기준으로 19개 GitHub 저장소의 실존 여부·스타 수·라이선스를 API로 전수 검증하고, 장르별로 필요한 조합만 골라 쓰는 실전 적용 전략을 정리합니다.

<!--more-->

## Sources

- [원본 X 게시물: @theozguratillay의 1인 AI 게임 개발 무료 저장소 큐레이션](https://x.com/theozguratillay/status/2130572358456893509)
- 각 저장소의 스타 수와 SPDX 라이선스는 2026년 12월 9일 GitHub REST API(`api.github.com/repos/*`) 조회 기준으로 검증했습니다.

## 4계층 AI 1인 게임 스튜디오 아키텍처 한눈에 보기

원문이 분류한 4개 계층(KAT 01~04)은 게임 제작의 실제 흐름과 정확히 맞물립니다. 코딩 에이전트가 최상위 **스튜디오·오케스트레이션 계층**의 역할·스킬을 바탕으로 **엔진 계층**과 **아트/음악 계층**을 제어하고, **플레이/테스트 계층**으로 실행 결과를 검증하는 구조입니다.

```mermaid
flowchart TD
    A["4계층 · 통합 스튜디오 & 오케스트레이션<br>(역할 분담 · 스킬 라우터 · 올인원 앱)"] --> B["1계층 · 엔진 & 에디터 연결<br>(Godot · Three.js · Unity MCP · UE Skills)"]
    A --> C["2계층 · 아트 · VFX · 음악 생성<br>(Blender MCP/Skills · pixelfx · ACE-Step 1.5)"]
    C --> B
    B --> D["3계층 · 게임플레이 · 물리 · 자동 테스트<br>(Phaser · Rapier · Playwright · Modder)"]
    D --> E{"플레이 · UI · 성능 검증"}
    E -->|이슈 발견| A
    E -->|통과| F["플레이어블 빌드 · 웹/스토어 배포"]

    classDef studio fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef engine fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef art fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef test fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    classDef check fill:#FDECEF,stroke:#C2416C,color:#4A1728
    class A studio
    class B engine
    class C art
    class D,F test
    class E check
```

## 1계층 · 엔진과 에디터 연결 (5종)

가장 아래 토대가 되는 게임 엔진과, AI 에이전트가 에디터를 직접 조작할 수 있게 이어 주는 브리지·플러그인 저장소입니다.

| 번호 | 프로젝트 | GitHub 스타(검증) | 라이선스 | 핵심 역할 |
| --- | --- | --- | --- | --- |
| 1 | [godotengine/godot](https://github.com/godotengine/godot) | 121.8K | MIT | 무료 2D/3D 엔진. 씬 파일이 평문 텍스트(`.tscn`)라 AI가 직접 읽고 수정하기 유리 |
| 2 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 120.7K | MIT | 웹 3D 표준 라이브러리. 단일 페이지에서 즉시 실행되는 3D 프로토타입 제작 |
| 3 | [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp) | 16.5K | MIT | AI 에이전트와 Unity 에디터를 연결하는 MCP 브리지(씬·C#·테스트·빌드) |
| 4 | [hi-godot/godot-ai](https://github.com/hi-godot/godot-ai) | 4.0K | MIT | Godot 4 에디터에 실시간 연결되는 MCP 서버 및 46개 AI 도구 |
| 5 | [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | 2.1K | MIT | Epic Games 공식 Claude Code 플러그인(블루프린트·머티리얼·파티클) |

이 계층의 핵심 포인트는 **텍스트 친화성**과 **실시간 브리지**입니다. Godot와 Three.js는 코드와 씬 구조가 텍스트 기반이라 에이전트가 파일을 직접 수정하기 쉽고, 바이너리 에디터 의존도가 높은 Unity·Unreal Engine은 공식·커뮤니티 MCP/플러그인으로 그 간극을 메우는 구조입니다.

## 2계층 · 아트·VFX·음악 생성 (4종)

*(참고: 원문 게시물에서는 6번에서 8번으로 번호가 건너뛰어 7번 항목이 비어 있습니다.)*

3D 모델링·애니메이션, 픽셀 이펙트, 로컬 배경음악 생성을 담당하는 에셋 계층입니다.

| 번호 | 프로젝트 | GitHub 스타(검증) | 라이선스 | 핵심 역할 |
| --- | --- | --- | --- | --- |
| 6 | [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | 38.0K | **GPL-3.0** | LLM이 Blender 3D를 직접 제어(씬·머티리얼·조명·내보내기) |
| 8 | [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | 12.0K | MIT | 코드로 작성된 244종 픽셀 아트 VFX(화염·폭발·마법) + Claude Code 스킬 |
| 9 | [ACE-Music/ACE-Step-1.5](https://github.com/ACE-Music/ACE-Step-1.5) | 15.7K | MIT | 4GB 미만 VRAM에서도 동작하는 로컬 음악 생성 모델(게임 BGM·루프) |
| 10 | [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 6.5K | MIT | 블록아웃·리깅·엔진 익스포트까지 다루는 94개 Blender 전문 스킬 |

실무 라이선스 관점에서 한 가지 짚고 넘어가야 할 점은 `mcp-for-blender`가 **GPL-3.0**이라는 사실입니다. 에디터 파이프라인 도구로 Blender를 구동해 에셋을 뽑는 용도라면 게임 런타임 코드에 링크되지 않지만, 플러그인 코드 자체를 수정해 재배포할 경우에는 GPL 조건을 확인해야 합니다. 반면 `pixelfx`와 `ACE-Step-1.5`는 MIT 라이선스이며, 특히 `ACE-Step-1.5`는 4GB 미만 VRAM으로도 로컬에서 게임 루프 BGM을 생성할 수 있어 저사양 환경에서도 활용도가 높습니다.

## 3계층 · 게임플레이·물리·자동 테스트 (5종)

게임의 핵심 루프(2D 프레임워크·물리 엔진)와, AI가 만든 게임을 **스스로 실행해 검증**하는 테스트 계층입니다.

| 번호 | 프로젝트 | GitHub 스타(검증) | 라이선스 | 핵심 역할 |
| --- | --- | --- | --- | --- |
| 11 | [microsoft/playwright](https://github.com/microsoft/playwright) | 102.2K | Apache-2.0 | 에이전트가 실제 브라우저에서 게임을 플레이하며 프리징·깨진 UI 자동 검출 |
| 12 | [phaserjs/phaser](https://github.com/phaserjs/phaser) | 41.0K | MIT | HTML5 2D 웹 게임 프레임워크(물리·애니메이션·입력 제어 내장) |
| 13 | [dimforge/rapier](https://github.com/dimforge/rapier) | 6.3K | Apache-2.0 | Rust 기반 고성능 2D/3D 물리 엔진(Web/WASM·Godot·Bevy 지원) |
| 14 | [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | 3.5K | MIT | Three.js 브라우저 게임을 위한 10개 에이전트 스킬 및 자동 테스트 |
| 15 | [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | 10.1K | MIT | 기존 PC 게임용 모드를 Claude Code로 작성하고 인게임 테스트 |

AI 게임 개발에서 **Playwright**가 3계층 최상단에 놓인 이유는 분명합니다. 웹 기반 프로토타입(Phaser·Three.js)을 만들 때 코딩 에이전트가 Playwright로 실제 캔버스를 열고 입력·충돌·UI 깨짐을 스크린샷과 콘솔 로그로 자가 검증할 수 있기 때문입니다.

## 4계층 · 통합 스튜디오와 에이전트 오케스트레이션 (5종)

개별 도구를 묶어 “1인 게임 스튜디오”처럼 운영하게 해 주는 멀티 에이전트·스킬 라우터·통합 앱 계층입니다.

| 번호 | 프로젝트 | GitHub 스타(검증) | 라이선스 | 핵심 역할 |
| --- | --- | --- | --- | --- |
| 16 | [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 42.7K | MIT | 49개 스튜디오 역할 에이전트 + 75개 워크플로우 스킬로 기획~출시 전 과정 분업 |
| 17 | [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 14.1K | Apache-2.0 | 12개 게임 엔진용 79개 스킬과 자동 라우터 |
| 18 | [htdt/godogen](https://github.com/htdt/godogen) | 7.6K | MIT | Claude Code·Codex·Antigravity용 게임 개발·3D·음성·효과음 통합 스킬 패키지 |
| 19 | [WhiteTowerAI/ohmygame](https://github.com/WhiteTowerAI/ohmygame) | 5.9K | Apache-2.0 | 기획·아트·3D·오디오·코드·테스트·웹 퍼블리시를 단일 앱에서 처리 |
| 20 | [ZSeven-W/dsh-game-studio](https://github.com/ZSeven-W/dsh-game-studio) | 1.2K | MIT | 한 문장으로 템플릿 기반 미니게임을 생성하고 웹으로 내보내는 스튜디오 |

## 19개를 다 깔지 않는 실전 조합 전략

원문 작성자 역시 마지막 메모에서 가장 중요한 실무 원칙을 강조합니다. **“먼저 만들 게임의 장르를 정하고, 아이디어를 AI와 공유한 뒤, 그 게임에 실제로 필요한 스킬만 내려받게 하라”**는 것입니다. 19개 저장소를 한꺼번에 에이전트에 연결하면 컨텍스트 창만 낭비되고 도구 선택 충돌이 발생합니다.

목표 장르에 따라 아래처럼 최소 조합(3~4개)으로 시작하는 편이 훨씬 빠르고 안정적입니다.

```mermaid
flowchart TD
    A["목표 게임 장르 확정"] --> B{"배포 플랫폼과 차원"}
    B -->|2D 웹 게임| C["Phaser + pixelfx +<br>Playwright + ACE-Step 1.5"]
    B -->|3D 웹 게임| D["Three.js + Rapier +<br>threejs-game-skills + Playwright"]
    B -->|Godot 인디 게임| E["Godot + godot-ai +<br>Blender MCP/Skills + ACE-Step 1.5"]
    B -->|Unity / Unreal 3D| F["Unity MCP 또는 UE Skills +<br>Blender MCP/Skills +<br>awesome-gamedev-agent-skills"]
    B -->|빠른 원샷 실험| G["OhMyGame 또는<br>DSH Game Studio"]

    classDef start fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef branch fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef stack fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A start
    class B branch
    class C,D,E,F,G stack
```

## 핵심 요약

- **전수 검증 결과**: X 게시물(`@theozguratillay`)은 20개라고 표기했지만 7번이 비어 있어 실제 나열된 GitHub 저장소는 **19개**이며, 2026년 12월 9일 기준 모두 정상 공개되어 있음을 확인했습니다.
- **4계층 구조**: 엔진/에디터(Godot·Three.js·Unity MCP·godot-ai·UE Skills), 아트/음악(Blender MCP·pixelfx·ACE-Step 1.5·blender-skills), 플레이/테스트(Playwright·Phaser·Rapier·threejs-game-skills·universal-modder), 통합 스튜디오(Claude-Code-Game-Studios·awesome-gamedev-agent-skills·godogen·ohmygame·dsh-game-studio)로 나뉩니다.
- **라이선스 확인**: 18개 저장소가 MIT 또는 Apache-2.0이며, `ahujasid/mcp-for-blender`만 **GPL-3.0**입니다(에디터 도구로만 사용 시 런타임 링크 없음).
- **도입 원칙**: 19개를 한 번에 설치하지 말고, 장르와 타깃 플랫폼을 먼저 정한 뒤 에이전트에게 필요한 3~4개 도구만 선별 연동해야 컨텍스트 효율과 안정성을 지킬 수 있습니다.

## 결론

2026년 말 기준 AI 1인 게임 개발 생태계는 개별 모델 실험 단계를 넘어, **엔진 브리지(MCP) · 코드 기반 에셋(pixelfx/Blender) · 로컬 오디오(ACE-Step 1.5) · 자동 플레이테스트(Playwright) · 역할 오케스트레이션**이 모두 오픈소스로 연결되는 단계에 도달했습니다. 이 목록을 전부 설치해야 할 체크리스트로 보기보다, 지금 만들려는 게임의 병목(예: 씬 제어, 3D 리깅, 자동 테스트, BGM)을 해결할 부품 카탈로그로 활용하면 가장 빠르게 나만의 1인 스튜디오 파이프라인을 구축할 수 있습니다.
