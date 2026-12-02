---
title: "plinkfx: 게임 효과음을 파일이 아닌 코드로 설계하는 방법"
description: "AI가 직접 들을 수 없는 환경에서도 숫자 파라미터와 사람의 청취를 결합해 게임 효과음을 만드는 plinkfx의 구조와 실전 적용 방법을 정리합니다."
pubDate: 2026-12-02
category: resources
tags: ["게임 오디오", "효과음", "AI 게임 개발", "Web Audio", "오픈소스", "게임 에셋"]
heroImage: "./plinkfx-code-generated-game-sound-effects-hero.webp"
source: "https://youtu.be/G3P6PZbIWU4?si=GWU0CCuI2Uc0wf6c"
---

![코드 파라미터와 파형이 코인, 점프, 레이저, 폭발 효과음으로 변환되는 게임 오디오 작업 공간](./plinkfx-code-generated-game-sound-effects-hero.webp)

게임 효과음은 파일을 하나씩 찾아 붙이는 작업으로 끝나지 않습니다. 같은 효과음을 여러 상황에서 재사용하면 캐릭터와 적의 정체성이 섞이고, 핵심 행동에 소리가 빠지면 플레이 감각도 약해집니다.

영상에서는 한 인디 게임의 효과음 150여 개를 `plinkfx`로 다시 설계한 과정을 보여 줍니다. 흥미로운 점은 효과음이 녹음 파일이 아니라 숫자로 된 합성 파라미터이며, 소리를 직접 듣지 못하는 AI는 측정과 비교 페이지를 만들고 최종 선택은 사람이 한다는 점입니다.

<!--more-->

## Sources

