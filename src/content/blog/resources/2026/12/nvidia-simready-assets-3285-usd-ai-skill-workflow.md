---
title: 'NVIDIA SimReady Assets: 무료 CC BY 4.0 3D 에셋 3,285종을 AI 코딩 에이전트 스킬로 온디맨드 연동하기'
description: 'Claude Code나 Codex로 3D 게임을 만들 때 매번 코드로 모델을 빚는 대신, Hugging Face에 공개된 NVIDIA SimReady Assets(3,285종, OpenUSD, CC BY 4.0)를 필요한 모델만 선택 다운로드·변환해 쓰는 SKILL.md 파이프라인과 실무 주의점을 정리합니다.'
pubDate: 2026-12-28
category: resources
tags: ["AI 게임 개발", "3D 게임", "게임 에셋", "OpenUSD", "게임 스킬", "워크플로우"]
heroImage: './nvidia-simready-assets-3285-usd-ai-skill-workflow-hero.webp'
source: 'https://x.com/Jackmudr/status/2136735296133734554'
---

![OpenUSD 물리 충돌 와이어프레임에서 PBR 3D 게임 소품으로 변환되어 씬에 배치되는 에셋 파이프라인 대표 이미지](./nvidia-simready-assets-3285-usd-ai-skill-workflow-hero.webp)

Claude Code나 Codex 같은 AI 코딩 에이전트로 3D 게임을 프로토타이핑할 때 가장 먼저 부딪히는 병목은 **에셋 품질과 토큰 낭비**입니다. 의자, 상자, 가전제품, 기계 설비 같은 기본 소품까지 Three.js나 Blender 스크립트로 매번 처음부터 모델링시키면, 토큰은 많이 쓰면서도 결과물은 투박한 원시 도형 조합에 머무르기 쉽습니다.

