---
title: 'Claude 3D 게임 퀄리티를 바꾸는 7단계 시각 자가 검증·서브에이전트 리뷰 프롬프트'
description: '같은 Three.js 3D 게임 요청이라도 6분 만에 끝나는 투박한 프로토타입과 1시간 동안 스스로 스크린샷을 점검·개선한 결과물의 차이를 만드는 Anthropic 연구원식 7단계 자가 검증 및 독립 서브에이전트 리뷰 프롬프트와 실무 활용법을 정리합니다.'
pubDate: 2026-12-28
category: graphics-ai
tags: ["AI 게임 개발", "Claude Code", "Three.js", "프로토타이핑", "멀티 에이전트", "워크플로우"]
heroImage: './claude-3d-game-visual-self-critique-subagent-prompt-hero.webp'
source: 'https://x.com/Tanghulu188/status/2136975354321412595'
---

![초기 저폴리곤 프로토타입에서 반복 시각 검증을 거쳐 완성도 높은 밤 설산 마을 3D 주행 씬으로 발전하는 과정을 표현한 대표 이미지](./claude-3d-game-visual-self-critique-subagent-prompt-hero.webp)

같은 Claude 모델에 같은 3D 게임 아이디어를 넣어도, 어떤 개발자는 조명과 분위기가 살아 있는 데모를 뽑아내는 반면 어떤 개발자는 단순한 큐브·원뿔 조합의 프로토타입에서 멈추곤 합니다. 최근 X([@Tanghulu188](https://x.com/Tanghulu188/status/2136975354321412595), 원문 [@Voxyz_ai](https://x.com/voxyz_ai/status/2136507271966564771))에서 화제가 된 비교 사례는 이 격차가 모델 성능보다 **에이전트가 '완료'를 정의하는 기준과 검증 루프 설계**에서 나온다는 점을 선명하게 보여줍니다.

두 테스트 모두 완전히 동일한 한 줄 요청으로 시작했습니다.

> *"Three.js로 작은 브라우저 게임을 만들어 줘: 밤에 눈 덮인 산간 마을을 작은 자동차로 운전하는 게임이야."*

- **기본 프롬프트만 입력했을 때**: Claude는 6분도 채 걸리지 않아 한 번에 코드를 작성하고 작업을 종료했습니다. 작동은 하지만 단순한 도형과 단조로운 조명 수준의 초안이었습니다.
- **자가 검증·서브에이전트 리뷰 지침을 뒤에 덧붙였을 때**: Claude는 약 1시간 동안 스스로 화면을 렌더링해 스크린샷을 찍고, 확대해서 어색한 부분을 찾고, 수정 후 다시 검증하며 완전히 다른 수준의 3D 씬을 완성했습니다.

이 글에서는 Anthropic 연구원들이 3D 작업에 자주 덧붙이는 것으로 소개된 원문 프롬프트(영어 원문 및 한국어 실전판)를 정리하고, 왜 이 구조가 실제로 먹히는지, 그리고 Claude Code·Codex 같은 에이전트 환경에서 토큰 낭비 없이 이 루프를 제대로 굴리기 위한 사전 세팅을 정리합니다.

---

## 1. 바로 복사해 쓰는 3D·게임 품질 끌어올리기 프롬프트

원문([@Voxyz_ai](https://x.com/voxyz_ai/status/2136507271966564771))에 공유된 영어 원본과, 한국어 프로젝트에서 게임·3D 씬·인터랙티브 웹 요구사항 뒤에 그대로 붙일 수 있는 한국어 실전 버전입니다.

### 한국어 실전 템플릿 (요구사항 뒤에 추가)

```text
최종 결과물은 이 분야를 업으로 삼는 전문가가 보아도 감탄할 수준의 완성도를 목표로 해 줘.
시간은 충분하니 서두르지 말고, 내가 중간에 질문에 답할 수 없으므로 합리적인 크리에이티브 결정은 스스로 내려 줘.

1. 시작 전에 실제 세계의 레퍼런스를 먼저 조사하고, 끝까지 동작하는 러프한 초기 버전을 빠르게 완성해 줘.
2. 전체 작업 시간의 대부분을 결과물을 직접 눈으로 확인하고 개선하는 데 써 줘. 실제 화면을 렌더링하고 확대해서 디테일을 점검하며 레퍼런스와 하나씩 비교해 줘.
3. 연속 프레임에서 깜빡임(flicker), 어색한 움직임, 부자연스러운 물리가 없는지 확인해 줘. 인터랙티브 작품이라면 실제 플레이어처럼 직접 조작하고 체험해 봐.
4. 현재 화면에서 전체 퀄리티를 가장 크게 깎아먹는 요소부터 우선 수정하고 다시 확인해 줘. 배경의 어색한 나무 한 그루나 부자연스러운 수면 같은 작은 디테일도 넘기지 마.
5. 몇 차례 수정해도 어색한 파트는 미련 없이 버리고 처음부터 다시 만들어도 괜찮아.
6. 스스로 완성했다고 생각되는 시점을 '1차 초안(First Draft)'으로 간주해 줘. 새로운 독립 서브에이전트를 호출해 까다로운 전문가 시선으로 프레임을 비평하게 한 뒤, 그 피드백을 반영해 한 번 더 전면 개선 패스를 돌려 줘.
7. 작업 중에는 빠른 프리뷰로 반복하되, 최종 고해상도 렌더(또는 최종 빌드 확인)에 충분한 시간을 배정해 줘. 전달 직전에 최종 버전을 다시 점검하고, 여전히 아쉬운 점과 직접 검증하지 못한 부분을 솔직하게 알려 줘.
```

### 영어 원본 프롬프트 (`@Voxyz_ai` 공유본)

```text
I want this to be at the level of quality where someone who does this for a living would be impressed. You have as many hours as you need and I'd like you to take your time. I won't be around to answer questions so make the creative calls yourself.

Start by studying references of the real thing and get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and compare it to your references. Check back-to-back frames for flicker and strange motion. If it's interactive, play with it like I would. Fix whatever looks worst and then look again.

I'll notice small details like if one tree or the water in the background looks fake. If something still looks off after a few tweaks, it's fine to throw it out and rebuild it.

When you think you're done, treat that as your first draft. Have a fresh subagent critique the frames like a picky expert would and then take another full pass.

Use quick previews while you work and leave enough time for a really sharp final render. Look over that final version too and tell me what's still weak or what you couldn't check.
```

---

## 2. 왜 이 프롬프트 하나가 6분짜리 초안을 1시간짜리 폴리싱으로 바꿀까?

이 프롬프트가 잘 작동하는 이유는 "열심히 해 줘" 같은 추상적 격려가 아니라, **LLM 에이전트의 기본 행동 편향 4가지를 정확히 역전시키는 제약 조건**을 걸기 때문입니다.

```mermaid
flowchart TD
    A["1. 레퍼런스 조사 + 러프 MVP<br>(끝까지 동작하는 초안 확보)"] --> B["2. 헤드리스 렌더 & 줌인 점검<br>(연속 프레임 깜빡임·물리·직접 조작)"]
    B --> C["3. 최악의 결함 우선 수정<br>(안 풀리면 과감히 폐기 후 재작성)"]
    C -->|"품질 기준 미달"| B
    C -->|"본인 기준 완료 = 1차 초안"| D["4. 새 서브에이전트 독립 비평<br>(확증 편향 없는 전문가 시각 리뷰)"]
    D --> E["5. 전면 폴리싱 패스 + 최종 점검<br>(남은 약점·미검증 항목 명시 후 전달)"]

    classDef init fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef loop fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef review fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef done fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class A init;
    class B,C loop;
    class D review;
    class E done;
```

1. **조기 종료(Premature Stopping) 차단**: 코딩 에이전트는 기본적으로 "에러 없이 첫 화면이 뜨면 완료"로 판단하는 경향이 강합니다. *"완성했다고 생각하는 시점을 1차 초안으로 취급하라"*는 문장이 기본 종료 조건을 강제로 재정의합니다.
2. **확증 편향(Confirmation Bias) 제거 — Fresh Subagent**: 같은 컨텍스트에서 코드를 30분 이상 짠 에이전트는 자신이 만든 결과물의 결함에 무뎌집니다. 기존 대화 맥락이 전혀 없는 **새 서브에이전트**에 렌더링 프레임만 넘겨 비평시키면, 처음 보는 제3자 눈높이에서 조명·비율·클리핑·UI 가독성 문제를 훨씬 냉정하게 짚어냅니다.
3. **매몰 비용(Sunk Cost) 해제**: *"몇 번 고쳐도 이상하면 버리고 다시 짜라"*는 허가가 없으면 에이전트는 망가진 지오메트리나 셰이더에 패치를 덧대다가 코드를 더 꼬이게 만듭니다.
4. **자가 보고 강제**: 마지막에 *"여전히 약한 부분과 확인하지 못한 부분"*을 적게 하면, 에이전트가 실제로 확인하지 않은 기능을 "완벽하게 구현했다"고 과장하는 환각을 크게 줄일 수 있습니다.

---

## 3. 주의: 프롬프트만 붙인다고 자동으로 스크린샷을 보지 않는다

이 프롬프트를 게임 개발에 적용할 때 가장 흔한 실패 원인은 **에이전트에게 '눈(시각 도구)'이 없는 상태에서 텍스트 프롬프트만 던지는 것**입니다.

일반 채팅 UI나 브라우저 자동화 도구가 없는 터미널에서는 Claude가 "화면을 렌더링하고 확대해서 확인하라"는 지시를 실행할 수 없어 코드만 읽고 추측으로 수정하게 됩니다. 이 프롬프트의 효과를 100% 끌어내려면 **아래 3가지 환경 조건**이 함께 갖춰져 있어야 합니다.

- **헤드리스 브라우저 / 오프스크린 캡처 도구**: Three.js·웹 게임이라면 Playwright MCP, `agent-browser`, 또는 헤드리스 Chromium 스크립트로 특정 카메라 각도·연속 프레임 PNG를 자동 저장하고 이미지 읽기 도구로 직접 볼 수 있어야 합니다. (Unity는 `-batchmode`, Godot 4는 `--write-movie`, Blender는 `blender -b`가 같은 역할을 합니다.)
- **멀티 서브에이전트 지원 런타임**: Claude Code처럼 독립 컨텍스트의 서브에이전트를 호출해 스크린샷 리뷰를 맡길 수 있는 환경이어야 6번 단계가 제 역할을 합니다.
- **토큰·시간 예산 설정**: 6분 원샷 대비 1시간 자율 루프는 당연히 훨씬 많은 토큰과 API 비용을 소모합니다. 작은 UI 버그 수정에 매번 붙이기보다, **핵심 프로토타입의 비주얼 폴리싱, 보스전 씬 연출, 셰이더·조명 룩뎁(Lookdev)**처럼 시각 완성도가 중요한 마일스톤에 선택적으로 적용하는 편이 효율적입니다.

---

## 마무리

AI로 만든 게임이 "그럴듯한 장난감"에 머무는 이유는 AI가 코드를 못 짜서가 아니라, **사람 개발자가 하던 '직접 실행해 보고, 못생긴 곳을 찾고, 고치고, 동료에게 피드백 받는 과정'을 프롬프트에 넣지 않았기 때문**인 경우가 많습니다.

다음에 Three.js나 게임 엔진으로 3D 씬을 뽑을 때는 요구사항을 길게 늘이기보다, **헤드리스 스크린샷 캡처 도구 + "완성 시점을 1차 초안으로 보고 새 서브에이전트에게 비평받기" 루프**를 함께 붙여 결과물 차이를 직접 확인해 보시길 권합니다.

### 참고 자료
- 원문 X 포스트 (중국어 소개): [夏木GROW (@Tanghulu188)](https://x.com/Tanghulu188/status/2136975354321412595)
- 원문 X 포스트 (영어 원본 프롬프트): [Vox (@Voxyz_ai)](https://x.com/voxyz_ai/status/2136507271966564771)
