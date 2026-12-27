---
title: 'Matsynth: 28MB 4K 텍스처를 85KB로 줄이는 Rust 기반 절차적 PBR 재질 라이브러리'
description: 'Threads에서 화제가 된 오픈소스 Rust 라이브러리 Matsynth(xirtus/Matsynth)의 물리 기반 절차적 PBR 생성 구조, 28MB→85KB 스캔 트레이싱(.trace) 원리, 런타임 베이크·성능 트레이드오프와 게임 개발 활용 포인트를 정리합니다.'
pubDate: 2026-12-27
category: graphics-ai
tags: ["게임 그래픽", "PBR", "절차적 생성", "Rust", "오픈소스", "최적화"]
heroImage: './matsynth-rust-procedural-pbr-texture-library-hero.webp'
source: 'https://www.threads.com/@choi.openai/post/DhaduJ3ili8'
---

![수학적 윤곽선과 PBR 레이어가 고해상도 석재 도로와 자연 재질로 합성되는 모습을 표현한 대표 이미지](./matsynth-rust-procedural-pbr-texture-library-hero.webp)

3D 게임의 설치 용량이 수십~수백 GB까지 불어나는 가장 큰 원인 중 하나는 고해상도 PBR(Physically Based Rendering) 텍스처입니다. 최근 Threads([@choi.openai 포스트](https://www.threads.com/@choi.openai/post/DhaduJ3ili8))에서 **28MB 크기의 4K 석재 도로 텍스처를 85KB의 구조 데이터로 대체**한 오픈소스 Rust 라이브러리 **Matsynth**가 소개되며 게임 개발자들 사이에서 주목받고 있습니다.

원문 포스트에서는 수학적 알고리즘과 물리 시뮬레이션으로 고해상도 텍스처를 대체하고 확대 시에도 선명한 디테일을 유지할 수 있다는 점과 함께, **실시간 생성에 필요한 연산 비용과 렌더링 성능은 추가 검증이 필요하다**는 현실적인 지적을 덧붙였습니다. 이 글에서는 공식 GitHub 저장소([xirtus/Matsynth](https://github.com/xirtus/Matsynth))의 실제 소스 구조와 문서를 바탕으로 Matsynth가 정확히 어떤 방식으로 동작하는지, 28MB→85KB 수치가 나온 기능의 정체는 무엇인지, 그리고 실무 게임 파이프라인에서 성능 트레이드오프를 어떻게 풀고 있는지 정리합니다.

---

## 1. Matsynth는 어떤 프로젝트인가?

공식 저장소 기준으로 **Matsynth**는 Andreas Xirtus가 개발 중인 **MPL-2.0 라이선스**의 Rust 라이브러리(`v0.1.0`, Rust Edition 2024)입니다. 저자의 설명에 따르면 핵심 발상은 오디오 분야의 **물리 모델링 신시사이저(Physically Modelled Synth)**와 같습니다.

- 녹음된 피아노 샘플(사진 스캔 텍스처)을 그대로 패키징해 재생하는 대신,
- 현과 울림판이 진동하는 원리(표면이 형성되는 물리 과정)를 수학적으로 시뮬레이션해 결과물을 만들어냅니다.

즉, 나무줄기가 굵어지며 수피가 갈라지는 변형, 낙엽이 쌓이고 부패하는 퇴적 과정, 암석의 절리와 풍화 과정을 코드로 시뮬레이션한 뒤 게임 엔진이 바로 읽을 수 있는 표준 PBR 맵 4종(`albedo`, OpenGL `normal`, `roughness`, `height`/`disp`)으로 베이크(Bake)합니다.

기본 의존성은 이미지 입출력용 `image` 크레이트 하나뿐이며, GPU 가속 베이크가 필요한 경우에만 선택적 피처(`features = ["gpu"]`)로 `wgpu`와 `bytemuck`을 활성화하는 가벼운 구조입니다.

### 공식 README 기준 대표 자연물 4종 비교

저장소에서 공개한 첫 번째 벤치마크는 숲 장면에 쓰이는 자연 표면 4종(`bark_willow`, `forrest_ground_01`, `rock_face_04`, `brown_mud_leaves_01`)을 CC0 Poly Haven 스캔과 비교한 결과입니다.

| 항목 | Poly Haven 사진 스캔 | Matsynth |
| --- | --- | --- |
| 표면 4종 총 용량 | 11.0 MB (1K JPEG 기준) | **92 KB** (Rust 코드 + 피팅 커브) |
| 해상도 | 스캔 해상도 고정 | 자유 지정 (512 ~ 4K 이상, 타일링 지원) |
| 바리에이션 | 스캔당 1종 고정 | 시드(seed)마다 무한 변형 |
| 1024² 4종 생성 시간 | 다운로드 필요 | **약 2.8초** (4 CPU 코어 기준) |

또한 저자는 자체 A/B 평가 도구(`matsynth ab`)로 스캔과 생성 결과의 밝기 스펙트럼 거리를 수치화했습니다(약 2 dB 이하면 스펙트럼이 상당히 근접).

- `mud_leaves`: **1.41 dB**
- `rock_face`: **2.06 dB**
- `bark`: **3.22 dB**
- `forest_floor`: **3.59 dB**

저자가 문서에 솔직하게 명시한 현재 한계도 분명합니다. **숲 원경·중경에서는 실제 스캔과 구분하기 어려울 정도로 자연스럽지만, 팔 길이(arm's length) 초근접 거리에서는 나무껍질 비늘, 풀잎, 암석 절리 등이 아직 합성 티가 난다**고 밝히고 있습니다.

---

## 2. 28MB 4K 석재 도로 → 85KB의 정체: `trace.rs`

Threads 포스트에서 언급된 **"28MB 크기의 4K 석재 도로 텍스처를 85KB 구조 데이터로 대체"**한 사례는 일반 절차적 노이즈 생성이 아니라, Matsynth의 **스캔 트레이싱(`trace.rs`)** 모듈에서 나온 결과입니다.

사진을 벡터 일러스트로 트레이싱하듯, `trace.rs`는 실제 4K 스캔 PBR 맵에서 도로를 이루는 개별 돌(granite setts/cobblestone)의 기하·색상 구조만 추출해 `.trace` 바이너리 파일로 압축합니다.

```mermaid
flowchart TD
    A["4K 석재 도로 PBR 스캔<br>(약 28 MB)"] --> B["개별 돌 윤곽 추출<br>(중심 기준 64방향 거리)"]
    B --> C["배치·기울기 + 2개 색상 메시<br>(돌 영역 / 바닥 메지 영역)"]
    C --> D["돌별 미세 입자 강도 기록"]
    D --> E["구조 데이터 저장<br>(.trace 파일, 약 85 KB)"]

    classDef input fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef proc fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef out fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class A input;
    class B,C,D proc;
    class E out;
```

저장되는 정보는 다음 네 가지로 압축됩니다.

1. **윤곽선(Outline)**: 각 돌의 중심에서 64방향으로 잰 거리
2. **자세(Pose)**: 각 돌이 놓인 위치와 방향
3. **부드러운 색상 메시 2종**: 돌 표면용과 돌 사이 바닥(bed)용
4. **입자(Grain) 강도**: 각 돌의 화강암 결정 거칠기 강도

이렇게 추출하면 1m² 면적의 4K 화강암 포석 스캔(28MB)이 **85KB의 `.trace` 파일**로 줄어듭니다. 단, 저자가 명시한 제약 조건도 뚜렷합니다.

- **손실되는 요소**: 낙엽, 이끼 뭉치 등 '돌'이나 '바닥'으로 분류되지 않는 부가 디테일은 트레이싱 과정에서 사라집니다.
- **적용 대상 한계**: 화면 가로 기준 6~14개 정도의 **깔린 돌(laid stones)**처럼 윤곽이 뚜렷한 구조에만 적합합니다. 나무껍질이나 잔디처럼 명확한 경계선이 없는 재질에는 `trace.rs`를 쓸 수 없습니다.

---

## 3. 실시간 연산 비용과 렌더링 성능은 어떻게 해결할까?

원문 Threads 글에서 짚은 핵심 우려는 **"실시간 생성에 필요한 연산 비용과 렌더링 성능"**입니다. Matsynth 공식 문서를 확인해 보면, 매 프레임 CPU/GPU에서 텍스처를 처음부터 계산하는 단일 방식이 아니라 **목적에 따라 3단계 렌더링 전략**을 분리해 두고 있습니다.

```mermaid
flowchart TD
    T[".trace 구조 데이터<br>(85 KB)"] --> M1["1. Baked (권장)<br>레벨 로딩 시 BC3/BC5/BC1 + 밉맵 베이크"]
    T --> M2["2. Baked + Grain<br>근접 시 미세 입자·날카로운 경계 오버레이"]
    T --> M3["3. Live (trace_look)<br>픽셀마다 셰이더에서 직접 평가"]

    M1 --> R1["런타임 비용: 일반 텍스처와 동일<br>메모리: 표준 압축 텍스처 수준"]
    M2 --> R2["런타임 비용: 근접 영역만 추가 연산<br>화질: 초근접 확대 시에도 선명"]
    M3 --> R3["런타임 비용: 가장 무거움<br>메모리: VRAM 최소, 무한 해상도"]

    classDef src fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef mode fill:#e1f5fe,stroke:#0277bd,color:#082032;
    classDef res fill:#f1f8e9,stroke:#558b2f,color:#14240b;

    class T src;
    class M1,M2,M3 mode;
    class R1,R2,R3 res;
```

1. **Baked 모드 (실무 권장)**: `Press::bake`로 레벨 로딩 시점에 GPU 압축 포맷(**BC3 + BC5 + BC1**)과 전체 밉맵 체인을 생성합니다. 일단 베이크가 끝나면 **렌더링 시점의 프레임 비용은 일반 이미지 텍스처와 완전히 동일**합니다. 배포 패키지 용량(디스크·다운로드 크기)을 줄이는 용도로 가장 현실적입니다.
2. **Baked + Grain 하이브리드 모드**: 텍셀이 화면 픽셀보다 커지는 근접 거리(카메라 바로 앞 몇 걸음 이내)에서만 `Press::grain`으로 만든 작은 입자 텍스처와 날카로운 돌 경계(`trace_grain`, `trace_extra`)를 덮어씁니다. 원경 성능은 유지하면서 초근접 확대 시 뭉개짐을 막는 절충안입니다.
3. **Live 모드 (`trace_look`)**: 텍스처를 굽지 않고 셰이더가 매 픽셀마다 `.trace` 레시피를 직접 계산합니다. VRAM 사용량이 극도로 적고 가장 선명하지만, 프래그먼트 셰이더 부하가 가장 큽니다.

또한 밉맵 단계에서 픽셀보다 작아진 미세 경사(slope)를 **거칠기(roughness)로 자동 변환**해 원경에서도 스페큘러 에일리어싱(반짝임) 없이 자연스러운 광택을 유지하도록 설계되어 있습니다.

---

## 4. 자연물 생성을 넘어선 확장 기능들

공식 저장소를 열어보면 Matsynth는 단순한 노이즈 텍스처 생성기보다 훨씬 넓은 범위를 다루고 있습니다.

### 1) 자동 피팅 프리셋 라이브러리 (`presets/`, `fit.rs`)
저장소에는 Poly Haven CC0 스캔에 자동 피팅된 100종 이상의 `.preset` 파일(수피, 암벽, 지면, 자갈, 포석, 회벽, 아스팔트 등)이 바이너리에 내장되어 있습니다. `fit.rs`는 스캔 이미지를 입력받아 **k-means 색상 팔레트 추출 → 초기 템플릿 선택 → 에지·하이트맵 기반 균열 폭 측정 → 256px 형상 탐색 → 풀 해상도 톤 커브 피팅**의 5단계로 프리셋을 자동 생성합니다.

### 2) UV 없는 3D 볼류메트릭 재질 + WGSL 셰이더 쌍
- **`solid.rs` + `SOLID_WGSL`**: 목재, 벽돌 등 27종 건축 자재를 3D 내부 좌표 함수로 정의합니다. 나무판자의 옆면·절단면·부러진 단면 모두 나이테가 자연스럽게 이어지며, `burn`(그을림), `wet`(젖음), `wear`(마모) 상태를 실시간 매개변수로 제어할 수 있습니다.
- **`earth.rs` + `EARTH_WGSL`**: 깊이(`deep`)에 따라 표토·뿌리·심토·암반이 달라지는 6종 토양 모델. 발자국이나 참호 단면을 표현할 때 유용합니다.
- **`snow.rs` + `SNOW_WGSL`**: 얼음의 광흡수 측정 데이터(Warren & Brandt 2008)를 반영한 눈·얼음 재질과 단결정 반짝임(`glint`).

### 3) 게임플레이 이벤트에 반응하는 동적 지면 (`events.rs`)
차량 타이어 미끄러짐(`Event::TyreSlide`), 발자국, 빗물, 건조 같은 게임 이벤트를 전달하면 Bekker 침하 모델과 부피 보존 바퀴 자국을 시뮬레이션한 뒤, **변경된 32×32 텍셀 타일만 부분 재베이크(partial re-bake)**해 GPU에 업로드합니다.

```rust
use matsynth::events::{Event, Surface};

let mut s = Surface::new("park_dirt", 1024).unwrap();
s.apply(&Event::TyreSlide {
    path: vec![[0.2, 1.0], [2.8, 1.4]],
    width: 0.2,
    load: 3500.0,
    slip: 0.6,
});
s.advance(3.0 * 3600.0); // 3시간 경과(건조 등)

for rect in s.bake() {
    let (albedo_rough, normal) = s.rgba8(rect); // 변경된 사각형 영역만 GPU 업로드
}
```

이 외에도 천장 벽화(`mural.rs`), 고딕 석조 부조(`carve.rs`), 페르시아·터키 카펫(`carpet.rs`), 스테인드글라스(`sketch.rs`, `cartoon.rs`), BVH 기반 오브젝트 전체 베이크(`object.rs`, 섀도우 맵 없는 계절별 `sun-time map` 포함) 등 실험적 모듈이 다수 포함되어 있으며, 저자의 Rust 게임 엔진 생태계([Foreplay](https://github.com/xirtus/Foreplay))의 재질 레이어로 통합되어 있습니다.

---

## 5. 게임 개발자·AI 코딩 에이전트 관점에서의 실무 체크리스트

원문 Threads 글에서는 특히 **"AI 코딩 에이전트로 3D 게임을 제작하는 개발자"**에게 활용을 추천했습니다. 실제로 코드 기반 텍스처 라이브러리는 에이전트 워크플로우와 궁합이 좋은 지점이 명확합니다.

- **텍스트·CLI 친화적 자산 파이프라인**: AI 에이전트가 외부 텍스처 마켓에서 수십 MB짜리 PNG/JPG를 찾고 라이선스를 확인하는 대신, `cargo run --release -- preset pine_bark --size 2048 --out out/`처럼 명령 한 줄로 Poly Haven 명명 규칙(`_diff`, `_nor_gl`, `_rough`, `_disp`)을 따르는 타일링 PBR 맵을 즉시 생성할 수 있습니다.
- **결정론적 시드 관리**: 코드와 시드 숫자만 버전 관리(Git)에 올리면 팀원이나 CI 환경에서 동일한 PBR 텍스처를 재현할 수 있어 저장소 용량(Git LFS 부담)을 크게 줄입니다.

다만 실제 상용 프로젝트 도입 전에 아래 사항은 반드시 확인해야 합니다.

1. **초기 로딩 시간 예산**: 1024² 4종 생성에 4코어 CPU 기준 약 2.8초가 걸립니다. 수십~수백 종의 2K/4K 재질을 게임 실행 시점에 실시간 생성하면 로딩 화면이 길어질 수 있으므로, **설치 후 최초 실행 시 로컬 디스크 캐시에 베이크**하거나 **빌드 파이프라인 단계에서 오프라인 베이크**하는 전략이 안전합니다.
2. **엔진 연동 비용**: Rust 네이티브(`wgpu`, Bevy, 자체 Rust 엔진)에서는 크레이트 의존성으로 바로 통합할 수 있지만, Unity·Unreal·Godot에서는 CLI로 PBR PNG를 오프라인 생성해 임포트하거나, FFI/WGSL 포팅 작업이 별도로 필요합니다.
3. **라이선스(MPL-2.0) 검토**: MPL-2.0은 파일 단위 카피레프트(weak copyleft)입니다. Matsynth 자체 소스 파일을 수정해 배포할 경우 수정된 파일의 소스를 공개해야 하지만, 수정 없이 라이브러리로 링크하거나 생성된 텍스처 결과물을 게임에 포함하는 것은 상용 프로젝트에서도 비교적 유연하게 활용할 수 있습니다(구체적 법률 판단은 프로젝트 정책에 맞춰 검토 필요).
4. **아트 디렉션 적합성**: 스타일라이즈드(카툰·핸드페인팅) 게임이나 초근접 포토리얼 FPS보다는, 절차적 지형·오픈월드 원경/중경 자연물, 웹/모바일/인디 3D 게임처럼 **다운로드 용량 제약이 크고 반복 타일링이 많은 프로젝트**에서 투자 대비 효과가 가장 큽니다.

---

## 마무리

Matsynth는 "고해상도 텍스처를 더 잘 압축하는 이미지 코덱"이 아니라, **재질이 만들어지는 물리 과정과 기하 구조를 코드·레시피로 저장하고 필요할 때 GPU 친화적 PBR 맵으로 굽는 접근**을 보여줍니다. 28MB 4K 석재 스캔을 85KB `.trace` 데이터로 줄이고, 레벨 로딩 시 BC3/BC5/BC1 텍스처로 베이크해 런타임 렌더링 비용을 일반 텍스처 수준으로 맞춘 설계는 용량과 성능 사이의 현실적인 해법으로 참고할 가치가 충분합니다.

Rust 환경이나 AI 코딩 에이전트 기반 3D 프로토타이핑에서 가벼운 PBR 에셋 파이프라인을 찾고 있다면, 먼저 CLI로 내장 프리셋 몇 가지를 생성해 엔진에서 원경·근경 품질과 베이크 시간을 직접 측정해 보시길 권합니다.

### 참고 자료
- 원문 Threads 포스트: [CHOI (@choi.openai) — Matsynth 소개](https://www.threads.com/@choi.openai/post/DhaduJ3ili8)
- 공식 GitHub 저장소: [xirtus/Matsynth (MPL-2.0)](https://github.com/xirtus/Matsynth)
- 연계 엔진 프로젝트: [xirtus/Foreplay](https://github.com/xirtus/Foreplay)
