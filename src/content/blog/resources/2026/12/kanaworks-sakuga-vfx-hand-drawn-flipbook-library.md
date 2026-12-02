---
title: "KanaWorks SAKUGA VFX: 손그림풍 게임 이펙트를 플립북으로 연결하는 무료 라이브러리"
description: "90개의 원소·형태별 플립북 VFX와 카탈로그 기반 효과 조합을 Unity 6 URP, Godot 4.3+, 웹 게임에 적용하는 방법과 라이선스 조건을 정리합니다."
pubDate: 2026-12-02
category: resources
tags: ["게임 이펙트", "VFX", "Unity", "Godot", "웹 게임", "게임 에셋"]
heroImage: "./kanaworks-sakuga-vfx-hand-drawn-flipbook-library-hero.webp"
source: "https://github.com/kanaworksai-hue/kanaworks-sakuga-vfx"
---

![얼음, 불, 번개, 바람 손그림풍 이펙트와 플립북 프레임을 보여 주는 대표 이미지](./kanaworks-sakuga-vfx-hand-drawn-flipbook-library-hero.webp)

게임 프로토타입에서 가장 빨리 눈에 띄는 부분은 공격이 맞는 순간의 시각 효과입니다. 하지만 직접 만든 플립북은 프레임 제작, 피벗 설정, 투명 영역 처리, 루프 타이밍, 엔진별 임포트까지 손이 많이 갑니다.

`kanaworksai-hue/kanaworks-sakuga-vfx`는 이 문제를 손그림풍 애니메이션 게임 이펙트 라이브러리로 풀어낸 저장소입니다. 불, 물, 번개, 바람, 독, 어둠, 얼음, 빛, 바위의 효과를 플립북 스프라이트 시트와 메타데이터로 제공하며, Unity 6 URP·Godot 4.3+·Canvas2D 웹 플레이어에 바로 연결할 수 있습니다.

<!--more-->

## Sources

