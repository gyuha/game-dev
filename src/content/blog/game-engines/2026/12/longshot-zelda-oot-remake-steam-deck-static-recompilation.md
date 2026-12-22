---
title: "Longshot으로 스팀 데크에서 젤다 시간의 오카리나 리메이크 구동하기: 정적 리컴파일과 Vulkan 1.3 최적화"
description: "r/SteamDeck의 Longshot 가이드를 바탕으로 에뮬레이터 없이 정적 리컴파일(Static Recompilation)과 Vulkan 1.3 백엔드로 스팀 데크에서 구동하는 절차, Portable 프로필·MAKO Scaler 30FPS 튜닝, 그리고 게임 개발자 관점의 이식 아키텍처를 정리합니다."
pubDate: 2026-12-21
category: game-engines
tags: ["Steam Deck", "Vulkan", "정적 리컴파일", "최적화", "리눅스", "오픈소스"]
heroImage: './longshot-zelda-oot-remake-steam-deck-static-recompilation-hero.webp'
source: 'https://www.reddit.com/r/SteamDeck/comments/1ypb5ub/guide_zelda_ocarina_of_time_remake_on_steam_deck/'
---

![어두운 개발 스튜디오 책상 위 휴대용 리눅스 게이밍 PC 화면의 판타지 초원 풍경과 위로 뻗어 오르는 시안·금빛 Vulkan 메시 셰이더 와이어프레임 시각화](./longshot-zelda-oot-remake-steam-deck-static-recompilation-hero.webp)

Steam Deck 같은 15W급 저전력 휴대용 PC에서 최신 콘솔 타이틀을 돌릴 때 가장 큰 병목은 **에뮬레이터의 실시간 명령어 번역(JIT)과 셰이더 컴파일 스터터링**입니다. 하드웨어 자체 성능보다 번역 계층에서 CPU·GPU 예산을 소모해 프레임이 출렁이는 경우가 많습니다.

