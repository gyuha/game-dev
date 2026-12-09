---
title: "「무한의 전장」 1인 AI 게임 개발기: 8개 AI 도구 분업과 피격 모션을 화이트 플래시로 바꾼 이유"
description: "byiryu-Studio가 모바일 전략 도트 게임 「무한의 전장」을 혼자 개발하며 구축한 25개 역할별 에이전트 팀, Claude Code·PixelLab·Stable Audio 등 8개 AI 도구 분업, 그리고 피격 애니메이션 대신 화이트 플래시를 선택한 실전 트레이드오프를 분석합니다."
pubDate: 2026-12-09
category: graphics-ai
tags: ["AI 게임 개발", "1인 개발", "도트 그래픽", "Claude Code", "PixelLab", "워크플로우"]
heroImage: "./infinite-battlefield-solo-ai-8-tools-pixel-game-hero.webp"
source: "https://youtu.be/EUqUta24vEw?si=VGbNF-vLaEuOTx7y"
---

![다수의 도트 전략 유닛들이 전장에서 교전하며 피격 시 하얗게 번쩍이는 화이트 플래시 효과와 AI 도구 파이프라인을 표현한 대표 이미지](./infinite-battlefield-solo-ai-8-tools-pixel-game-hero.webp)

1인 개발자가 게임을 만들 때 코드는 어떻게든 버텨 내더라도, 결국 발목을 잡는 영역은 **아트와 사운드**입니다. 캐릭터 8방향 스프라이트, 애니메이션, 배경음악, 효과음, 앱 아이콘까지 혼자 해결하기 어려워 에셋 스토어에 의존하게 되지만, 프로젝트가 커질수록 기존 에셋을 수정하거나 새로운 콘셉트의 유닛을 추가할 수 없는 한계에 부딪힙니다.

유튜브 채널 **byiryu-Studio**가 공개한 「혼자 게임을 만들어 보기로 했다, AI와 함께 | 무한의 전장」은 출시를 준비 중인 1인 개발 모바일 도트 전략 게임 **「무한의 전장」**에서 이 문제를 어떻게 풀었는지 압축해 보여 주는 개발일지입니다. 특히 **제작·검토를 분리한 25개 역할별 AI 에이전트**, **8개 AI 도구의 구체적 분업**, 그리고 AI 생성 피격 애니메이션의 뭉개짐과 화면 혼잡 문제를 **화이트 플래시(하얗게 번쩍임)**로 돌파한 실전 의사결정이 인상적입니다.

<!--more-->

## Sources

