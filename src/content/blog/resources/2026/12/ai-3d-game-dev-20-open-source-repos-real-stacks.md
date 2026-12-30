---
title: 'AI 3D 게임 개발 오픈소스 20선: Claude Code에 20개를 다 넣지 말고 3개부터 조합하는 법'
description: 'X(@wtf4uk)에서 화제가 된 AI 3D 게임 개발용 GitHub 저장소 20종(합계 61만+ 스타)을 2026년 12월 30일 GitHub API로 전수 검증하고, 언어·엔진 호환성에 맞춘 3가지 실전 3D 스택 조합과 과장된 기대치를 걸러내는 기준을 정리합니다.'
pubDate: 2026-12-30
category: resources
tags: ["AI 게임 개발", "오픈소스", "3D 게임", "Godot", "Three.js", "Blender", "MCP"]
heroImage: './ai-3d-game-dev-20-open-source-repos-real-stacks-hero.webp'
source: 'https://x.com/wtf4uk/status/2136137168728834535'
---

![엔진, 물리, 길찾기 AI, 3D 에셋 생성, 멀티플레이, 공간 오디오 모듈이 하나의 3D 게임 월드로 연결되는 모습을 표현한 대표 이미지](./ai-3d-game-dev-20-open-source-repos-real-stacks-hero.webp)

