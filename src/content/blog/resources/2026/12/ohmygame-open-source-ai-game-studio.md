---
title: "OhMyGame: 아이디어를 플레이 가능한 게임으로 연결하는 오픈소스 AI 게임 스튜디오"
description: "OhMyGame의 통합 캔버스, AI 게임 제작·플레이테스트·퍼블리시 흐름, 플러그인과 스킬 확장 구조, 로컬 프로젝트와 모델 연결 방식을 공식 저장소 기준으로 살펴봅니다."
pubDate: 2026-12-04
category: resources
tags: ["AI 게임 개발", "게임 개발 도구", "오픈소스", "게임 프로토타이핑", "플레이테스트", "MCP"]
heroImage: "./ohmygame-open-source-ai-game-studio-hero.webp"
source: "https://x.com/Jonnyhlkw/status/2128446658942013759"
---

![AI 에이전트가 게임 설계, 코드, 2D·3D 에셋, 사운드, 플레이테스트와 퍼블리시를 하나의 캔버스로 연결하는 모습](./ohmygame-open-source-ai-game-studio-hero.webp)

AI에게 게임 아이디어를 설명하면 코드를 만들어 주는 도구는 많습니다. 그러나 실제 게임 제작은 코드 생성만으로 끝나지 않습니다. 기획 문서, 이미지와 3D 모델, 애니메이션, 사운드, 실행 가능한 미리보기, 플레이테스트, 버그 수정, 공유 링크까지 이어져야 합니다.

X 게시물에서 소개한 `WhiteTowerAI/ohmygame`은 이 과정을 하나의 오픈소스 게임 스튜디오로 묶으려는 프로젝트입니다. 공식 README는 아이디어를 설명하면 에이전트가 설계하고, 에셋을 만들고, 코드를 작성하고, 게임을 플레이해 확인한 뒤 링크로 퍼블리시하는 흐름을 핵심으로 설명합니다.

<!--more-->

## Sources

