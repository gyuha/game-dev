---
title: "OpenGame: 로컬 AI 에이전트를 오픈소스 게임 스튜디오로 바꾸는 프로젝트"
description: "OpenGame의 25개 플레이 가능한 템플릿, 22개 로컬 에이전트, OpenDesign 커널 v2, MCP 게임 도구, 자동 QA와 배포 파이프라인을 최신 저장소 기준으로 살펴봅니다."
pubDate: 2026-11-28
updatedDate: 2026-12-01
category: resources
tags: ["AI 게임 개발", "게임 개발 도구", "MCP", "Three.js", "오픈소스"]
heroImage: "./opengame-open-source-ai-game-studio-hero.webp"
source: "https://github.com/nexu-io/opengame"
---

![여러 로컬 AI 에이전트와 게임 템플릿을 연결하는 OpenGame 오픈소스 게임 스튜디오 대표 이미지](./opengame-open-source-ai-game-studio-hero.webp)

AI에게 게임을 만들어 달라고 요청하는 도구는 많지만, 실제 게임 개발에는 코드 생성 외에도 템플릿 선택, 에셋 관리, 플레이테스트, 밸런스 검증, 커버 이미지, 트레일러, 배포가 필요합니다.

`nexu-io/opengame`은 이 과정을 하나의 로컬 게임 스튜디오로 묶으려는 오픈소스 프로젝트입니다. README는 OpenGame을 “Super Game Agent”라고 소개하며, Claude Code·Codex·DeepSeek·Gemini CLI 같은 로컬 에이전트를 게임 제작 워크플로에 연결합니다.

이 저장소는 단순한 프롬프트 모음이나 게임 샘플 모음과는 다릅니다. 25개의 플레이 가능한 템플릿, 22개 로컬 에이전트 연결, `openmotion_game_*` MCP 도구, 결정론적 시뮬레이션, headless Chrome 플레이테스트, 커버 캡처와 트레일러 생성까지 게임 제작의 앞뒤 단계를 함께 다룹니다.

이 글은 2026년 12월 1일 저장소의 최신 `main` 브랜치를 다시 확인해 갱신했습니다. 최신 문서에는 기존 Game Studio 도구를 유지하면서도 OpenDesign의 통합 커널 v2와 `opendesign_*` Skill을 선택할 수 있는 경로가 추가되어 있습니다.

<!--more-->

## Sources