최근 X([@Jackmudr 포스트](https://x.com/Jackmudr/status/2136735296133734554))에서 이런 문제를 푸는 실전 아이디어가 큰 반향을 얻었습니다. 핵심은 **Hugging Face에 공개된 [NVIDIA SimReady Assets](https://huggingface.co/datasets/nvidia/simready-assets) 데이터셋(3,285종, CC BY 4.0)을 통째로 받지 않고, AI 에이전트가 프로젝트에 필요한 모델만 검색·선택 다운로드·포맷 변환해 씬에 배치하는 재사용 가능한 `SKILL.md`로 묶어 두는 것**입니다.

이 글에서는 실제 Hugging Face API로 확인한 데이터셋의 정확한 구성과 라이선스, 온디맨드 검색·변환 파이프라인 설계, 그리고 게임 엔진(Blender·Three.js·Unity·Godot)에 바로 옮길 때 놓치기 쉬운 실무 체크포인트를 정리합니다.

---

## 1. NVIDIA SimReady Assets 데이터셋 팩트 체크

공식 저장소([nvidia/simready-assets](https://huggingface.co/datasets/nvidia/simready-assets))의 API 메타데이터와 실제 디렉터리 트리를 직접 조회해 확인한 내용은 다음과 같습니다.

| 항목 | 확인된 사실 |
| --- | --- |
| 저장소 위치 | `huggingface.co/datasets/nvidia/simready-assets` (비공개 승인 불필요, `gated: false`) |
| 에셋 수량 | **3,285개** (루트 디렉터리 전수 조회 기준 일치) |
| 저장 용량 | 원문·커뮤니티 안내 기준 전체 파일 합계 **약 506GB** / Hugging Face API 중복 제거 저장량(`usedStorage`) 기준 **약 107.12GB** |
| 기본 포맷 | **OpenUSD** (`.usda` + `payloads/`, `materials/`, `Textures/`) |
| 라이선스 | **CC BY 4.0** (저작자 표시 및 라이선스 고지 준수 시 상업적 이용 가능) |
| 연계 허브 | [SimReady Central](https://huggingface.co/spaces/nvidia/simready-central) (OEM 큐레이션 시뮬레이션 에셋 카탈로그) |

### 어떤 카테고리의 모델이 들어 있나?

원래 Omniverse·Isaac Sim 기반 로보틱스·디지털 트윈·합성 데이터 훈련용으로 구축된 데이터셋인 만큼, 판타지 캐릭터보다는 **현실 기반 현대·산업·일상 프롭(Prop)** 비중이 매우 높습니다. 실제 디렉터리 접두어(prefix)만 살펴봐도 구성이 한눈에 들어옵니다.

- **일상·실내 소품**: `box`, `dishware`, `decor`, `consumable`, `cleaning`, `cookware`, `appliance`(전자레인지, 식기세척기, 선풍기 등), `cabinet`, `computer`, `blinds`
- **자동차·기계 부품**: `bodyPart`, `engineComponent`, `drivetrain`, `coolingSystem`, `brakeSystem`, `electricalSystem`, `airSystem`(컴프레서, 에어필터 등)
- **물류·산업·의료 설비**: `crate`, `container`, `drum`, `equipment`, `Xray_machine`

현대 배경 인디 게임, 공포·생존 게임의 실내 프롭, 공장·창고 시뮬레이터, 정비·물류 타이쿤, 3D 웹 프로토타입에는 바로 투입할 수 있는 실용적인 소품이 대거 포함되어 있습니다.

### 개별 에셋 폴더 내부 구조

실제 샘플 폴더(`appliance_microwave_a01`)를 열어보면 모든 에셋이 표준화된 패키징 규칙을 따릅니다.

```text
appliance_microwave_a01/
├── com.nvidia.simready.packaging.json   # 패키지 ID, CC-BY-4.0 라이선스, SHA-256 해시
├── .metadata/                           # BOM, Conformance, Root USD 메타데이터
└── simready_usd/
    ├── sm_appliance_microwave_a01_01.usda  # 루트 OpenUSD 파일 (Git LFS)
    ├── payloads/                           # 지오메트리·물리 페이로드
    ├── materials/                          # MDL / OpenUSD 재질 정의
    ├── Textures/                           # PBR 텍스처 맵
    ├── .thumbs/                            # 미리보기 썸네일
    └── source_assets/
```

각 패키지 루트에 `com.nvidia.simready.packaging.json`이 일관되게 들어 있기 때문에, AI 에이전트가 스크립트로 에셋별 라이선스·패키지 ID·루트 USD 경로를 자동 수집하고 출처 표기(`ATTRIBUTION.md` 등)를 누락 없이 기록하기에 매우 유리합니다.

---

## 2. 왜 506GB를 통째로 받지 말고 `SKILL.md`로 묶어야 할까?

전체 데이터셋을 로컬에 클론하는 것은 디스크 용량과 네트워크 시간 모두 비효율적입니다. 원문 X 포스트가 제안한 방식의 핵심은 **인덱스(메타데이터)만 먼저 가볍게 캐시하고, 씬에 필요한 소품만 온디맨드로 내려받아 게임 엔진 포맷으로 변환하는 에이전트 스킬**을 만드는 것입니다.

```mermaid
flowchart TD
    A["1. 경량 인덱스 구축<br>HF API로 3,285개 폴더명·카테고리 목록만 캐시"] --> B["2. 자연어 검색 & 선별<br>씬 요구사항에 맞는 에셋 폴더 매칭"]
    B --> C["3. 선택 다운로드 (On-Demand)<br>huggingface_hub allow_patterns로 해당 폴더만 캐시"]
    C --> D["4. 규격 점검 & 포맷 변환<br>Blender CLI로 USD → GLB/FBX 변환 및 스케일·텍스처 정리"]
    D --> E["5. 엔진 배치 & 출처 기록<br>씬 임포트, 콜라이더 설정, CC BY 4.0 크레딧 자동 누적"]

    classDef idx fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef fetch fill:#fff3e0,stroke:#ef6c00,color:#1f1300;
    classDef conv fill:#ede7f6,stroke:#4527a0,color:#1a1033;
    classDef out fill:#e8f5e9,stroke:#2e7d32,color:#0b2410;

    class A,B idx;
    class C fetch;
    class D conv;
    class E out;
```

### 원문 프롬프트 한국어 실전 템플릿

Claude Code나 Codex에 아래 프롬프트를 그대로 전달해 프로젝트용 3D 에셋 관리 스킬을 초기화할 수 있습니다(원문 중국어 프롬프트를 실무 문맥에 맞게 옮긴 버전입니다).

```text
NVIDIA SimReady Assets 공식 데이터셋(https://huggingface.co/datasets/nvidia/simready-assets)을 기반으로
재사용 가능한 3D 에셋 관리 Skill을 구축해 줘.

1. Hugging Face API로 전체 에셋 디렉터리 목록을 읽어 로컬 검색 인덱스(JSON)를 만들고,
   자연어 키워드로 모델을 찾을 수 있게 해 줘.
2. 현재 프로젝트의 씬 요구사항에 맞는 에셋만 선별해 개별 폴더 단위로 다운로드하고,
   로컬 캐시를 확인해 중복 다운로드를 방지해 줘.
3. 내려받은 USD 모델의 실제 치수(단위), 재질, 텍스처, 물리 속성을 점검하고
   프로젝트 대상 엔진(Blender, Three.js, Unity, Godot)에 맞는 포맷(GLB/FBX 등)으로 변환해 줘.
4. 모델 임포트, 씬 배치, 콜라이더 설정, 머티리얼 매핑을 자동화하고
   com.nvidia.simready.packaging.json의 원본 라이선스(CC BY 4.0)와 출처 정보를
   프로젝트의 ATTRIBUTION.md에 자동 기록해 줘.
5. 전체 워크플로우를 재호출 가능한 SKILL.md와 헬퍼 스크립트로 정리한 뒤,
   실제 3D 테스트 씬 하나를 구성해 검증까지 완료해 줘.
```

---

## 3. 바로 써먹는 선택 다운로드 & USD → GLB 변환 스니펫

에이전트가 내부 헬퍼 스크립트로 활용하기 좋은 최소 구현 예시입니다.

### 1) 특정 에셋 폴더만 선택 다운로드 (Python)

`huggingface_hub`의 `snapshot_download`에 `allow_patterns`를 지정하면 3,285개 중 원하는 폴더 하나만 깔끔하게 내려받을 수 있습니다.

```python
from huggingface_hub import snapshot_download

asset_name = "appliance_microwave_a01"

local_dir = snapshot_download(
    repo_id="nvidia/simready-assets",
    repo_type="dataset",
    allow_patterns=[f"{asset_name}/**"],
    local_dir="./assets_cache/simready",
)
print("Downloaded to:", local_dir)
```

### 2) Blender 헤드리스 CLI로 OpenUSD → GLB 변환

Three.js, Godot, 웹 게임 등에서는 OpenUSD(`.usda`)를 직접 읽기보다 `.glb`(glTF 2.0)로 변환하는 편이 훨씬 안정적입니다. Blender 4.x 이상은 OpenUSD 임포트와 glTF 익스포트를 기본 내장하고 있어 헤드리스 배치 변환 스크립트로 묶기 좋습니다.

```python
# convert_usd_to_glb.py
# 실행 예: blender --background --python convert_usd_to_glb.py -- input.usda output.glb
import sys
import bpy

argv = sys.argv[sys.argv.index("--") + 1 :]
usd_path, glb_path = argv[0], argv[1]

bpy.ops.wm.read_factory_settings(use_empty=True)
bpy.ops.wm.usd_import(filepath=usd_path, import_materials=True)
bpy.ops.export_scene.gltf(
    filepath=glb_path,
    export_format="GLB",
    export_materials="EXPORT",
    export_texcoords=True,
    export_normals=True,
)
```

---

## 4. 게임 엔진 도입 전 반드시 확인할 실무 주의점 4가지

SimReady Assets는 품질이 뛰어나지만 **원래 로보틱스·Omniverse 시뮬레이션용**으로 제작된 에셋입니다. 게임 프로젝트에 그대로 투입할 때는 아래 4가지를 스킬의 검증 단계에 반드시 포함해야 합니다.

```mermaid
flowchart TD
    U["SimReady OpenUSD 에셋"] --> C1["머티리얼 확인<br>NVIDIA MDL 셰이더 → 표준 PBR 재매핑"]
    U --> C2["좌표축·스케일 확인<br>cm/m 단위 및 Z-up / Y-up 정렬"]
    U --> C3["성능 예산 점검<br>고폴리곤 데시메이션·LOD·텍스처 리사이즈"]
    U --> C4["CC BY 4.0 크레딧<br>패키지 ID·라이선스 링크 자동 기록"]

    classDef src fill:#e3f2fd,stroke:#1565c0,color:#0d1b2a;
    classDef chk fill:#fff8e1,stroke:#f57f17,color:#1f1500;

    class U src;
    class C1,C2,C3,C4 chk;
```

1. **MDL 머티리얼 호환성**: SimReady 에셋의 재질 중 상당수는 Omniverse용 **NVIDIA MDL** 노드를 참조합니다. Blender나 Godot·Unity로 변환할 때 MDL이 표준 `Principled BSDF` / PBR(BaseColor, Roughness, Metallic, Normal)로 100% 자동 매핑되지 않을 수 있으므로, `Textures/` 폴더의 맵을 기준으로 PBR 슬롯을 재연결하는 폴백 로직을 스킬에 넣어두는 것이 안전합니다.
2. **폴리곤 수와 텍스처 용량(게임 최적화)**: 물리 시뮬레이션용 에셋은 게임용 로우폴리 에셋보다 트라이앵글 수와 텍스처 해상도가 높게 잡혀 있는 경우가 많습니다. 웹(Three.js)이나 모바일 게임에 쓸 때는 변환 단계에서 **Blender Decimate + 텍스처 1K/512 리사이즈 + Draco/KTX2 압축**을 자동화해야 프레임 드랍과 번들 비대화를 막을 수 있습니다.
3. **축 방향과 스케일 정규화**: OpenUSD 스테이지의 `upAxis`(Y-up 또는 Z-up)와 `metersPerUnit`(미터 vs 센티미터) 설정이 엔진 기본값과 다를 수 있습니다. 임포트 후 바운딩 박스 높이(미터 단위)를 로그로 출력해 비정상 스케일(100배 확대/축소)을 자동 보정하는 검사를 두는 편이 좋습니다.
4. **CC BY 4.0 저작자 표시(Attribution) 준수**: 상업적 이용과 수정·재배포가 가능하지만, **원저작자(NVIDIA SimReady Assets), CC BY 4.0 라이선스 링크, 변경 여부**를 게임 크레딧이나 배포 문서에 명시해야 합니다. 에셋을 내려받을 때마다 `com.nvidia.simready.packaging.json`에서 `package_id`와 `license`를 읽어 프로젝트의 `ATTRIBUTION.md`에 자동 누적해 두면 출시 직전에 크레딧을 일일이 뒤지는 수고를 없앨 수 있습니다.

---

## 마무리

AI 코딩 에이전트로 3D 게임을 만들 때 "모델링까지 전부 LLM 코드로 해결하려는 접근"은 빠르게 한계에 부딪힙니다. 반대로 **검증된 오픈 라이선스 3D 라이브러리(NVIDIA SimReady Assets) + 경량 검색 인덱스 + 온디맨드 선택 다운로드 + 자동 변환/출처 기록 `SKILL.md`** 조합은 에이전트가 잘하는 영역(검색, 파이프라인 자동화, 씬 조립)에 집중하게 만들어 프로토타입 품질을 한 단계 끌어올려 줍니다.

현대 실내·공장·창고·차량 소품이 필요한 3D 프로젝트를 준비 중이라면, 먼저 `appliance_microwave_a01` 같은 소품 1~2개만 `snapshot_download`로 내려받아 사용 중인 엔진의 USD/GLB 변환 파이프라인을 테스트해 보시길 권합니다.

### 참고 자료
- 원문 X 포스트: [Jack (@Jackmudr) — NVIDIA SimReady Assets + AI 3D Asset Skill 소개](https://x.com/Jackmudr/status/2136735296133734554)
- 공식 데이터셋: [Hugging Face — nvidia/simready-assets (CC BY 4.0)](https://huggingface.co/datasets/nvidia/simready-assets)
- 공식 카탈로그 허브: [Hugging Face Spaces — NVIDIA SimReady Central](https://huggingface.co/spaces/nvidia/simready-central)