- [X 게시물: OhMyGame 소개](https://x.com/Jonnyhlkw/status/2128446658942013759)
- [OhMyGame 공식 저장소](https://github.com/WhiteTowerAI/ohmygame)
- [OhMyGame 공식 문서](https://ohmygame.ai/docs/)
- [OhMyGame 라이선스](https://github.com/WhiteTowerAI/ohmygame/blob/main/LICENSE)

## OhMyGame이 묶으려는 게임 제작 흐름

X 게시물은 OhMyGame을 “한 사람이 운영하는 게임 스튜디오”에 비유하며, 아이디어 한 줄에서 전체 게임을 만드는 자동화, 이미지·3D 모델·애니메이션·配音·효과음까지 포함한 멀티모달 에셋 생성, 퍼블리시와 생태계를 핵심으로 소개합니다([게시물 원문](https://x.com/Jonnyhlkw/status/2128446658942013759)).

공식 저장소의 설명은 이 흐름을 더 구체적으로 나눕니다. 에이전트가 디자인 문서를 초안으로 만들고 코드를 작성한 뒤 라이브 미리보기에서 실행합니다. 이후 게임을 직접 플레이해 문제가 생기면 수정하려고 시도합니다. 디자인 문서·이미지·영상·3D·오디오·코드는 여러 앱에 흩어지는 대신 하나의 캔버스 주변에 배치됩니다.

```mermaid
flowchart TD
    A[게임 아이디어 설명] --> B[디자인 문서 초안]
    B --> C[코드·이미지·3D·애니메이션·오디오 생성]
    C --> D[라이브 게임 미리보기]
    D --> E[에이전트 플레이테스트]
    E --> F{문제 발견?}
    F -->|예| G[코드·에셋·설계 수정]
    G --> D
    F -->|아니오| H[브라우저 링크로 퍼블리시]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef create fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef test fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef fix fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef publish fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B,C create
    class D,E,F test
    class G fix
    class H publish
```

여기서 중요한 구분은 “AI가 모든 결과를 자동으로 완성한다”가 아니라, 제작 과정에서 실행과 검증을 반복하는 인터페이스를 제공한다는 점입니다. 공식 README도 현재 프로젝트를 베타로 표시하며 거친 부분이 있을 수 있다고 안내합니다.

## 하나의 캔버스에 코드와 에셋을 모으는 이유

게임 개발에서 에셋 제작 도구와 코드 편집기가 완전히 분리되면 다음 문제가 생깁니다.

- 생성한 이미지나 3D 모델이 어떤 게임 오브젝트에 연결되는지 추적하기 어렵습니다.
- 사운드와 애니메이션을 교체한 뒤 코드의 참조가 깨질 수 있습니다.
- 플레이테스트 결과를 다시 설계 문서나 구현 코드에 반영하는 과정이 수동입니다.

OhMyGame은 디자인 문서, 이미지, 영상, 3D, 오디오, 코드를 하나의 프로젝트 캔버스에 두고 에이전트가 같은 작업 맥락을 보도록 설계합니다. 저장소의 기능 목록에는 AI 이미지·영상·3D 모델·애니메이션·음성·효과음·음악 생성과 에셋 정리가 함께 포함되어 있습니다.

```mermaid
flowchart LR
    A[디자인 문서]
    B[소스 코드]
    C[2D 이미지·영상]
    D[3D 모델·애니메이션]
    E[음성·효과음·음악]
    A --> F[공통 게임 캔버스]
    B --> F
    C --> F
    D --> F
    E --> F
    F --> G[실행 가능한 게임]
    F --> H[에이전트의 수정 컨텍스트]

    classDef asset fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef canvas fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B,C,D,E asset
    class F,H canvas
    class G output
```

이 구조의 실질적인 이점은 파일을 모으는 것 자체보다 변경의 원인을 연결하기 쉽다는 데 있습니다. 예를 들어 “플레이테스트에서 적이 잘 보이지 않는다”는 피드백이 들어오면 코드만 수정하는 대신 카메라, 3D 모델 색상, 조명, UI와 함께 확인할 수 있습니다.

## AI 에이전트와 모델을 고정하지 않는 구조

OhMyGame은 특정 모델 하나를 내장해 사용하는 방식이 아닙니다. 공식 README는 처음 실행할 때 사용자가 이미 쓰고 있는 모델 제공자나 코딩 에이전트를 연결한다고 설명합니다. Claude Code, Codex, OpenCode를 사용할 수 있고, 40개 이상의 모델 제공자에 자신의 키로 연결할 수 있다고 안내합니다.

```mermaid
flowchart TD
    A[OhMyGame 프로젝트] --> B{에이전트 연결 방식}
    B --> C[내장·연결형 모델 제공자]
    B --> D[Claude Code]
    B --> E[Codex]
    B --> F[OpenCode]
    C --> G[설계·코드·에셋·테스트 작업]
    D --> G
    E --> G
    F --> G
    G --> H[공통 캔버스와 게임 런타임]

    classDef project fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef choice fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef agent fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef runtime fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A project
    class B choice
    class C,D,E,F agent
    class G,H runtime
```

저장소는 에이전트가 OhMyGame의 캔버스·미디어 생성·플레이테스트 기능을 MCP로 사용할 수 있는 반대 방향의 연결도 설명합니다. 즉 OhMyGame 안에서 에이전트를 선택하는 방식과, 외부 에이전트가 OhMyGame 기능을 도구처럼 사용하는 방식을 함께 고려합니다.

## 플러그인과 스킬로 게임별 작업을 확장하기

플러그인은 에이전트에 새로운 스킬과 도구를 가르치고, 앱에 패널이나 프로젝트 유형을 추가하는 확장 단위입니다. 사전 설치 플러그인에는 Godot, Unity, Unreal Engine, Blender, Aseprite, Tiled와 WeChat·Douyin Mini Games 같은 플랫폼이 포함되어 있습니다.

스킬은 더 좁은 작업 지침을 추가하는 방식입니다. 공식 README는 픽셀 스타일이나 타격감처럼 특정 작업을 가르치는 스킬을 GitHub, 폴더, ZIP에서 추가할 수 있다고 설명합니다. 프로젝트 전체에 적용하거나 특정 프로젝트에만 적용할 수 있고, Skills 화면에서 스킬에 연결된 이미지·영상·사운드를 확인할 수 있습니다.

```mermaid
flowchart LR
    A[기본 OhMyGame] --> B[플러그인]
    A --> C[프로젝트 스킬]
    B --> D[새 도구·패널·프로젝트 유형]
    C --> E[특정 작업 규칙·스타일·검증법]
    D --> F[에이전트가 사용할 게임 제작 환경]
    E --> F

    classDef base fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef extension fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef result fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A base
    class B,C,D,E extension
    class F result
```

이 확장 구조는 AI에게 모든 것을 한 번에 맡기는 대신, 팀이나 프로젝트가 반복해서 사용하는 제작 규칙을 재사용 가능한 자산으로 만드는 방법입니다. 예를 들어 특정 픽셀 아트 팔레트, 전투 타격감, 3D 에셋 네이밍 규칙, 플레이테스트 체크리스트를 스킬로 묶을 수 있습니다.

## 웹 게임과 멀티플레이어 퍼블리시

OhMyGame은 Phaser, Three.js, React Three Fiber 기반 웹 게임을 시작점으로 권장합니다. 게임을 브라우저 링크로 퍼블리시하면 다른 사람이 플레이할 수 있고, Community 영역에도 표시됩니다.

공식 README는 멀티플레이어 게임의 방, 플레이어 로그인, 저장 데이터, 리더보드도 퍼블리시 흐름에 포함될 수 있다고 설명합니다. 따라서 단순한 로컬 HTML 미리보기를 넘어, 공유 가능한 플레이어블 프로토타입을 만드는 경로를 제공합니다.

```mermaid
flowchart TD
    A[웹 게임 프로젝트] --> B[브라우저 미리보기]
    B --> C[싱글플레이 테스트]
    B --> D[멀티플레이 방 테스트]
    D --> E[로그인·저장·리더보드]
    C --> F[검증 완료]
    E --> F
    F --> G[공유 링크·Community 게시]

    classDef project fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef preview fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef online fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef publish fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A project
    class B,C preview
    class D,E online
    class F,G publish
```

처음부터 대규모 상용 게임을 만들기보다, 입력·충돌·점수·카메라가 분명한 작은 웹 게임으로 시작하는 것이 프로젝트 구조와 플레이테스트 루프를 이해하기 쉽습니다. 저장소도 웹 게임을 가장 좋은 시작점으로 제시합니다.

## 설치와 운영 시 확인할 점

공식 다운로드는 macOS Apple Silicon과 Windows x64를 제공합니다. Windows 빌드는 아직 코드 서명이 되지 않아 첫 실행 때 SmartScreen 경고가 표시될 수 있으며, Intel Mac과 Linux는 로드맵에 있습니다.

OhMyGame은 모델을 포함하지 않으므로 처음 실행할 때 모델 제공자나 사용 중인 코딩 에이전트를 연결해야 합니다. 소스에서 빌드하려면 Bun 1.4.5 이상과 Node.js 22.19 이상이 필요하고, 다음 명령으로 개발 환경을 시작할 수 있습니다.

```bash
git clone https://github.com/WhiteTowerAI/ohmygame.git
cd ohmygame
bun install --frozen-lockfile
bun run dev
# 데스크톱 앱으로 실행하려면
bun run dev:desktop
```

개인정보 측면에서 공식 README는 프로젝트와 API 키가 로컬에 보관되고 프롬프트가 사용자가 선택한 제공자로 직접 전송된다고 설명합니다. 다만 릴리스 빌드는 사용 데이터와 충돌 보고서를 전송할 수 있으며, 설정의 About 메뉴에서 끌 수 있다고 안내합니다. 소스에서 빌드한 경우 텔레메트리를 보내지 않는다는 설명도 있으므로 배포 형태와 설정을 구분해서 확인해야 합니다.

## 핵심 요약

- OhMyGame은 게임 아이디어, 설계 문서, 코드, 2D·3D 에셋, 오디오, 플레이테스트와 퍼블리시를 하나의 캔버스로 묶는 오픈소스 AI 게임 스튜디오입니다.
- 에이전트는 게임을 설계·작성·실행하고, 플레이테스트 중 문제를 발견하면 수정하는 흐름을 목표로 합니다.
- Claude Code, Codex, OpenCode와 여러 모델 제공자를 연결할 수 있으며, 외부 에이전트가 MCP로 캔버스와 플레이테스트 기능을 사용할 수도 있습니다.
- 플러그인은 도구·패널·프로젝트 유형을 확장하고, 스킬은 픽셀 스타일이나 타격감처럼 반복 작업의 규칙을 추가합니다.
- Phaser, Three.js, React Three Fiber 기반 웹 게임을 시작점으로 권장하며, 공유 링크·커뮤니티·멀티플레이 기능을 연결할 수 있습니다.
- 현재 베타이며 Windows 코드 서명, 모델 연결, 릴리스 텔레메트리와 개인정보 설정을 확인해야 합니다.

## 결론

OhMyGame의 핵심은 “한 줄 프롬프트로 게임이 완성된다”는 약속보다, 게임 제작에 필요한 여러 도구와 검증 단계를 하나의 작업 공간에 연결하려는 시도에 있습니다. AI가 작성한 코드와 생성한 에셋을 바로 플레이 가능한 상태로 확인하고, 문제를 다시 에이전트 작업으로 돌려보내는 루프가 짧아지는 것이 가장 큰 장점입니다.

처음 사용할 때는 작은 웹 게임을 선택하고, 스킬과 플레이테스트 규칙을 먼저 정한 뒤, 이미지·사운드·멀티플레이 기능을 단계적으로 추가하는 편이 안전합니다. 베타 제품인 만큼 자동 생성 결과를 그대로 신뢰하기보다는 게임 실행, 충돌, 저장, 개인정보, 배포 링크를 직접 검증해야 합니다.