AI 코딩 에이전트(Claude Code 등)로 3D 게임을 만들 때 흔히 빠지는 함정은 **빈 폴더에서 순수 프롬프트만으로 물리·카메라·에셋·오디오를 처음부터 짜게 시키는 것**입니다. 최근 X(`@wtf4uk`)에서 공유된 [AI 3D 게임 개발 오픈소스 20선 게시물](https://x.com/wtf4uk/status/2136137168728834535)은 이 문제를 지적하며 3D 엔진, 물리, 길찾기 AI, 3D 에셋 생성, 멀티플레이어, 후처리·오디오 분야의 대표 GitHub 저장소 20종을 정리했습니다.

다만 원문은 SNS 특성상 "이 글을 Claude Code에 붙여넣고 알아서 설치하게 하라"는 식으로 과장된 표현이 섞여 있습니다. 실제 목록에는 **C++, Rust, Go, TypeScript, Python 프로젝트가 혼재**되어 있어 무작정 한 프로젝트에 섞어 설치하면 빌드조차 되지 않습니다. 원문 말미에서도 **"20개가 아니라 3개(`Godot`, `Three.js`, `mcp-for-blender`)부터 시작하라"**고 강조하듯, 이 글에서는 **2026년 12월 30일 GitHub API로 전수 검증한 20개 저장소 목록**과 함께 **실제로 서로 호환되는 3가지 3D 스택 조합**을 정리합니다.

---

## 1. 20개를 섞지 말고, 언어·런타임이 맞는 3개 트랙 중 하나를 고르자

20개 저장소는 모두 쓸모 있는 검증된 프로젝트지만, **런타임 생태계가 서로 다릅니다.** 프로젝트 시작 시 목표 플랫폼(웹 vs 데스크톱/모바일 vs 고성능 ECS)에 맞춰 아래 3가지 트랙 중 하나를 고르고, 3D 에셋 파이프라인(`Blender` + `mcp-for-blender` + 필요 시 `TRELLIS`/`Hunyuan3D-2`)을 공통으로 붙이는 것이 정석입니다.

```mermaid
flowchart TD
    ART["공통 3D 에셋 파이프라인<br>Blender · mcp-for-blender<br>glTF-Sample-Assets · TRELLIS / Hunyuan3D-2"] --> W["트랙 A · 웹 3D (TypeScript / WebGL·WebGPU)<br>Three.js (+ R3F/drei) 또는 Babylon.js / PlayCanvas<br>+ Rapier(WASM) + postprocessing + howler.js + Colyseus"]
    ART --> G["트랙 B · 데스크톱·모바일 인디 3D<br>Godot Engine + JoltPhysics (내장/확장)<br>+ Nakama 멀티플레이 백엔드"]
    ART --> R["트랙 C · 대규모 3D 시뮬레이션 (Rust ECS)<br>Bevy + Rapier + Recast Navigation"]

    classDef art fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef web fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef godot fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;
    classDef rust fill:#fff3e0,stroke:#ef6c00,color:#1f1300;

    class ART art;
    class W web;
    class G godot;
    class R rust;
```

---

## 2. GitHub API 전수 검증: AI 3D 게임 개발 오픈소스 20선

아래 스타 수, 주 언어, SPDX 라이선스는 **2026년 12월 30일 `api.github.com/repos/*` 조회 기준**입니다(20개 합산 61.4만+ 스타).

### 1) 3D 엔진 & 월드 (5종)

| 번호 | 저장소 | 스타 | 언어 | 라이선스 | 핵심 역할 |
| --- | --- | --- | --- | --- | --- |
| 1 | [godotengine/godot](https://github.com/godotengine/godot) | 123.2K | C++ | MIT | 씬·물리·애니메이션·배포까지 일괄 처리하는 오픈소스 3D/2D 엔진 |
| 2 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | 123.4K | JavaScript | MIT | 브라우저 WebGL/WebGPU 3D 표준 라이브러리(AI 코드 생성 호환성 최상) |
| 3 | [bevyengine/bevy](https://github.com/bevyengine/bevy) | 51.0K | Rust | Apache-2.0 | 데이터 지향 Rust ECS 3D 엔진, 대규모 엔티티·전투 시뮬레이션에 강점 |
| 4 | [BabylonJS/Babylon.js](https://github.com/BabylonJS/Babylon.js) | 26.9K | TypeScript | Apache-2.0 | PBR·물리·WebGPU를 기본 내장한 풀스택 웹 3D 엔진 |
| 5 | [playcanvas/engine](https://github.com/playcanvas/engine) | 17.6K | JavaScript | MIT | 경량 WebGL/WebGPU 3D 런타임, 모바일 웹·인스턴트 게임 최적화 |

### 2) 물리 · 길찾기 AI · 씬 그래프 (5종)

| 번호 | 저장소 | 스타 | 언어 | 라이선스 | 핵심 역할 |
| --- | --- | --- | --- | --- | --- |
| 6 | [jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics) | 13.9K | C++ | MIT | 멀티코어 강체·차량 서스펜션·충돌 물리 엔진(Godot 4.x 통합 가능) |
| 7 | [dimforge/rapier](https://github.com/dimforge/rapier) | 6.6K | Rust | Apache-2.0 | 결정론적 2D/3D 물리 엔진(Rust 네이티브 및 웹용 WASM 바인딩 지원) |
| 8 | [recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation) | 9.1K | C++ | Zlib | 업계 표준 3D NavMesh 생성 및 군중 스티어링(Crowd AI) 라이브러리 |
| 9 | [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) | 34.8K | TypeScript | MIT | Three.js 3D 씬을 선언적 React 컴포넌트 트리로 구성 |
| 10 | [pmndrs/drei](https://github.com/pmndrs/drei) | 10.4K | JavaScript | MIT | R3F용 카메라 리그·하늘·반사·컨트롤 헬퍼 모음 |

### 3) 3D 에셋 · Blender 자동화 · 레퍼런스 (5종)

| 번호 | 저장소 | 스타 | 언어 | 라이선스 | 핵심 역할 |
| --- | --- | --- | --- | --- | --- |
| 11 | [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | 42.4K | Python | GPL-3.0 | AI 에이전트가 Blender를 직접 제어해 모델링·조명·GLB 내보내기 수행 |
| 12 | [Tencent-Hunyuan/Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) | 16.2K | Python | 커스텀 | 텍스트·단일 이미지에서 텍스처가 입혀진 3D 메시 생성 |
| 13 | [microsoft/TRELLIS](https://github.com/microsoft/TRELLIS) | 14.8K | Python | MIT | 구조화된 3D 에셋(메시·3D Gaussian) 생성 모델 |
| 14 | [blender/blender](https://github.com/blender/blender) | 24.6K | C++ | GPL | 오픈소스 3D 제작 스위트(모델링·리깅·베이킹·GLB 파이프라인의 중심) |
| 15 | [KhronosGroup/glTF-Sample-Assets](https://github.com/KhronosGroup/glTF-Sample-Assets) | 1.2K | TypeScript | 개별 자산별 | PBR 셰이더·라이팅 검증용 Khronos 공식 glTF 레퍼런스 모델 모음 |

### 4) 멀티플레이 · 후처리 · 오디오 · 2D 프로토타이핑 (5종)

| 번호 | 저장소 | 스타 | 언어 | 라이선스 | 핵심 역할 |
| --- | --- | --- | --- | --- | --- |
| 16 | [heroiclabs/nakama](https://github.com/heroiclabs/nakama) | 14.0K | Go | Apache-2.0 | 로비·리더보드·실시간 동기화·인증까지 지원하는 분산 게임 서버 |
| 17 | [colyseus/colyseus](https://github.com/colyseus/colyseus) | 7.7K | TypeScript | MIT | 웹·3D 아레나 게임에 바로 붙이는 경량 TypeScript 멀티플레이 서버 |
| 18 | [pmndrs/postprocessing](https://github.com/pmndrs/postprocessing) | 3.2K | JavaScript | Zlib | Three.js용 Bloom, Motion Blur, SSAO, 톤매핑 후처리 파이프라인 |
| 19 | [goldfire/howler.js](https://github.com/goldfire/howler.js) | 25.5K | JavaScript | MIT | 브라우저용 3D 공간 오디오·배경음·효과음 재생 엔진 |
| 20 | [phaserjs/phaser](https://github.com/phaserjs/phaser) | 41.2K | JavaScript | MIT | 빠른 2D HTML5 프로토타입·아케이드 루프·HUD 실험용 프레임워크 |

---

## 3. 실무 도입 전 반드시 걸러내야 할 3가지 포인트

1. **라이선스 경계 확인**: `Godot`, `Three.js`, `JoltPhysics`, `TRELLIS`, `Colyseus`, `howler.js` 등은 상용 친화적인 MIT/Apache-2.0/Zlib 라이선스입니다. 반면 `Blender`와 `mcp-for-blender`는 GPL 계열이므로 게임 런타임 코드에 링크하는 것이 아니라 **외부 제작 도구(에셋 내보내기 파이프라인)**로만 분리해 써야 하며, `Hunyuan3D-2`는 텐센트 커스텀 커뮤니티 라이선스(상용·지역 조건 포함)를 별도로 확인해야 합니다.
2. **목록 내 2D 프레임워크(`Phaser`)의 위치**: 20번 `Phaser`는 훌륭한 프레임워크지만 3D 엔진이 아니라 **2D HTML5 프레임워크**입니다. 3D 게임에 굳이 붙이기보다 2D 미니게임이나 빠른 게임 루프 검증용으로 구분해 두는 편이 맞습니다.
3. **에이전트에게는 '전체 목록'이 아니라 '선택된 스택 명세'를 전달하라**: 20개 URL을 통째로 던져 주면 AI 코딩 에이전트가 프로젝트에 불필요한 패키지를 깔거나 호환되지 않는 물리 엔진을 섞어 넣기 쉽습니다. `CLAUDE.md`나 프로젝트 스펙 문서에 **"렌더러: Three.js + postprocessing / 물리: Rapier WASM / 오디오: howler.js / 에셋: Blender MCP → GLB"**처럼 사용할 3~5개 조합을 못 박아 두는 편이 훨씬 안정적입니다.

---

## 마무리

AI 코딩 에이전트로 3D 게임을 만들 때 품질을 가르는 것은 모델 이름보다 **검증된 런타임과 에셋 파이프라인을 얼마나 깔끔하게 좁혀서 연결했는가**입니다. 브라우저에서 가장 빠르게 3D 프로토타입을 띄우고 싶다면 **`Three.js` + `mcp-for-blender` + `Rapier(WASM)`** 3종으로, 배포형 인디 3D 게임을 노린다면 **`Godot` + `JoltPhysics` + `mcp-for-blender`** 3종으로 먼저 시작해 보시길 권합니다.

### 참고 자료
- 원문 X 게시물: [@wtf4uk — AI 3D 게임 개발용 GitHub 저장소 20선](https://x.com/wtf4uk/status/2136137168728834535)
- 함께 보면 좋은 글: [1인 AI 게임 스튜디오를 만드는 오픈소스 저장소 19선: 엔진·아트·테스트·스튜디오 4계층 스택](/blog/resources/2026/12/solo-ai-game-dev-19-open-source-repos-stack/)
