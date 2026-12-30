---
title: 'OpenGame Game Character Database: 리깅·애니메이션 완료 3D 캐릭터 2,375종을 MCP로 바로 불러오는 무료 라이브러리'
description: 'OpenGame이 무료 상용 라이선스로 공개한 2,375종 3D 게임 캐릭터·168종 애니메이션 라이브러리(GCD)의 원격 HTTP MCP 연동법(Claude Code·Gemini CLI·Cursor·Codex), 엔진별 포맷 선택 기준, Mixamo 본 규격과 재배포 금지 라이선스 주의사항을 정리합니다.'
pubDate: 2026-12-31
category: resources
tags: ["3D 에셋", "MCP", "AI 게임 개발", "캐릭터 애니메이션", "오픈소스", "Three.js", "Unity"]
heroImage: './opengame-gcd-2375-free-3d-characters-mcp-guide-hero.webp'
source: 'https://x.com/Jackmudr/status/2137673949639225809'
---

![단순한 회색 캡슐 프로토타입에서 리깅과 애니메이션이 완료된 기사·메카·마법사·몬스터 3D 게임 캐릭터로 변모하는 모습을 표현한 대표 이미지](./opengame-gcd-2375-free-3d-characters-mcp-guide-hero.webp)

Claude Code나 Codex 같은 AI 코딩 에이전트로 3D 게임 프로토타입을 만들 때 가장 먼저 부딪히는 벽은 **캐릭터 에셋**입니다. 로직과 카메라는 빠르게 만들어도 막상 화면에는 원기둥이나 캡슐 도형이 뛰어다니기 일쑤고, 외부 사이트에서 모델을 내려받아도 리깅 축이 어긋나거나 애니메이션 클립이 없어 통합에 반나절을 쓰게 됩니다.