- [영상: 소리를 못 듣는 AI랑 게임 효과음 153개를 싹 갈아엎었습니다](https://youtu.be/G3P6PZbIWU4?si=GWU0CCuI2Uc0wf6c)
- [plinkfx 공식 저장소](https://github.com/maximilianfeix/plinkfx)
- [plinkfx 공식 갤러리](https://maximilianfeix.github.io/plinkfx/)
- [효과음 라이선스](https://github.com/maximilianfeix/plinkfx/blob/main/LICENSE-SOUNDS)

## plinkfx는 효과음을 코드로 표현한다

영상에서 소개하는 plinkfx는 동전, 점프, 타격, 레이저, 폭발, 버튼 클릭 같은 게임 효과음을 작은 코드 조각으로 표현하는 라이브러리입니다. 영상 시점에는 약 180개 효과가 소개되었고, 영상 제작자는 자신의 게임에서 79개 파일을 139개 위치에 돌려 쓰던 문제를 발견해 효과음을 교체했습니다([영상 0:24](https://youtu.be/G3P6PZbIWU4?t=24), [영상 1:22](https://youtu.be/G3P6PZbIWU4?t=82)).

현재 공식 저장소 README는 프로젝트가 업데이트되어 274개 효과를 제공한다고 설명합니다. 효과마다 네 가지 테이크가 있고, 같은 효과를 반복 재생할 때 직전과 다른 변형을 선택할 수 있습니다. 따라서 `coin` 하나를 100번 재생해도 완전히 같은 샘플을 반복하는 느낌을 줄이는 것이 목표입니다([현재 README](https://github.com/maximilianfeix/plinkfx#readme)).

효과음은 음성 파일 대신 파형, 주파수, 엔벌로프, 노이즈, 필터와 같은 수치 조합으로 기술됩니다. 영상에서는 개구리 점프 소리를 사인파의 주파수 변화와 짧은 물기 있는 잡음으로 설명합니다([영상 0:46](https://youtu.be/G3P6PZbIWU4?t=46)). 이 구조의 장점은 사람이 코드를 읽고 수정할 수 있고, AI 에이전트도 텍스트와 숫자를 다루듯 효과음을 조정할 수 있다는 데 있습니다.

```mermaid
flowchart LR
    A[효과 이름<br>jump·coin·laser] --> B[합성 파라미터]
    B --> C[파형·주파수·엔벌로프]
    C --> D[Web Audio 플레이어]
    D --> E[브라우저 미리듣기]
    D --> F[WAV·OGG 렌더링]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef data fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef render fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B,C data
    class D render
    class E,F output
```

## 영상 사례가 보여 준 리디자인 순서

영상의 사례에서 문제는 단순히 “소리의 품질이 낮다”가 아니었습니다. 한 쿵 소리가 산 생성, 치명타, 적 처치, 필살기 마무리 등 12곳에서 재사용되고 있었고, 수호령이 적 캐릭터와 같은 소리를 사용했습니다. 게임의 핵심 행동인 삼키기에는 소리 자체가 없었습니다([영상 1:31](https://youtu.be/G3P6PZbIWU4?t=91), [영상 1:51](https://youtu.be/G3P6PZbIWU4?t=111)).

그래서 먼저 소리를 만드는 대신 게임의 사운드 규칙을 정했습니다. 개구리는 둥글고 촉촉하게, 쥐와 벌레는 거칠고 낮게, 수호령은 원소마다 다른 색으로, 보상 효과는 같은 음계로 묶는 방식입니다. 보상 소리를 같은 음계 안에서 설계하면 여러 보상이 연속으로 재생될 때 서로 충돌하는 느낌을 줄일 수 있습니다([영상 2:08](https://youtu.be/G3P6PZbIWU4?t=128), [영상 2:29](https://youtu.be/G3P6PZbIWU4?t=149)).

이 접근은 효과음 목록을 만드는 일이 아니라 게임의 사운드 디자인 시스템을 만드는 일에 가깝습니다. 이벤트마다 “무슨 소리인가”뿐 아니라 “누가 냈는가”, “어떤 행동의 결과인가”, “다른 소리와 동시에 나와도 구별되는가”를 파라미터와 규칙으로 정리합니다.

```mermaid
flowchart TD
    A[기존 사운드 사용처 조사] --> B[중복·누락 이벤트 발견]
    B --> C[캐릭터·행동별 사운드 규칙 정의]
    C --> D[코드 파라미터로 초안 생성]
    D --> E[측정값으로 1차 정리]
    E --> F[같은 음량의 A/B 청취]
    F --> G{사람의 귀로 채택}
    G -->|수정 필요| C
    G -->|통과| H[게임에 연결]

    classDef audit fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef design fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef measure fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef decision fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef done fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B audit
    class C,D design
    class E,F measure
    class G decision
    class H done
```

## AI는 만들 수 있지만, 최종 판정은 듣는 사람이 한다

영상에서 AI는 사운드를 직접 듣지 못합니다. 대신 음량, 최대 피크, 길이, 밝기와 같은 수치를 측정하고 스펙트로그램을 시각적으로 확인합니다. 하지만 이런 지표만으로 효과음이 장면에 어울리는지까지 판단할 수는 없다고 영상은 분명히 말합니다([영상 2:38](https://youtu.be/G3P6PZbIWU4?t=158), [영상 2:49](https://youtu.be/G3P6PZbIWU4?t=169)).

따라서 영상 제작자는 기존 소리와 새 소리를 같은 크기로 맞춰 번갈아 듣는 비교 페이지를 만들었습니다. 큰 소리가 더 좋게 느껴지는 착각을 막기 위해 먼저 레벨을 맞추고, 같은 조건에서 A/B 비교한 뒤 사람이 채택합니다([영상 2:54](https://youtu.be/G3P6PZbIWU4?t=174)). 이 순서는 AI 사운드 작업에서도 그대로 적용할 수 있습니다.

1. AI가 이벤트 목록과 후보 파라미터를 만든다.
2. 도구가 길이·피크·밝기·음량을 측정해 명백한 이상치를 걸러낸다.
3. 기존 효과와 후보 효과를 같은 음량으로 준비한다.
4. 개발자가 게임 장면과 함께 직접 듣고 선택한다.

```mermaid
sequenceDiagram
    participant A as AI 에이전트
    participant T as 측정 도구
    participant P as 비교 페이지
    participant D as 개발자
    A->>A: 이벤트 규칙과 파라미터 작성
    A->>T: 후보 효과 렌더링
    T-->>A: 길이·피크·밝기·음량
    A->>P: 기존·신규 효과를 같은 크기로 배치
    D->>P: 장면과 함께 A/B 청취
    D-->>A: 채택·수정 피드백
    A->>T: 수정 후보 재측정
```

## 설치하지 않고 브라우저에서 듣고, 게임에는 파일로 넣기

영상에서는 코딩을 모르는 사람도 브라우저 갤러리에서 효과를 클릭해 듣고, 파라미터를 바꾸고, WAV 파일로 받을 수 있다고 설명합니다([영상 5:21](https://youtu.be/G3P6PZbIWU4?t=321)). 현재 저장소도 브라우저 갤러리와 다운로드를 제공하며, `npm i plinkfx`로 Web Audio 플레이어를 프로젝트에 추가할 수 있습니다.

```bash
npm i plinkfx
```

```js
import { play, preload, unlockAudio } from "plinkfx";

unlockAudio();
preload(["jump", "coin", "hit", "explosion"]);

// 플레이어 입력이나 게임 이벤트에서 호출
play("jump");
play("coin", { volume: 0.5, rate: 1.2, variant: 2 });
```

브라우저에서는 첫 클릭이나 키 입력 전까지 오디오가 잠길 수 있으므로 `unlockAudio()`를 첫 사용자 제스처에서 호출해야 합니다. 자주 쓰는 효과를 `preload()`로 미리 렌더링하면 첫 재생 지연을 줄일 수 있습니다. 반복 효과가 한 프레임에 과도하게 겹치지 않도록 호출별 `cooldown`과 `voices` 제한도 사용할 수 있습니다([plinkfx README](https://github.com/maximilianfeix/plinkfx#more-ways-to-play-options-game-setup-tree-shaking-your-own-sound)).

파일 기반 엔진은 공식 릴리스의 WAV·OGG 묶음을 내려받거나 CLI로 직접 렌더링합니다.

```bash
npx plinkfx render explosion-big -o boom.wav
npx plinkfx export sfx/ --format both --variants
```

현재 README는 Unity, Godot, Phaser, Defold, LÖVE 등 오디오 파일을 읽는 엔진을 대상으로 내보내기 경로를 설명합니다. Unity에서는 짧은 효과음에 `Decompress On Load`를 사용할 수 있고, Godot에서는 임포터의 Normalize를 끄도록 안내합니다. Phaser는 파일을 쓰거나 plinkfx의 `play()`를 직접 호출할 수 있습니다([공식 README의 Files for your engine](https://github.com/maximilianfeix/plinkfx#files-for-your-engine)).

## 에이전트 스킬과 MCP로 사운드 작업 연결하기

현재 저장소에는 Claude Code, Codex, Cursor 등에서 사용할 수 있는 에이전트 스킬이 포함되어 있습니다. 에이전트에게 “던전 문이 무겁게 열리는 소리”처럼 장면을 설명하면 가장 가까운 카탈로그 효과에서 시작해 파라미터 파일을 만들고, 렌더링하고, 기준 효과와 음량·피크·길이·밝기를 비교해 조정하는 흐름을 실행하도록 설계되어 있습니다.

```bash
npx skills add maximilianfeix/plinkfx
```

또한 로컬 stdio MCP 서버로 실행할 수 있습니다.

```bash
claude mcp add plinkfx -- npx -y plinkfx mcp
```

다만 에이전트가 오디오를 직접 듣는 것은 아닙니다. 공식 스킬 문서도 측정 결과를 참고하되 최종 WAV는 사람이 판단해야 한다는 전제를 둡니다. 이 점이 “AI가 사운드를 자동으로 완성한다”와 “AI가 후보 생성·반복 작업을 줄인다”를 구분하는 중요한 경계입니다.

```mermaid
flowchart LR
    A[장면 설명] --> B[에이전트 스킬]
    B --> C[카탈로그 후보 검색]
    C --> D[파라미터 파일 작성]
    D --> E[렌더·측정]
    E --> F[WAV 후보 전달]
    F --> G[개발자 청취]
    G -->|수정 요청| B
    G -->|채택| H[게임 엔진 연결]

    classDef prompt fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef agent fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef process fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef human fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A prompt
    class B,C,D agent
    class E,F process
    class G human
    class H output
```

## 무료 라이선스와 한계

영상은 효과음이 CC0, 즉 퍼블릭 도메인이라고 설명하며 상업 게임에서도 출처 표기 없이 사용할 수 있다고 소개합니다([영상 1:05](https://youtu.be/G3P6PZbIWU4?t=65)). 현재 공식 저장소도 사운드를 CC0으로 표시하고, 코드에는 별도의 MIT 라이선스를 적용합니다. 실제 배포 전에는 저장소의 `LICENSE-SOUNDS`와 `LICENSE`를 확인하는 것이 안전합니다.

영상의 사용 후기는 장점과 한계를 함께 보여 줍니다. 장점은 무료이고, 게임 전체의 톤을 맞추기 쉽고, 숫자로 표현되어 AI 에이전트와 잘 맞는다는 점입니다. 반면 합성음은 실제 녹음의 질감을 완전히 대체하지 못하므로 하수구 배경음, 비둘기 소리, 음악은 기존 리소스를 유지했습니다. 영상 제작자는 픽셀풍·캐주얼 2D 인디 게임에는 효과음의 뼈대로 충분하지만, 영화 같은 묵직한 소리는 녹음 사운드와 섞어 쓰는 편을 권합니다([영상 5:50](https://youtu.be/G3P6PZbIWU4?t=350), [영상 6:16](https://youtu.be/G3P6PZbIWU4?t=376)).

## 핵심 요약

- plinkfx는 게임 효과음을 오디오 파일이 아닌 읽을 수 있는 합성 파라미터로 관리합니다.
- 영상 시점에는 약 180개 효과가 소개되었고, 현재 공식 저장소 README 기준으로는 274개까지 확장되었습니다.
- 네 가지 변형, 브라우저 갤러리, WAV·OGG 렌더링, npm Web Audio 플레이어를 제공합니다.
- AI는 후보 생성과 수치 측정은 잘 처리하지만, 장면에 어울리는지의 최종 판정은 사람의 청취가 필요합니다.
- Unity·Godot·Phaser 등에는 직접 재생하거나 WAV·OGG로 내보내 연결할 수 있습니다.
- 효과음은 CC0, 코드는 MIT로 분리되어 있으므로 두 라이선스를 혼동하지 않아야 합니다.

## 결론

plinkfx의 핵심은 “AI가 음악을 작곡한다”가 아니라, 반복적인 효과음 제작을 코드와 측정 가능한 파라미터로 바꾸는 데 있습니다. 이벤트 이름과 사운드 규칙을 먼저 정하고, 에이전트로 후보를 빠르게 만들고, 측정으로 이상치를 줄인 뒤, 같은 음량의 A/B 비교를 사람이 수행하면 작은 팀도 일관된 효과음 세트를 만들 수 있습니다.

실제 프로젝트에서는 모든 소리를 한 번에 대체하기보다 점프·타격·획득·UI처럼 반복 빈도가 높은 이벤트부터 적용하는 것이 좋습니다. 그 위에 게임의 고유한 생물 소리나 무거운 환경음을 녹음 리소스로 보완하면 코드 기반 합성의 속도와 실제 사운드의 질감을 함께 가져갈 수 있습니다.