- [원본 영상: 혼자 게임을 만들어 보기로 했다, AI와 함께 | 무한의 전장 (byiryu-Studio)](https://youtu.be/EUqUta24vEw?si=VGbNF-vLaEuOTx7y)
- 후속 제작 과정 시리즈(영상 설명란 안내):
  - [EP.1 에이전트 팀](https://youtu.be/MCchuHNhKYQ)
  - [EP.2 방법 정하기](https://youtu.be/IxrZLGQSLF4)
  - [EP.3 어려웠던 점](https://youtu.be/USFhHhVTZX0)

## 게임 개요와 1인 개발 워크플로우의 3단계 진화

「무한의 전장」은 코스트를 모아 도트 유닛을 소환해 싸우고, 덱 구성·강화·환생 루프로 성장하는 5개 테마 기반의 모바일 전략 게임입니다([영상 0:03](https://youtu.be/EUqUta24vEw?t=3)). 개발자는 혼자 작업할 때 늘 막히던 그림·움직임·음악·효과음 문제를 AI 도구로 하나씩 돌파하며 개발 방식을 3단계로 진화시켰습니다([영상 0:28](https://youtu.be/EUqUta24vEw?t=28)).

1. **코드 우선 + 에셋 스토어 단계**: 처음에는 코드부터 작성하고 아트는 뒤로 미룬 채, 캐릭터는 에셋 스토어에서 구매해 사용했습니다([영상 0:46](https://youtu.be/EUqUta24vEw?t=46)).
2. **GPT 바이브 코딩 학습 단계**: GPT와 대화하며 바이브 코딩(vibe coding)으로 공부하면서 초기 코드 일부를 구현했습니다([영상 0:52](https://youtu.be/EUqUta24vEw?t=52)).
3. **Claude Code + 25개 역할별 에이전트 팀 단계**: 이후 Claude Code를 도입해 역할을 하나씩 맡은 **25개 AI 에이전트** 체계를 구축했습니다. 핵심은 **만드는 쪽(생성·구현)과 검토하는 쪽(리뷰·검수)을 분리**하고, **방향 설정과 최종 확정은 반드시 사람(개발자)**이 맡는 구조입니다([영상 0:59](https://youtu.be/EUqUta24vEw?t=59)).

```mermaid
flowchart TD
    A["1단계: 코드 우선 작성<br>(캐릭터는 에셋 스토어 구매)"] --> B["2단계: GPT 대화형 바이브 코딩<br>(학습하며 초기 코드 구현)"]
    B --> C["3단계: Claude Code 도입<br>(25개 역할별 AI 에이전트 분업)"]
    C --> D["제작 에이전트<br>(코드 · 데이터 · PixelLab 제어)"]
    D --> E["검토 에이전트<br>(설계 · 품질 리뷰)"]
    E --> F["사람 (1인 개발자)<br>방향 결정 · 청취/시각 선별 · 최종 확정"]
    F -->|피드백| D

    classDef stage fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef agent fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef review fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef human fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B stage
    class C,D agent
    class E review
    class F human
```

## 8개 AI 도구의 역할 분담과 사람·에이전트 경계

이 사례의 특징은 하나의 만능 도구에 모든 작업을 몰아넣지 않고, **8개 AI 도구를 용도별로 쪼개되 “에이전트가 자동 실행할 부분”과 “사람이 직접 뽑고 고를 부분”을 명확히 나눈 점**입니다([영상 1:12](https://youtu.be/EUqUta24vEw?t=72), [영상 1:56](https://youtu.be/EUqUta24vEw?t=116)).

| 도구 | 담당 영역 | 사람 vs 에이전트 역할 분담 |
| --- | --- | --- |
| **Claude Code** | 게임 코드 · 데이터 · 설계 · 검토, 홍보 영상 화면 코드 | 25개 역할 에이전트 기반 구현·검토 총괄([영상 1:56](https://youtu.be/EUqUta24vEw?t=116)) |
| **GPT** | 초기 코드 일부, 콘셉트 그림, 배경 | 초기 바이브 코딩 학습 및 콘셉트·배경 생성([영상 0:52](https://youtu.be/EUqUta24vEw?t=52), [1:12](https://youtu.be/EUqUta24vEw?t=72)) |
| **Gemini** | 유닛 콘셉트 그림, 배경 | 무엇을 그릴지는 **에이전트가 글로 제안**, 실제 이미지 생성은 **개발자가 직접 실행**([영상 1:17](https://youtu.be/EUqUta24vEw?t=77)) |
| **PixelLab** | 도트 유닛(8방향), 애니메이션 동작, 아이콘 | 8방향 기본 유닛은 **직접 생성**, 동작 애니메이션은 **에이전트가 PixelLab을 직접 제어**([영상 1:25](https://youtu.be/EUqUta24vEw?t=85)) |
| **Stable Audio** | 게임 배경음악(BGM) | AI 생성 후 게임에 어울리는 톤은 **개발자가 직접 들으며 선별**([영상 1:36](https://youtu.be/EUqUta24vEw?t=96)) |
| **ElevenLabs** | 게임 효과음(SFX), 유튜브 영상 음악 | 효과음 및 소개 영상 BGM 제작([영상 1:41](https://youtu.be/EUqUta24vEw?t=101)) |
| **ComfyUI** | 앱 아이콘 | 스토어·런처용 앱 아이콘 제작([영상 1:48](https://youtu.be/EUqUta24vEw?t=108)) |
| **Supertonic** | 유튜브 영상 내레이션 | 개발일지 영상 음성 내레이션 제작([영상 1:51](https://youtu.be/EUqUta24vEw?t=111)) |

```mermaid
flowchart TD
    A["기획 · 방향 결정 (개발자)"] --> B["콘셉트 · 배경<br>(GPT · Gemini)"]
    B --> C["도트 유닛 8방향 직접 생성<br>(PixelLab)"]
    C --> D["유닛 동작 자동 생성<br>(에이전트 → PixelLab 제어)"]
    A --> E["사운드 · 아이콘 · 내레이션<br>(Stable Audio · ElevenLabs ·<br>ComfyUI · Supertonic)"]
    D --> F["Claude Code 통합<br>(게임 코드 · 데이터 · 설계 · 검토)"]
    E --> F

    classDef human fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    classDef art fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef audio fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef core fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    class A human
    class B,C,D art
    class E audio
    class F core
```

특히 PixelLab 활용 방식이 실무적입니다. 캐릭터의 기준이 되는 **8방향 기본 시트는 개발자가 직접 확인하며 뽑아 기준을 잠그고**, 반복 작업이 많은 **동작 애니메이션은 에이전트가 PixelLab을 직접 다뤄 생성**하도록 역할을 나누었습니다. 또한 게임 코드뿐 아니라 유튜브 소개 영상의 화면 자체도 Claude Code가 코드로 제작했다는 점은 1인 개발자의 홍보 파이프라인 확장 사례로도 주목할 만합니다([영상 2:01](https://youtu.be/EUqUta24vEw?t=121)).

## 가장 힘들었던 병목: 유닛 제작과 피격 모션을 화이트 플래시로 바꾼 이유

영상에서 가장 실전적인 교훈은 **유닛 제작 과정의 시행착오**입니다([영상 2:11](https://youtu.be/EUqUta24vEw?t=131)).

1. **에셋 스토어 전면 폐기**: 처음에 구매했던 에셋 스토어 캐릭터는 스타일을 수정하거나 새 유닛을 일관되게 추가하기 어려웠고, 특히 동물 모양 유닛은 게임에 맞는 에셋 자체가 없었습니다. 결국 구매한 에셋을 전부 버리고 AI 기반 자체 제작으로 전환했습니다([영상 2:14](https://youtu.be/EUqUta24vEw?t=134)).
2. **PixelLab 8방향·동작 일관성 문제**: PixelLab으로 직접 만들기 시작했지만 8방향과 동작 간 일관성이 크게 흔들려 여러 번 반복 재생성해야 했습니다([영상 2:24](https://youtu.be/EUqUta24vEw?t=144)).
3. **피격(Hit) 애니메이션 포기 → 화이트 플래시 전환**: 가장 결정적인 병목은 공격받는 동작이었습니다.
   - AI로 뽑은 피격 동작은 캐릭터마다 원하는 형태가 나오지 않고 스프라이트가 뭉개졌습니다([영상 2:32](https://youtu.be/EUqUta24vEw?t=152)).
   - 그나마 괜찮은 피격 스프라이트를 실제 전투에 적용해 보니, **공격하는 순간과 피격당하는 순간의 타이밍이 어긋나고**, 다수의 유닛이 한 화면에서 뒤섞여 싸우는 전략 게임 특성상 **화면이 지나치게 어지러워지는 문제**가 발생했습니다([영상 2:37](https://youtu.be/EUqUta24vEw?t=157)).
   - 해결책으로 피격 전용 애니메이션을 과감히 제거하고, **피격 시 유닛 몸체가 하얗게 번쩍이는 화이트 플래시(White Flash) 연출**로 대체했습니다([영상 2:44](https://youtu.be/EUqUta24vEw?t=164)).

```mermaid
flowchart TD
    A["에셋 스토어 캐릭터 한계<br>(수정·추가 불가, 동물 유닛 부재)"] --> B["전부 폐기 후 PixelLab 자체 제작"]
    B --> C["8방향·동작 일관성 부족<br>(반복 재생성)"]
    C --> D["피격 모션 생성 시도"]
    D --> E["스프라이트 뭉개짐 +<br>다수 유닛 교전 시 화면 혼잡·타이밍 어긋남"]
    E --> F["피격 애니메이션 과감히 폐기 →<br>몸이 하얗게 번쩍이는 화이트 플래시 적용"]
    F --> G["시각 가독성 확보 &<br>전체 유닛 제작·확정 완료"]

    classDef problem fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef retry fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef pivot fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef solved fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,E problem
    class B,C,D retry
    class F pivot
    class G solved
```

이 판단은 게임 디자인 관점에서도 교과서적인 트레이드오프입니다. 1대1 격투 게임이라면 세밀한 피격 포즈가 필수이지만, 수십 기의 작은 도트 유닛이 동시에 교전하는 모바일 전략 게임에서는 개별 피격 애니메이션보다 **즉각적인 1프레임 화이트 플래시**가 타격 피드백과 전장 가독성을 모두 높여 줍니다. AI가 못 만드는 에셋을 억지로 재생성하며 시간을 태우기보다, **게임 장르에 맞는 더 단순하고 선명한 시각 문법으로 우회**한 좋은 사례입니다.

## 핵심 요약

- **1인 AI 개발 체계**: byiryu-Studio는 모바일 도트 전략 게임 「무한의 전장」을 개발하며 코드 우선 → GPT 바이브 코딩 → Claude Code 기반 **25개 역할별 에이전트(제작·검토 분리, 사람 최종 확정)** 구조로 파이프라인을 정립했습니다.
- **8개 AI 도구 분업**: Claude Code(코드·데이터·설계·검토·영상 화면 코드), GPT·Gemini(콘셉트·배경), PixelLab(8방향 유닛·동작·아이콘), Stable Audio(BGM), ElevenLabs(SFX·영상 음악), ComfyUI(앱 아이콘), Supertonic(영상 내레이션)을 목적별로 조합했습니다.
- **사람과 에이전트의 경계**: 프롬프트 제안과 동작 생성·코드 통합은 에이전트에 맡기되, 8방향 기준 유닛 생성·이미지 선별·음악 톤 청취·최종 확정은 사람이 직접 통제했습니다.
- **피격 모션의 실전 우회**: 에셋 스토어 한계로 자체 제작에 나섰으나 피격 모션이 뭉개지고 다수 교전 시 화면이 어지러워지는 문제를 겪었고, 이를 **화이트 플래시(몸이 하얗게 번쩍임)**로 대체해 품질과 가독성을 동시에 해결했습니다.

## 결론

「무한의 전장」 사례는 1인 게임 개발자가 AI를 도입할 때 어떤 기준으로 선을 그어야 하는지 분명하게 보여 줍니다. 모든 공정을 한 도구에 맡기기보다 8개 도구의 강점에 맞춰 분업하고, 제작 에이전트와 검토 에이전트를 나누되 **최종 미적·기획 판단은 사람이 쥐는 구조**가 핵심입니다.

무엇보다 AI 생성이 계속 실패하는 구간(피격 애니메이션)을 만났을 때 프롬프트만 무한 반복하지 않고, **“이 장르에서 정말 피격 스프라이트가 필요한가? 화이트 플래시가 더 낫지 않은가?”**라고 게임플레이 관점으로 되물어 해결한 점이 가장 큰 교훈입니다. AI 시대의 1인 개발력은 생성 모델을 다루는 기술만큼이나, 불필요한 복잡도를 덜어내는 기획 판단력에서 결정됩니다.
