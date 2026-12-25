---
title: "우리동네 맞고 웹 출시기: Godot 4.7로 만든 광고 없는 무료 온라인 맞고"
description: "Godot 4.7.2 싱글 스레드 웹 빌드와 GitHub Pages, Service Worker ETag 캐싱으로 설치·광고 없이 브라우저에서 바로 즐기는 2인 맞고(고스톱) 웹 게임 '우리동네 맞고' 제작 및 배포 기록."
pubDate: 2026-12-26
category: devlog
tags:
  - Godot
  - 웹 게임
  - 맞고
  - 고스톱
  - 우리동네 맞고
  - Devlog
heroImageUrl: "https://go-stop.gyuha.com/og-image.jpg"
source: "https://go-stop.gyuha.com/"
---

Godot 4.7.2로 제작한 **광고 없는 무료 온라인 맞고(고스톱) 웹 게임** **[우리동네 맞고](https://go-stop.gyuha.com/)** 를 GitHub Pages로 공개했습니다. 앱 설치나 회원가입, 전면·배너 광고 없이 PC와 모바일 웹 브라우저에서 바로 2인 전통 맞고를 즐길 수 있습니다.

- 바로 플레이: **[우리동네 맞고 (https://go-stop.gyuha.com/)](https://go-stop.gyuha.com/)**
- 규칙·족보·FAQ: **[우리동네 맞고 게임 안내 및 규칙](https://go-stop.gyuha.com/guide.html)**
- 15단계 도전 상대: **[동네 고수 15인 캐릭터 및 판돈 안내](https://go-stop.gyuha.com/characters.html)**
- 소스 코드: [GitHub — gyuha/go-stop](https://github.com/gyuha/go-stop)

## 1. 게임 특징: 15단계 동네 고수 AI 대결

**우리동네 맞고**는 점당 10원(입장금 1,000원) 입문 방의 `Lv.1 민준`부터 점당 10,000원(입장금 1,500만 원) 최종 보스 `Lv.15 왕언니`까지 총 15명의 동네 고수 AI와 차례대로 맞고 승부를 겨루는 구조입니다.

- **광고 없는 무료 맞고**: 판 사이 흐름을 끊는 팝업·영상·배너 광고와 인앱 결제가 전혀 없습니다.
- **전통 2인 맞고 규칙**: 광(삼광·비삼광·사광·오광), 고도리, 홍단·청단·초단, 쪽·뻑·따닥·판쓸이·흔들기·폭탄, 피박·광박·멍박·고 배수까지 그대로 구현했습니다.
- **PWA 전체 화면 지원**: 모바일 브라우저에서 홈 화면에 추가하면 앱처럼 전체 화면으로 실행됩니다.

## 2. Godot 웹 빌드 & GitHub Pages 배포 포인트

GitHub Pages처럼 `COOP/COEP` 헤더를 직접 붙이기 어려운 정적 호스팅 환경에서도 안정적으로 돌아가도록 싱글 스레드 웹 템플릿으로 내보냈습니다.

1. **자동 빌드 + 브라우저 스모크 테스트**: `main` 브랜치에 push하면 GitHub Actions가 Godot 4.7.2 헤드리스로 웹 빌드를 생성하고, Playwright로 타이틀 부팅 → 로비 진입 → 매치 시작까지 스모크 테스트를 통과한 뒤 배포합니다.
2. **Service Worker + ETag(304) 캐싱**: `index.wasm`(약 39.5MB)과 `index.pck`(약 32.1MB)을 브라우저 Cache Storage에 저장하고 재방문 시 `If-None-Match`로 변경 여부만 확인합니다. 변경이 없으면 `304 Not Modified` 응답 직후 로컬 캐시에서 읽어 두 번째 접속부터는 0.1~0.2초 만에 로딩됩니다.

지금 바로 브라우저에서 **[우리동네 맞고](https://go-stop.gyuha.com/)** 한 판 즐겨보세요!