레딧 `r/SteamDeck`에 공유된 [**[Guide] Zelda: Ocarina of Time Remake on Steam Deck - Longshot**](https://www.reddit.com/r/SteamDeck/comments/1ypb5ub/guide_zelda_ocarina_of_time_remake_on_steam_deck/)은 에뮬레이션 대신 **정적 리컴파일(Static Recompilation)** 도구인 **Longshot**을 사용해 *젤다의 전설: 시간의 오카리나* 리메이크(Switch 2 아키텍처)를 리눅스 네이티브 Vulkan 1.3 실행 파일로 빌드하고, Steam Deck에서 안정적인 30 FPS로 구동하는 방법을 다룹니다.

> **출처 및 검증 범위 안내**: 레딧 원문 스레드(`1ypb5ub`)는 비로그인 접근 시 네트워크 제한(`403`)으로 본문·댓글 원문 직접 수집이 불가능했습니다. 따라서 이 글은 공개 검색 색인에서 확인된 스레드 요약(`AppImage`, `Portable` 프로필, `MAKO Scaler`, 30 FPS 타깃)과 공식 프로젝트 사이트(`longshot.magicbean.dev`), 그리고 아카이브된 GitHub 저장소 [`madebyjordan/Longshot`](https://github.com/madebyjordan/Longshot)(★138, C++, GPL-3.0)의 `readme.md`를 교차 확인해 작성했습니다. 본문은 기술 구조와 설정 절차만 다루며, 저작권이 있는 게임 파일·키 획득 방법은 안내하지 않습니다.

## Longshot이란 무엇인가: Hookshot에서 이어진 정적 리컴파일

**Longshot**은 NotRexed의 정적 리컴파일 프로젝트 **Hookshot(`v2.0.5`)**에서 갈라져 나온 오픈소스 포크(GPL-3.0-or-later)입니다. 기존 GitHub 저장소(`madebyjordan/Longshot`)는 아카이브되었으며, 현재 활성 개발과 런처 배포는 **[git.magicbean.dev/MagicBeanDev/Longshot](https://git.magicbean.dev/MagicBeanDev/Longshot)** 및 **[longshot.magicbean.dev](https://longshot.magicbean.dev)**에서 이어지고 있습니다.

게임 개발자 입장에서 Longshot의 구조가 흥미로운 이유는 세 가지입니다.

1. **에뮬레이터 없는 네이티브 실행**: 콘솔의 ARM64 코드를 로컬에서 PC/Linux 네이티브 실행 파일로 정적 리컴파일하고, 그래픽스는 **Vulkan 1.3(Mesh Shader 지원 필요)** 백엔드로 직접 구동합니다.
2. **클린룸(Clean-room) 배포 원칙**: 저장소와 런처에는 **게임 ROM, 암호화 키, 완성된 게임 실행 파일이 전혀 포함되지 않습니다.** 사용자가 합법적으로 보유·덤프한 게임 데이터를 로컬 빌더에 입력하면 해당 기기 안에서만 네이티브 바이너리가 생성됩니다.
3. **실기 검증 우선 병합 정책("Nothing is merged untested")**: 모든 수정 사항은 `git cherry-pick -x`로 원저작자를 유지한 채 하나씩 반영하며, 실제 하드웨어(AMD Radeon RX 6700 XT, RDNA2 기반)에서 플레이 테스트를 통과해야만 병합합니다.

특히 저장소 `readme.md`에 기록된 초기 수정 사항 두 가지는 **RDNA2 GPU를 탑재한 Steam Deck에서도 직결되는 그래픽스 이슈**입니다.

- **야간 조명(Night lighting) 복원**: 하늘의 앰비언트 라이트를 다시 계산하도록 수정해, 밤 시간대가 낮처럼 과노출되지 않고 원작과 같은 짙은 푸른빛을 유지합니다.
- **AMD 지형 그리드 라인 수정 유지**: AMD GPU에서 하이랄 평원 바닥에 격자선(grid lines)이 보이던 버그 수정(Hookshot v2.0.6에서 비활성화되었던 옵션)을 계속 활성화해 두었습니다.

---

## 에뮬레이션 vs 디컴파일(Ship of Harkinian) vs 정적 리컴파일(Longshot)

*시간의 오카리나*를 Steam Deck에서 네이티브로 돌리는 생태계에는 크게 **N64 디컴파일(Ship of Harkinian)**과 **리메이크 정적 리컴파일(Longshot)** 두 갈래가 있습니다. 기술적 차이를 정리하면 다음과 같습니다.

| 방식 | 대표 프로젝트 | 변환 시점 및 구조 | 장점 / 한계 |
|---|---|---|---|
| **전통적 에뮬레이션** | 콘솔 에뮬레이터 | 런타임에 CPU 명령어 JIT 번역 + GPU API 에뮬레이션 | 범용성 높으나 CPU/셰이더 오버헤드가 커서 휴대용 기기에서 불리 |
| **소스 디컴파일(Decompilation)** | Ship of Harkinian (N64) | 원작 N64 바이너리를 사람이 읽는 C 코드로 완전 역설계 후 네이티브 컴파일 | 초경량·초고프레임·방대한 모드 생태계, 단 대상이 N64 원작 |
| **정적 리컴파일(Static Recompilation)** | **Longshot** (Switch 2 리메이크) | ARM64 바이너리를 사전에 호스트 네이티브 코드 + Vulkan 1.3 런타임으로 변환 | 에뮬레이터 대비 오버헤드 대폭 절감, 단 **AVX2 CPU + Vulkan 1.3 Mesh Shader** 요구 |

```mermaid
flowchart TD
    A["사용자 보유 원본 게임 데이터<br>(로컬 덤프 파일)"] --> B["Longshot Launcher / Builder<br>(Linux AppImage · 로컬 정적 리컴파일)"]
    B --> C["호스트 네이티브 바이너리 생성<br>(ARM64 -> x86-64 AVX2)"]
    C --> D["Vulkan 1.3 + Mesh Shader 렌더러<br>(AMD RDNA2 / Steam Deck)"]
    D --> E["Steam Game Mode 실행<br>Portable 프로필 + MAKO Scaler"]

    classDef input fill:#fef3c7,stroke:#f59e0b,color:#111827
    classDef build fill:#dbeafe,stroke:#3b82f6,color:#111827
    classDef runtime fill:#dcfce7,stroke:#22c55e,color:#111827
    classDef deck fill:#f3e8ff,stroke:#a855f7,color:#111827

    class A input
    class B,C build
    class D runtime
    class E deck
```

---

## Steam Deck 설치 및 실행 단계별 가이드

`r/SteamDeck` 가이드와 `longshot.magicbean.dev` 공식 문서 기준으로 정리한 Steam Deck(LCD / OLED 공통) 설정 흐름입니다.

### 1. Desktop Mode 진입 및 Linux AppImage 다운로드

Steam Deck에서 **Desktop Mode**로 전환한 뒤, 공식 사이트(`longshot.magicbean.dev`)에서 리눅스용 런처 파일(`LongshotLauncher-*.AppImage`)을 내려받습니다.

### 2. AppImage 실행 권한 부여

리눅스 AppImage는 내려받은 직후 실행 권한이 꺼져 있으므로, 파일 속성(Properties)에서 **Allow executing file as program**을 체크하거나 Konsole 터미널에서 직접 권한을 부여합니다.

```bash
chmod +x ~/Downloads/LongshotLauncher-*.AppImage
./LongshotLauncher-*.AppImage
```

### 3. 로컬 게임 빌드 생성

런처를 실행한 뒤 본인이 합법적으로 덤프한 게임 데이터를 지정하면, Longshot 빌더가 Steam Deck 로컬 저장소 안에서 네이티브 리눅스 실행 파일을 생성합니다. (생성된 파일은 원본 게임 에셋에서 추출되므로 외부 공유 금지)

### 4. Steam 라이브러리에 비-스팀 게임으로 등록

빌드가 끝나면 런처 또는 생성된 네이티브 실행 파일을 Steam 클라이언트의 **Add a Non-Steam Game**으로 등록합니다. 이후 **Game Mode**로 돌아오면 Steam Input 컨트롤러 매핑과 오버레이를 그대로 활용할 수 있습니다.

---

## Steam Deck 30 FPS 안정화 튜닝: Portable + MAKO Scaler

리메이크 타이틀은 하이랄 평원처럼 시야가 트인 야외 구간에서 GPU 부하가 급격히 올라갑니다. `r/SteamDeck` 가이드에서 권장하는 핵심 그래픽 설정은 두 가지입니다.

```mermaid
flowchart TD
    A["게임 실행 후<br>Longshot 인게임 오버레이 열기"] --> B["Graphics 탭 이동"]
    B --> C["그래픽 프로필:<br>Portable 선택"]
    C --> D["업스케일러:<br>MAKO Scaler 선택"]
    D --> E["하이랄 평원 등 고부하 구간<br>안정적인 30 FPS 확보"]

    classDef step fill:#dbeafe,stroke:#3b82f6,color:#111827
    classDef opt fill:#fef3c7,stroke:#f59e0b,color:#111827
    classDef goal fill:#dcfce7,stroke:#22c55e,color:#111827

    class A,B step
    class C,D opt
    class E goal
```

1. **Longshot 인게임 오버레이 → `Graphics` 탭**: 기본 데스크톱 프로필 대신 휴대용 기기 전력·열 예산에 맞춘 **`Portable`** 프로필로 전환합니다.
2. **업스케일러를 `MAKO Scaler`로 변경**: Steam Deck 커뮤니티(Decky Loader 생태계 등)에서 활용되는 공간 업스케일링 기법을 적용해, 내부 렌더링 해상도 부담을 줄이면서 하이랄 평원 같은 고부하 구간에서도 **안정적인 30 FPS**를 유지합니다.

---

## 게임 개발자가 눈여겨볼 포인트

1. **정적 리컴파일의 실용화**: 과거 N64·PS2 세대 연구에 머물던 정적 리컴파일이 이제 ARM64 + Vulkan 1.3 Mesh Shader 기반의 최신 타이틀까지 도달했습니다. 특히 15W급 휴대용 PC에서는 JIT 오버헤드를 없애는 것만으로도 플레이 가능 여부가 갈립니다.
2. **하드웨어 아키텍처별 회귀 테스트의 중요성**: `Longshot`이 `madebyjordan/Longshot` 시절부터 강조한 "실기 플레이 후 `git cherry-pick -x` 병합"과 AMD RDNA2 전용 지형 그리드 버그 유지 정책은, 멀티 벤더 GPU(NVIDIA vs AMD) 환경에서 그래픽스 백엔드를 관리하는 팀에 좋은 참고 사례입니다.
3. **법적·배포 경계 설계**: 리컴파일러·런처(GPL-3.0)와 사용자 로컬 에셋을 완전히 분리해 저작권 침해 요소를 구조적으로 차단하는 방식은 오픈소스 이식·보존 프로젝트의 표준 아키텍처로 자리 잡고 있습니다.