X(`@Jackmudr`)의 소개로 화제가 된 **[OpenGame Game Character Database(GCD)](https://opengame.io/gcd)**([GitHub 저장소](https://github.com/opengamehq/game-character-database))는 이 병목을 정면으로 없애 주는 무료 3D 캐릭터 라이브러리입니다. **2,375종의 오리지널 3D 캐릭터와 168종의 애니메이션**을 모두 **키 1.8m, `+Z` 정면, Mixamo 휴머노이드 본 규격**으로 통일해 제공하며, 무엇보다 **회원가입이나 API 키 없이 붙는 원격 HTTP MCP 서버(`https://characters.opengame.io/mcp`)**를 기본 지원합니다.

---

## 1. AI 코딩 에이전트가 캐릭터를 직접 검색·적용하는 흐름

기존에는 개발자가 브라우저에서 에셋을 찾고 압축을 푼 뒤 경로를 알려 줘야 했지만, GCD의 원격 MCP를 연결하면 에이전트가 게임 장르와 역할에 맞는 캐릭터와 애니메이션을 직접 조회해 코드에 연결합니다.

```mermaid
flowchart TD
    P["개발자 프롬프트<br>'판타지 액션 RPG용 기사 캐릭터와<br>달리기·공격 애니메이션 붙여 줘'"] --> MCP["원격 HTTP MCP 서버<br>https://characters.opengame.io/mcp<br>(가입·API 키 불필요)"]
    MCP --> T1["search_characters / list_types<br>스타일·장르·역할·체형 필터 검색"]
    T1 --> T2["get_character / list_animations<br>GLB · 애니메이션 통합 GLB · FBX · small 조회"]
    T2 --> ENG["엔진별 포맷 분기 적용<br>Three.js·Godot·Blender → model_with_animations(GLB)<br>Unity·Unreal → fbx zip"]

    classDef user fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef mcp fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef tool fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef eng fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class P user;
    class MCP mcp;
    class T1,T2 tool;
    class ENG eng;
```

### 에이전트별 원격 MCP 등록 명령

| 에이전트 | 등록 방법 |
| --- | --- |
| **Claude Code** | `claude mcp add --transport http opengame-game-character-database https://characters.opengame.io/mcp` |
| **Gemini CLI** | `gemini mcp add --transport http opengame-game-character-database https://characters.opengame.io/mcp` |
| **Cursor** | `.cursor/mcp.json`에 `"url": "https://characters.opengame.io/mcp"` 추가 |
| **Codex** | `~/.codex/config.toml`에 `[mcp_servers.opengame-game-character-database]` 및 `url` 추가 |
| **VS Code** | `.vscode/mcp.json`에 `"type": "http", "url": "https://characters.opengame.io/mcp"` 추가 |

MCP가 제공하는 6개 도구는 `search_characters`, `get_character`, `list_animations`, `get_animation`, `list_types`, `get_my_library`입니다. 에이전트 없이 터미널 CLI나 오픈 REST API로도 똑같이 받을 수 있습니다.

```sh
# CLI 검색 및 다운로드
npx @opengamehq/cli characters search knight --style anime
npx @opengamehq/cli characters get istra-flint-of-observatory --animated --out ./hero
npx @opengamehq/cli characters get istra-flint-of-observatory --fbx --animation standard_run --out ./unity

# 키 없는 읽기 전용 REST API
curl "https://characters.opengame.io/v1/characters?q=knight&style=anime&limit=12"
```

---

## 2. 2,375종 캐릭터 분류 체계와 엔진별 포맷 선택 기준

모든 캐릭터는 **키 1.8m, 바닥 접지, `+Z` 정면, Mixamo 본 네이밍**으로 표준화되어 있어 엔진 임포트 시 스케일이나 축을 매번 다시 맞출 필요가 없습니다.

### 검색 필터 분류(`taxonomy.json`)
- **스타일(`style`)**: `stylized-3d`, `photoreal`, `anime`, `storybook`, `retro-low-poly`, `painterly`
- **장르(`genre`)**: `fantasy-rpg`, `sci-fi-cyberpunk`, `adventure-platformer`, `military-shooter`, `horror-dark`, `cozy-life-sim`, `fighting-brawler`
- **역할(`role`)**: `hero`, `companion`, `villain-boss`, `warrior-knight`, `scout-rogue`, `npc-merchant`
- **체형(`body`)**: `athletic`, `compact`, `heavy`, `creature`, `mech`

### 엔진별 권장 다운로드 포맷

| 사용 엔진 / 환경 | 선택할 파일 | 주의사항 |
| --- | --- | --- |
| **Three.js, Babylon.js, Blender, Godot** | `model_with_animations` (일반 glTF 2.0 GLB) | 모든 애니메이션 클립이 ID 이름으로 내장됨 (`model`은 정지 모델 단독) |
| **Unity, Unreal Engine** | `fbx` (ZIP 아카이브) | 캐릭터 FBX + 4면 T/A포즈 이미지 + 애니메이션별 FBX 포함 |
| **용량이 중요한 공개 웹 게임** | `small` (약 절반 크기) | **Draco + WebP 압축**이라 로더 설정 필요 — **Unity·Unreal·Godot에서는 임포트 거부됨** |

Three.js에서는 `model_with_animations` GLB 하나만 불러와도 `AnimationMixer`로 클립을 바로 재생할 수 있습니다.

```js
import { AnimationClip, AnimationMixer } from "three";
import { GLTFLoader } from "three/addons/loaders/GLTFLoader.js";

const hero = await new GLTFLoader().loadAsync("hero-animated.glb");
scene.add(hero.scene);
const mixer = new AnimationMixer(hero.scene);
mixer.clipAction(AnimationClip.findByName(hero.animations, "standard_run")).play();
// 렌더 루프에서 mixer.update(delta) 호출
```

---

## 3. 라이선스 핵심 조건 및 함께 쓰면 좋은 자매 DB

공식 저장소 README와 `LICENSE.md`가 명시하는 권리와 제약은 매우 명확합니다.

- **허용되는 범위**: 개인·팀 프로젝트는 물론 **판매하는 상용 게임에도 무료 사용 가능**하며, 출처 표기(크레딧) 의무도 없고 게임에 맞게 수정할 수 있습니다.
- **금지되는 범위 (재배포 불가)**: 무료라 하더라도 **에셋 자체를 재배포할 수 없으며**, 타사·자사의 에셋 팩, 스타터 템플릿, 공개 라이브러리에 묶어 배포하는 것도 금지됩니다. 다른 개발자에게 공유할 때는 원본 파일 대신 [opengame.io/gcd](https://opengame.io/gcd) 링크를 안내해야 합니다.
- **함께 쓰면 좋은 자매 프로젝트**: 같은 OpenGame 팀이 공개한 **[Game UI Database](https://github.com/opengamehq/game-ui-database)**(`opengame.io/gui`, MCP: `https://gui.opengame.io/mcp`)는 1,475개 세트·11,492장의 게임 UI 화면과 플레이 클립을 제공하므로, 캐릭터 MCP와 UI MCP를 함께 붙이면 프로토타입의 캐릭터와 HUD를 동시에 빠르게 끌어올릴 수 있습니다.

---

## 마무리

AI 코딩 에이전트로 3D 게임을 만들 때 "캡슐 주인공" 단계를 넘기는 가장 빠른 방법은 에이전트가 직접 검색하고 내려받을 수 있는 **표준화된 리깅·애니메이션 자산 풀**을 MCP로 연결해 주는 것입니다. `OpenGame GCD`는 가입·API 키 장벽 없이 Mixamo 표준 2,375종 캐릭터와 168종 애니메이션을 바로 제공하므로, Three.js·Godot·Unity·Unreal 프로토타이핑 환경에 MCP 한 줄로 먼저 붙여 보시길 권합니다.

### 참고 자료
- 원문 X 게시물: [@Jackmudr — OpenGame 3D 캐릭터 DB & MCP 소개](https://x.com/Jackmudr/status/2137673949639225809)
- 공식 GitHub 저장소: [opengamehq/game-character-database](https://github.com/opengamehq/game-character-database)
- 웹 캐릭터 브라우저: [opengame.io/gcd](https://opengame.io/gcd)
- 원격 HTTP MCP 엔드포인트: `https://characters.opengame.io/mcp`
