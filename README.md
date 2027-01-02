# MINJUN KIM

**Mobile Engineer · iOS / React Native · 개발부터 심사·출시·운영까지**

4년 4개월 동안 주로 iOS 앱을 개발했고, 심사·출시·운영까지 맡았습니다. Personal AI(구 SNPLAB)에서 2022.06부터 2026.10까지 MyD iOS 앱과 tbn교통방송 React Native 앱을 만들었고, 국방부 장병e음 앱에는 직접 만든 iOS 모바일 신분증 모듈을 통합했습니다.

2026년에 맡은 B2B 데이터 수집 SDK·인증 서버, 사내 고객 문의 자동 답변(RAG), 사내 CI/CD·배포·모니터링은 제가 설계하거나 조건을 정하고 결과를 검증했고, 구현은 주로 AI 코딩 에이전트가 했습니다. 앱 코드에도 2025년 하반기부터 에이전트를 썼습니다. 고객 문의 자동 답변은 운영에 연결했고, 사내망도 맡았습니다.

포트폴리오: [portfolio.minjunkim-dev.workers.dev](https://portfolio.minjunkim-dev.workers.dev/)

응답 코드 200이나 빌드 통과, 도구의 '성공' 보고가 와도 실제 결과를 한 번 더 확인합니다. 대표 글: [HTTP 200은 배포 성공이 아니다](https://minjunkim-dev.github.io/writing/web-deploy-verify-public-sha256/)

## Production Experience

| Work | Scope | Links |
|---|---|---|
| **MyD** | Swift/iOS · 데이터 거래·본인인증 화면 흐름·데이터 연동 · 2022.06 이후 앱 전체 기준 87개 버전 출시, 심사 제출은 대부분 직접 · iOS 앱 crash-free 세션 99.8%(2026년 7~9월, Crashlytics) | [App Store](https://apps.apple.com/kr/app/id1576612543) · [Google Play](https://play.google.com/store/apps/details?id=io.snplab.myd) |
| **tbn교통방송** | React Native/TypeScript · 공동 개발 중 주력 개발자, 앱 서명·스토어 심사 직접 · 위치를 시도 행정구역 경계로 판정해 방송권역 오판(천안→충북) 수정 · 발주처 실무자와 요구사항·일정 조율(처음에는 PM을 돕다가, PM이 빠진 뒤 전담) · fail-open 강제 업데이트 · 2026-05-28 iOS·Android 정식 출시 | [App Store](https://apps.apple.com/kr/app/id969867489) · [Google Play](https://play.google.com/store/apps/details?id=com.mtelo.tbn) |
| **장병e음 모바일 신분증** | 회사 신분증 솔루션 iOS 코드를 직접 만들어 통합 · DID·VC 발급, 온라인·오프라인 검증 구현, 앱 보안 | [App Store](https://apps.apple.com/kr/app/id6744992032) · [Google Play](https://play.google.com/store/apps/details?id=kr.go.mnd.mosp) |
| **MyD 고객 문의 자동 답변(RAG)** | 사내 · 2026.06–07, 운영 2026.10까지 · Python·FastAPI·bge-m3·ChromaDB·로컬 LLM·n8n · Jira로 들어온 고객 문의에 FAQ 근거로 답하고, 근거가 부족하면 답하지 않고 운영자에게 넘김 · 샘플 FAQ를 실제 FAQ 9개 문서로 바꿔 실제 고객 문의에 적용 | 비공개 |
| **B2B 데이터 수집 SDK·인증 서버** | SDK는 공급 계약 무산으로 고객사 전달 전 중단 · 설계와 결과 검증 담당 · Swift·Kotlin SDK, Node.js·PostgreSQL 인증 서버 · 고객사 영구 API 비밀키가 앱에 들어가지 않는 일회용 토큰 구조 · Android SDK 테스트 간헐 실패 2,400세션 중 15건→0건, 에이전트가 원인을 찾아 고치고, 본인이 같은 조건으로 다시 돌려 확인 | 비공개 |
| **사내 CI/CD·배포** | 2026.07–10, 앱 업무와 병행 · 메모리 부족(OOM)으로 Android CI가 실패해, 컴파일 동시 실행 제한을 CI에만 두도록 조건을 정하고 PR 검사의 release 컴파일 첫 통과를 확인 · CI 서버 디스크 사용률 100%→43%, 디스크가 찰수록 오래된 데이터를 더 일찍 지우는 정리 작업 자동화 · 마이주식 Android CI 빌드 413초→174초(유휴 상태의 이전 Runner vs 캐시 있는 새 Runner) · 웹 프론트 3종 배포를 공개 URL 응답의 SHA-256 일치로 판정, 롤백 추가 · Bitbucket·Jenkins에서 GitLab으로 저장소 8개 이전 | [배포 검증 글](https://minjunkim-dev.github.io/writing/web-deploy-verify-public-sha256/) |
| **사내 모니터링·사내망** | Prometheus·Grafana로 서버 10대·대상 18개 수집, 알림 16개 · 사내망을 OpenVPN에서 Cloudflare WARP(Zero Trust)로 전환 | 비공개 |
| **마이주식** | Flutter·Firebase · 인턴 프로젝트 기술 지원(보안·배포·서버리스 백엔드) · 1.1.0 출시 당일 1.0.0 앱의 가입 실패를 복구하고, 가입 성공을 운영 로그로 확인 · Firebase Functions 통합 테스트 572건 74.5초→약 20초(로컬, 워커 4개) | [App Store](https://apps.apple.com/kr/app/id6805333415) · [Google Play](https://play.google.com/store/apps/details?id=com.personalai.mytalk) · [ONE store](https://m.onestore.co.kr/v2/ko-kr/app/0001009180) |

## Projects

| Project | What | Highlights |
|---|---|---|
| [Runstir](https://github.com/minjunkim-labs/mobile-runtime) | 앱 개발 환경 준비·실행 도구 (Swift 6.2, alpha). alpha는 버전을 고정한 공개 React Native 앱으로 검증. Native 앱 실행·Flutter SDK 준비·macOS GUI는 main에 병합, alpha 검증 전 | 목표·범위와 주요 결정, 결과 검증은 본인, 구현은 주로 AI 코딩 에이전트 · 다른 프로젝트의 개발 서버(Metro)를 재사용해 실패를 성공으로 보고하던 문제 수정 · alpha.4 기준 테스트 482개 · ADR 40건 · Homebrew alpha |
| [smallnext](https://github.com/minjunkim-labs/smallnext) | 큰 목표를 지금 할 수 있는 다음 행동 하나로 바꾸는 플래너 (SwiftUI + Rust API, 미출시) | LLM 생성기·검사기 분리 · 비용 예약·정산 원장 · 생성·검사 전체 시간 중앙값 −16.9%(로컬 CLI, AB/BA 4쌍) |
| queue-lab | LLM 호출처럼 오래 걸리는 작업을 큐에 넣고 워커가 처리하는 서버 실험 (Rust, Redis Streams, 비공개 저장소) | 범위·목표와 주요 선택은 본인, 설계안·구현·측정은 AI 코딩 에이전트 · 접수 응답 p95 26.9\~31.9초→0.97\~1.16ms · 부하 중 워커 `kill -9` 5회(작업 1,000개)에서 접수한 작업 유실 0 · 모두 mock LLM, 한 머신, 5 jobs/s 기준 |
| [repo-baseline](https://github.com/minjunkim-labs/repo-baseline) · [repo-office](https://github.com/minjunkim-labs/repo-office) | 개인 저장소가 함께 따르는 개발 규칙과 도구. repo-office는 이슈 하나를 단계로 나눠 돌려 리뷰까지 끝난 PR로 만든 에이전트 파이프라인 실험(2026.10~11, 보관) | AI가 만든 PR도 다른 컨텍스트 리뷰·필수 CI·머지 큐를 거쳐 병합 · GitHub 저장소 설정을 스크립트로 검사·적용 |
| [Tech Notes](https://minjunkim-dev.github.io/) | 기술 글 4편. 글 속 코드는 글마다 테스트 파일로 두고 CI에서 실행 ([examples](https://github.com/minjunkim-dev/minjunkim-dev.github.io/tree/main/examples)) | 공개 응답 SHA-256 배포 검증 · fail-open 강제 업데이트 · actor 초기화 공유 · ImageIO 다운샘플링 |

## Focus

- **AI:** RAG(사내, 에이전트 구현): Python·FastAPI, bge-m3, ChromaDB, n8n · Claude Code·Codex
- **iOS:** Swift, SwiftUI, UIKit, Swift Concurrency, SwiftPM·XCFramework SDK
- **Cross-platform:** React Native, TypeScript, Kotlin/Android, Flutter·KMP 연동
- **Server:** Node.js, TypeScript(Firebase Functions), Rust(axum·sqlx), PostgreSQL, Firestore
- **CI/CD:** GitLab CI, GitHub Actions, Jenkins, Fastlane
- **Infra & ops:** Linux·Docker(GitLab Runner), AWS(CloudFront·S3 배포, ALB·Route 53은 구성 문서화), NGINX, Prometheus·Grafana, Cloudflare Zero Trust
- **Reliability:** race·timeout·fail-open 설계, 같은 조건 반복 실행으로 수정 결과 확인

## How I Work with AI

AI에게 일을 맡길 때는 지켜야 할 조건을 먼저 정하고, 결과를 반복해서 확인합니다. 사내 답변 서버에는 FAQ 근거가 약하면 답하지 않고 운영자에게 넘긴다는 조건을 정했습니다. 2,400세션 중 15건 실패하던 SDK 테스트는 에이전트가 원인을 찾아 고친 뒤, 제가 같은 2,400세션을 다시 돌려 0건인 것을 확인했습니다. AI가 만든 변경도 사람이 쓴 변경과 같은 테스트·리뷰·CI를 통과해야 병합합니다. 규칙과 도구는 [repo-baseline](https://github.com/minjunkim-labs/repo-baseline)에 공개합니다.

## Links

[Portfolio](https://portfolio.minjunkim-dev.workers.dev/) · [Tech Notes](https://minjunkim-dev.github.io/) · [minjunkim-labs](https://github.com/minjunkim-labs) · [LinkedIn](https://www.linkedin.com/in/minjun-kim-bene-dev/) · [Email](mailto:minjunkim.dev@gmail.com)