- [KanaWorks SAKUGA VFX 공식 저장소](https://github.com/kanaworksai-hue/kanaworks-sakuga-vfx)
- [한국어 README](https://github.com/kanaworksai-hue/kanaworks-sakuga-vfx/blob/main/README.ko.md)
- [라이선스 원문과 번역](https://github.com/kanaworksai-hue/kanaworks-sakuga-vfx/blob/main/LICENSE.md)

## 90개 효과를 카탈로그로 찾는 구조

저장소의 `catalog.json`에는 버전 1.0.0 기준 90개 공개 효과가 등록되어 있습니다. 불·물·번개·바람·독·어둠·얼음·빛·바위가 각각 10개씩 있으며, `impact`, `projectile`, `cast`, `aura`, `shield`, `slash`, `column`, `area` 같은 형태로 나뉩니다. `vortex`, `strike`, `buff`, `beam`도 별도 카테고리로 포함됩니다.

각 효과는 단순한 이미지 파일이 아닙니다. 플립북 JSON에는 그리드, 프레임 수, FPS, 루프 여부, 피벗, 블렌드 방식, 월드 크기와 재생 시간이 기록됩니다. 레시피에는 효과의 용도, 배치 방향, 접촉 프레임, 플래시·링·스파크·연기·데칼·빛·카메라 흔들림·히트스톱·사운드 같은 보조 레이어가 연결됩니다.

```mermaid
flowchart TD
    A[게임 상황<br>얼음 화살이 적에게 적중] --> B[카탈로그 검색]
    B --> C[얼음 캐스트]
    B --> D[얼음 발사체]
    B --> E[얼음 충돌]
    C --> F[시간축으로 조합]
    D --> F
    E --> F
    F --> G[플래시·링·스파크·사운드·히트스톱]
    G --> H[엔진별 재생]

    classDef input fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef search fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef effect fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef layer fill:#FDECEF,stroke:#C2416C,color:#4A1728
    classDef output fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A input
    class B search
    class C,D,E effect
    class F,G layer
    class H output
```

저장소의 CLI는 자연어 요청을 효과 ID로 바꿉니다.

```sh
python tools/sakuga.py suggest "ice arrow hitting a slime"
```

실제 저장소의 예시 결과는 `ice_charge_01 -> ice_projectile_02 -> ice_impact_01` 체인입니다. `--json`을 붙이면 자동화 도구가 결과 ID, 점수, 형태, 스타일, 사용 사례를 구조화된 데이터로 받을 수 있습니다.

## 플립북 파일과 레시피를 함께 사용하기

각 효과 폴더에는 보통 다음 요소가 들어 있습니다.

- `<id>.png`: 투명 배경 플립북 스프라이트 시트
- `<id>.flipbook.json`: 그리드, 프레임, FPS, 피벗, 루프와 블렌드 정보
- `preview.webp`: 갤러리에서 확인하는 미리보기

예를 들어 `fire_impact_01`은 8×8 그리드의 충돌 효과로 사용할 수 있습니다. 다른 엔진에서는 JSON의 `grid`를 읽고 셀을 왼쪽에서 오른쪽, 위에서 아래 순서로 재생하면 됩니다. `contact_frame`에 맞춰 피해 판정 후속 연출, 사운드, 카메라 흔들림을 실행하는 방식입니다.

레시피를 지원하는 통합 플레이어를 사용하면 이 작업을 더 확장할 수 있습니다. Unity 패키지는 `<id>_fx.prefab`을 만들고, Godot 애드온은 `SakugaEffect3D`를 제공하며, 웹의 `sakuga-fx.js`는 캔버스에서 레이어드 이펙트를 재생합니다.

```mermaid
flowchart LR
    A[flipbook.json<br>프레임·피벗·루프] --> C[레이어드 이펙트 런타임]
    B[catalog recipe<br>접촉 프레임·보조 레이어] --> C
    C --> D[Unity 6 URP<br>Prefab·Shader]
    C --> E[Godot 4.3+<br>Effect3D·SpriteFrames]
    C --> F[Web Canvas2D<br>무의존 플레이어]
    C --> G[기타 엔진<br>직접 플립북 재생]

    classDef data fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef runtime fill:#F3E8FF,stroke:#8B5CF6,color:#2E1065
    classDef engine fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    class A,B data
    class C runtime
    class D,E,F,G engine
```

## Unity 6 URP에 적용하기

Unity용 릴리스를 프로젝트 폴더에 압축 해제하면 `Packages/com.kanaworks.sakuga-vfx/`와 `Assets/KanaWorksSakugaVFX/Flipbooks/`가 추가됩니다. Unity는 시트를 임포트하고 효과별 프리팹을 만들며, 데모 씬은 `Tools > KanaWorks SAKUGA VFX > Build demo scene`에서 생성할 수 있습니다.

단일 충돌 효과는 `SakugaFlipbook.Spawn`으로 재생합니다.

```csharp
public SakugaFlipbook fireHit;

SakugaFlipbook.Spawn(
    fireHit,
    hitPoint,
    Quaternion.identity
);
```

레시피 기반 API를 사용하면 캐스트·이동·충돌을 묶을 수 있습니다.

```csharp
SakugaFX.Cast(
    "ice_projectile_02",
    hand.position,
    slime,
    p => slime.Damage(10)
);
```

셰이더는 알파 블렌드와 가산 블렌드, 카메라 방향 빌보드와 직립 빌보드, HDR 틴트를 지원합니다. URP에서 소프트 파티클 페이드를 사용하려면 URP 에셋의 Depth Texture를 켜야 하며, 바닥 데칼은 충돌 위치에서 아래로 레이를 쏴 지면을 찾습니다.

## Godot와 웹에서는 어떻게 연결할까

Godot용 릴리스는 `addons/kanaworks_sakuga_vfx/`와 데모 프로젝트를 추가합니다. 각 효과의 `.tres`는 일반 `SpriteFrames`이므로 `AnimatedSprite2D`에도 활용할 수 있고, 2D·3D 플레이어가 각각 제공됩니다.

```gdscript
const FIRE_HIT := preload(
    "res://addons/kanaworks_sakuga_vfx/flipbooks/fire/fire_impact_01/fire_impact_01.tres"
)

SakugaFlipbook2D.spawn(FIRE_HIT, self, hit_position)
SakugaFlipbook3D.spawn(FIRE_HIT, self, hit_point)
```

웹 플레이어는 외부 의존성 없이 Canvas2D에서 동작하며 `load`, `Flipbook`, `update`, `draw`, `mount` API를 제공합니다. PixiJS와 Phaser 3, Three.js 예제도 있지만 플레이어 자체는 캔버스 API를 중심으로 동작합니다.

```js
import { load, mount } from './web/sakuga-player.js';

const canvas = document.querySelector('#fx');
mount(canvas, await load(
  './assets/fire/fire_impact_01/fire_impact_01.flipbook.json'
));
```

어떤 엔진을 사용하더라도 `.flipbook.json`의 `grid`, `frames`, `fps`, `loop`, `blend`, `pivot`을 읽으면 기본 재생기를 만들 수 있습니다. 즉 Unity와 Godot 통합 패키지를 쓰지 않는 엔진도 원본 PNG와 메타데이터를 직접 사용할 수 있습니다.

## 라이선스에서 반드시 확인할 조건

이 저장소는 코드와 에셋의 라이선스가 다릅니다. `tools/`, `unity/`, `godot/`, `web/`, 테스트 코드는 MIT 라이선스지만, 플립북 이미지와 미리보기·데이터 파일은 **KanaWorks_AI VFX Asset License 1.0**의 적용을 받습니다. 따라서 “MIT 라이브러리”로 이해하면 안 됩니다.

에셋 라이선스의 핵심 조건은 다음과 같습니다.

- 직전 회계연도와 관계사를 합산한 연간 총수입이 미화 100만 달러 미만인 개인·기업은 개인·비영리·상업적 이용을 포함해 무료로 사용할 수 있습니다.
- 모든 사용에는 `VFX: KanaWorks_AI (@KanaWorks_AI)` 크레딧이 필요합니다.
- 자신의 게임 안에서 색상 변경, 타이밍 조정, 자르기, 합성 등의 수정은 허용됩니다.
- 에셋 자체를 그대로 또는 가볍게 수정해 에셋 팩으로 재배포·판매할 수 없습니다.
- 연간 총수입이 미화 100만 달러 이상이면 사용 전에 별도 라이선스를 받아야 합니다.

```mermaid
flowchart TD
    A[KanaWorks 에셋 사용] --> B{연간 총수입<br>100만 USD 미만?}
    B -->|예| C[무료 사용 가능]
    B -->|아니오| D[사용 전 별도 라이선스 문의]
    C --> E[크레딧 표기]
    E --> F{자신의 게임에 포함?}
    F -->|예| G[수정·배포·판매 가능]
    F -->|아니오, 에셋 팩 재판매| H[금지]

    classDef start fill:#E8F1FF,stroke:#4B78B8,color:#172B4D
    classDef decision fill:#FFF4E5,stroke:#D97706,color:#4A2500
    classDef allowed fill:#E8F8F0,stroke:#3C9A6E,color:#123524
    classDef blocked fill:#FDECEF,stroke:#C2416C,color:#4A1728
    class A start
    class B,F decision
    class C,E,G allowed
    class D,H blocked
```

## 핵심 요약

- KanaWorks SAKUGA VFX는 9개 원소와 여러 효과 형태를 합친 90개 플립북 VFX를 제공합니다.
- 각 효과는 PNG 시트와 `.flipbook.json`으로 구성되며, 카탈로그 레시피는 캐스트·발사체·충돌과 보조 레이어를 연결합니다.
- Unity 6 URP, Godot 4.3+, Canvas2D 웹 플레이어를 공식 경로로 제공하고, 다른 엔진도 메타데이터를 직접 읽어 사용할 수 있습니다.
- `python tools/sakuga.py suggest`로 자연어 상황을 효과 ID와 연출 체인으로 바꿀 수 있습니다.
- 에셋은 MIT가 아니라 별도 VFX Asset License를 따르며, 연간 총수입 기준과 크레딧 표기, 에셋 팩 재배포 금지 조건을 확인해야 합니다.

## 결론

KanaWorks SAKUGA VFX의 장점은 단순히 많은 스프라이트를 모아 둔 데 있지 않습니다. 효과 ID, 프레임 메타데이터, 접촉 시점, 보조 레이어, 엔진별 런타임을 함께 제공해 “공격이 맞는 순간”을 재사용 가능한 데이터 구조로 만든 점이 핵심입니다.

프로토타입이나 게임잼에서는 `suggest`로 먼저 효과 체인을 찾고, Unity·Godot 프로젝트에서는 제공되는 통합 런타임을 사용하는 방식이 가장 빠릅니다. 다만 실제 프로젝트에 넣기 전에는 반드시 에셋 라이선스의 수입 기준과 크레딧 요구사항을 확인해야 합니다.