- [OpenGame 공식 저장소](https://github.com/nexu-io/opengame)
- [OpenGame 설정 가이드](https://github.com/nexu-io/opengame/blob/main/docs/opengame-setup.md)
- [OpenGame MCP 도구 계약](https://github.com/nexu-io/opengame/blob/main/docs/mcp-phase1-tools.md)

## OpenGame이 해결하려는 문제

일반적인 AI 코딩 작업은 아이디어 입력, 코드 생성, 로컬 실행, 수동 수정의 반복으로 끝나는 경우가 많습니다. 짧은 프로토타입에는 충분하지만, 게임이 커질수록 다음 문제가 생깁니다.

- 어떤 장르와 핵심 루프를 기반으로 시작할지 결정하기 어렵습니다.
- 생성된 코드가 실제로 플레이 가능한지 자동 확인하기 어렵습니다.
- 밸런스가 무너진 상태를 사람이 반복해서 테스트해야 합니다.
- 모바일 세로 화면과 데스크톱 가로 화면을 각각 검증해야 합니다.
- 게임을 만든 뒤 커버 이미지, 플레이 영상, 공유 링크를 별도로 준비해야 합니다.

OpenGame은 이 과정을 다음과 같은 제작 파이프라인으로 확장합니다.

```mermaid
flowchart TD
    A[아이디어 또는 템플릿 선택] --> B[에이전트가 게임 브리프 작성]
    B --> C[코드·아트·오디오 생성]
    C --> D[자동 검증]
    D --> E[결정론적 밸런스 시뮬레이션]
    E --> F[브라우저 플레이테스트]
    F --> G[커버·트레일러 생성]
    G --> H[로컬 카탈로그 또는 웹 공유]

    classDef idea fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef create fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef verify fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef publish fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B idea
    class C create
    class D,E,F verify
    class G,H publish
```

## 25개의 플레이 가능한 템플릿

저장소에는 `templates/games/` 아래에 25개의 플레이 가능한 게임 템플릿이 포함되어 있습니다. 각 템플릿은 HTML5 또는 Three.js 기반 소스, 아트, 조작 방법, 현지화 정보를 포함하도록 구성되어 있습니다.

템플릿은 화면 비율과 장르가 다양합니다.

### 16:9 3D·액션 게임

- `Tidebreaker`: 폭풍 속 군도에서 체크포인트를 통과하는 3D 보트 레이싱
- `Starlight Bastion`: 크리스털을 지키는 복셀 웨이브 슈터
- `Skyline Courier`: 사이버펑크 옥상 파쿠르
- `Neon Drift`: 네온 고속도로 레이싱
- `Comet Guard`: 우주 정거장 방어 슈터
- `Harbor Skirmish`: 이동 기술을 포함한 3D 1인칭 슈터

### 스타일·내러티브·분위기 게임

- `Glyph Garden`: 애니메이션풍 판타지 매치-3
- `Lantern Hop`: 픽셀풍 옥상 플랫폼 게임
- `Lighthouse Log`: 폭풍 속 등대를 관리하는 내러티브 생존 게임
- `Last Light`: 손전등으로 탈출하는 호러 게임
- `Night Train Letters`: 분기형 인터랙티브 스토리
- `Stack the Moon`: 한 번의 입력으로 탑을 쌓는 아케이드 게임

### 9:16 미니게임과 플레이어블 광고

- `Gate Legion`: 숫자 게이트를 통과해 부대를 키우는 러너
- `Pin Rescue`: 핀을 뽑아 물리 퍼즐을 해결하는 게임
- `Sky Runner`: 세로형 3D 호버보드 러너
- `Slime Swell`: 도시 오브젝트를 먹으며 커지는 아레나 게임
- `Castle Crush`, `Drift Dash`, `Lane Turret`, `Merge Bakery`, `Sort Stack` 등

템플릿은 단순히 실행해 보는 샘플이 아니라 Remix와 Re-style의 출발점입니다. 기존의 이동·충돌·점수 루프를 유지한 채 캐릭터, 세계관, 그래픽 스타일, 사운드를 바꿀 수 있습니다.

```mermaid
flowchart TD
    A[기존 템플릿] --> B{무엇을 바꿀 것인가?}
    B -->|게임 구조까지 확장| C[Remix: 독립 편집 초안]
    B -->|루프 유지·표현 변경| D[Re-style: 아트와 세계관 교체]
    C --> E[게임 브리프와 에이전트 작업]
    D --> E
    E --> F[검증·플레이테스트]

    classDef source fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef decision fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef action fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef verify fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A source
    class B decision
    class C,D,E action
    class F verify
```

## 22개 로컬 AI 에이전트와 MCP

OpenGame은 특정 모델이나 특정 편집기에만 종속되는 구조를 목표로 하지 않습니다. README에는 DeepSeek TUI/Harness, Claude Code, Codex CLI, WorkBuddy, OpenCode, Gemini CLI, Cursor Agent, GitHub Copilot, Aider, Devin, Trae CLI 등 22개 로컬 에이전트가 나열되어 있습니다.

이 구조를 BYOA, 즉 Bring Your Own Agent라고 볼 수 있습니다. 사용자는 익숙한 로컬 에이전트를 선택하고, OpenGame은 공통 게임 워크플로와 MCP 도구를 제공합니다.

```mermaid
flowchart LR
    A[Claude Code]
    B[Codex CLI]
    C[DeepSeek TUI]
    D[Gemini CLI]
    E[기타 로컬 에이전트]
    A --> F[OpenGame MCP]
    B --> F
    C --> F
    D --> F
    E --> F
    F --> G[Game Studio와 게임 프로젝트]

    classDef agent fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef bridge fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef studio fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B,C,D,E agent
    class F bridge
    class G studio
```

OpenGame은 `openmotion_game_*` 네임스페이스로 12개의 전용 게임 MCP 도구를 제공합니다.

다만 최신 MCP 계약 문서는 전체 공개 이름을 38개로 설명합니다. 이 숫자에는 12개 Game Studio 도구뿐 아니라 공통 capability·asset 도구, 프로젝트·워크스페이스 도구, 영상 호환 이름과 Design Studio 도구가 함께 포함됩니다. 즉 “게임 전용 도구 12개”와 “OpenMotion 계열 전체 공개 MCP 이름 38개”는 서로 다른 집계입니다.

또한 최신 설정 가이드는 통합 OpenDesign 커널 v2를 선택할 수 있다고 안내합니다. 이 모드에서는 단일 `opendesign` Skill과 `opendesign_discover`로 Game·Design·Motion·Media Studio의 기능을 검색하고, 기존 `openmotion_*` 이름은 호환성을 위해 서버에서 계속 받아들입니다.

```mermaid
flowchart TD
    A[로컬 에이전트] --> B{MCP 커널 선택}
    B -->|기본·레거시| C[openmotion_game_*<br>12개 게임 도구]
    B -->|OpenDesign v2| D[opendesign_*<br>통합 capability 검색]
    D --> E[Game Studio]
    D --> F[Design·Motion·Media Studio]
    C --> E

    classDef agent fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef choice fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef legacy fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef unified fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef studio fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A agent
    class B choice
    class C legacy
    class D unified
    class E,F studio
```

| 도구 | 역할 |
|---|---|
| `openmotion_game_create` | 2D, 3D, 9:16 플레이어블 광고 형태의 게임 초안 생성 |
| `openmotion_game_get` | 게임 카드, 생명주기 상태, 파일 목록 조회 |
| `openmotion_game_read_file` | 게임 프로젝트 내부 파일 읽기 |
| `openmotion_game_write_files` | 게임 소스와 설계 파일을 일괄 작성 |
| `openmotion_game_update_meta` | 제목, 설명, 조작법, 커버, 현지화 메타데이터 수정 |
| `openmotion_game_validate` | HTML, CDN 정책, 결정론적 로직, 50틱 스모크 테스트 검증 |
| `openmotion_game_simulate` | reference·weak·idle 경로의 결정론적 시뮬레이션 |
| `openmotion_game_playtest` | 헤드리스 Chrome으로 실제 입력과 390×844 화면 테스트 |
| `openmotion_game_capture_cover` | 게임 캔버스에서 1280×720 PNG 커버 캡처 |
| `openmotion_game_trailer` | 실제 플레이를 녹화하고 약 19초 MP4 트레일러 생성 |
| `openmotion_game_set_status` | building·ready·failed 상태 전환 |
| `openmotion_game_publish` | 재검증 후 로컬 Game Studio 카탈로그에 게시 |

핵심은 파일 작성 도구만 있는 것이 아니라는 점입니다. 게임의 현재 상태를 읽고, 검증하고, 시뮬레이션하고, 브라우저로 플레이하고, 결과물을 캡처하고, 카탈로그에 게시하는 단계까지 같은 인터페이스로 연결됩니다.

## 검증 파이프라인: 코드가 아니라 게임을 테스트한다

게임은 타입 오류가 없다고 완성되는 것이 아닙니다. 플레이어가 실제로 조작할 수 있고, 목표에 도달할 수 있고, 실패 조건이 작동해야 합니다.

`openmotion_game_validate`는 `index.html`, CDN 정책, 결정론적 로직 내보내기, 기본적인 50틱 스모크 테스트를 확인합니다. `openmotion_game_simulate`는 세 가지 경로를 사용합니다.

- `reference`: 숙련된 플레이어가 목표를 달성하는 경로
- `weak`: 불완전한 플레이로 고전하는 경로
- `idle`: 입력하지 않는 플레이어가 정상적으로 패배하는 경로

`openmotion_game_playtest`는 격리된 headless Chrome을 실행해 실제 입력을 전달합니다. 1~4개 클라이언트, 390×844 화면 레이아웃, 콘솔 오류와 조작 반응을 테스트할 수 있습니다.

```mermaid
flowchart TD
    A[소스 작성] --> B[구조 검증]
    B --> C[50틱 스모크 테스트]
    C --> D[reference 시뮬레이션]
    D --> E[weak·idle 시뮬레이션]
    E --> F[헤드리스 Chrome 플레이테스트]
    F --> G{모든 게이트 통과?}
    G -->|아니오| H[소스·설계·밸런스 수정]
    H --> A
    G -->|예| I[커버·트레일러·게시]

    classDef code fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef test fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef decision fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef fix fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef publish fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A code
    class B,C,D,E,F test
    class G decision
    class H fix
    class I publish
```

이 흐름은 “AI가 코드를 만들었다”와 “게임이 플레이 가능한 상태다”를 분리합니다. 생성 속도가 빨라질수록 검증을 자동화하지 않으면 수정해야 할 결과도 함께 빠르게 늘어나기 때문에 품질 게이트가 중요합니다.

## 설치와 로컬 실행

설정 가이드 기준으로 필요한 환경은 Git, Git LFS, npm, Node.js 22.18.0 이상입니다. 자동 스크린샷과 플레이테스트에는 Chrome 또는 Chromium이 필요하고, 트레일러 제작에는 FFmpeg와 ffprobe가 추가로 필요합니다.

```sh
npx --yes skills@1.9.0 add https://github.com/nexu-io/opengame/tree/skills --skill opengame --global --agent AGENT --copy --yes

git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/opengame.git
cd opengame
git lfs install --local --skip-smudge
npm ci --include=optional
npm run build:studio
```

통합 커널 v2를 사용할 때는 `opengame` 대신 `opendesign` Skill을 설치하고 MCP 환경에 `OPENDESIGN_MCP_KERNEL=v2`를 설정합니다. 새 설치에서는 선택한 에이전트에 맞는 `--agent` 값을 지정해야 하며, Codex는 `codex`, Claude Code는 `claude-code`, 전용 대상이 없는 호스트는 `universal`을 사용할 수 있습니다.

게임 데이터는 Git 체크아웃 바깥에 별도 디렉터리로 두는 것이 권장됩니다.

```sh
export MOTION_DATA_DIR="$HOME/.opengame/workspace"
npm run prepare:account
npm start
```

템플릿을 플레이하거나 Remix할 때 추가 에셋을 처음 사용하는 시점에 다운로드할 수 있습니다. 설정 가이드는 선택하지 않은 템플릿을 설치 단계에서 일괄 다운로드하지 않도록 안내하므로, 초기 설치와 저장 공간을 관리하기 쉽습니다.

## 에이전트 연결과 데이터 디렉터리

로컬 stdio MCP 서버는 대략 다음 형태로 연결합니다.

```json
{
  "mcpServers": {
    "opengame": {
      "command": "/absolute/path/to/node",
      "args": [
        "--experimental-strip-types",
        "/absolute/path/to/opengame/mcp.ts"
      ],
      "env": {
        "MOTION_DATA_DIR": "/absolute/path/to/.opengame/workspace",
        "OPENDESIGN_MCP_KERNEL": "v2"
      }
    }
  }
}
```

Game Studio와 MCP 프로세스가 같은 `MOTION_DATA_DIR`을 사용해야 합니다. 서로 다른 데이터 디렉터리를 바라보면 스튜디오에서는 보이는 게임을 에이전트가 찾지 못하거나, 에이전트가 만든 초안을 스튜디오에서 볼 수 없는 문제가 생깁니다. v2에서는 연결 직후 `opendesign_discover`로 workspace 대상의 capability를 확인하고, 레거시 모드에서는 `openmotion_game_get`으로 의도한 draft를 읽는 방식으로 연결을 검증합니다.

설정 파일을 저장하는 것만으로 연결이 끝난 것은 아닙니다. 클라이언트에서 MCP를 새로고침한 뒤 `openmotion_game_get`으로 실제 게임 ID를 읽어 연결 상태를 확인해야 합니다.

## BYOA·BYOK와 배포 경로

OpenGame의 README는 에이전트와 API 키를 직접 선택하는 구조를 강조합니다.

- **BYOA**: Bring Your Own Agent. 사용자가 원하는 로컬 코딩 에이전트를 선택합니다.
- **BYOK**: Bring Your Own Key. 이미지·음악·음성·영상 제공자의 키를 직접 관리합니다.

게임 코드뿐 아니라 이미지, 음악, 음성, 효과음, Three.js 3D를 연결하는 멀티모달 게이트웨이도 포함되어 있습니다. 다만 외부 생성 서비스와 웹 공유 기능은 제공자 계정이나 인증이 필요한 선택적 기능입니다.

README에는 로컬 Game Studio 카탈로그, WeChat·Douyin·QQ Mini Games, Xiaohongshu, Telegram, itch.io, TapTap 등의 8개 게임 플랫폼과 AppLovin·Google Ads·Unity·Meta·TikTok/Pangle·Mintegral·Moloco·Liftoff·MRAID 등 9개 플레이어블 광고 네트워크가 언급됩니다. 일부 플랫폼은 자동 패키징이 아니라 공식 CLI나 개발자 콘솔을 거치는 안내형 흐름입니다.

로컬 게시와 공개 웹 공유는 서로 다릅니다. `openmotion_game_publish`는 로컬 워크스페이스 카탈로그에 게임을 게시하고, 공개 공유는 별도의 `openmotion_assets_use` 작업으로 정적 스냅샷을 생성하는 흐름입니다. 로컬호스트 주소는 게임을 실행하는 컴퓨터에서만 접근할 수 있습니다.

## 라이선스와 도입 시 주의점

저장소에는 Apache License 2.0 `LICENSE` 파일이 포함되어 있습니다. 동시에 README는 OpenDesign·OpenMotion, Three.js, Cocos Engine, MCP SDK, Vercel Skills CLI, KayKit 캐릭터 팩 등 여러 오픈소스 구성 요소와 외부 에셋을 사용한다고 설명합니다.

따라서 상업적으로 배포할 때는 OpenGame 자체 라이선스만 확인하면 충분하지 않습니다. 포함된 캐릭터, 폰트, 오디오, 엔진, 코드의 라이선스와 각 파일의 귀속 조건을 함께 확인해야 합니다.

또한 OpenGame은 기존 Unity·Unreal 프로젝트를 그대로 가져와 대규모 상용 제작을 진행하는 도구라기보다, 로컬 Game Studio와 HTML5/Three.js 템플릿을 기반으로 AI 게임 프로토타입을 만드는 워크플로에 가깝습니다.

## 핵심 요약

1. OpenGame은 로컬 AI 에이전트를 게임 제작 워크플로에 연결하는 오픈소스 게임 스튜디오입니다.
2. 25개의 플레이 가능한 템플릿을 Remix하거나 Re-style해 새로운 게임의 출발점으로 사용할 수 있습니다.
3. 22개 로컬 에이전트와 12개 전용 게임 MCP 도구를 연결하며, 최신 OpenDesign 커널 v2에서는 전체 38개 공개 MCP 이름을 통합 검색할 수 있습니다.
4. `validate`, 결정론적 시뮬레이션, headless Chrome 플레이테스트가 생성된 코드와 실제 플레이 가능성을 분리해 검증합니다.
5. 커버 캡처, 게임플레이 트레일러, 로컬 카탈로그 게시와 플랫폼별 공유 경로까지 고려합니다.
6. Apache-2.0 저장소라도 포함된 외부 에셋과 라이브러리의 라이선스는 별도로 확인해야 합니다.

## 결론

OpenGame의 핵심은 AI에게 게임 코드를 요청하는 한 단계가 아닙니다. 템플릿에서 시작해 게임을 만들고, 자동으로 검증하고, 실제 브라우저에서 플레이테스트하고, 커버와 트레일러를 만든 뒤 게시 가능한 상태까지 연결하는 전체 루프를 제공하려는 시도입니다.

특히 게임 개발에서 반복적으로 발생하는 “작동은 하지만 플레이할 수 없는 결과”를 줄이기 위해 시뮬레이션과 플레이테스트를 MCP 도구로 포함한 점이 중요합니다. AI 게임 개발을 실험하고 있다면 특정 모델의 코드 생성 품질만 비교하기보다, OpenGame처럼 제작·검증·배포를 하나의 파이프라인으로 다루는 구조를 참고할 만합니다.

첫 실행에서는 전체 템플릿을 모두 설치하기보다 하나를 선택하고, 동일한 `MOTION_DATA_DIR`을 기준으로 생성부터 플레이테스트까지 한 사이클을 완주해 보는 것이 안전합니다.
