# 프로젝트별 프런트엔드 작업 메모

이력서나 포트폴리오를 업데이트할 때 해당 프로젝트의 작업과 근거를 다시 찾기 위한 개인 메모. 이력서에는 지원하는 역할과 맞는 기여 1~2개를 골라 옮긴다. 카사요 모노레포는 2026.12.17 기준으로 정리했다.

기술 스택은 프로젝트에서 사용한 주요 언어·프레임워크·도구를 요약했다. 담당 범위는 각 항목의 작업 내용에 적었다.

## 카사요

2024.12~현재 · 프런트엔드 개발자. 2024.12~2025.02 계약직, 2025.03~ 정직원. 기존 이력과 모노레포 및 개별 저장소의 작업 기록을 함께 참고했다. [이력서 초안](resume-final.md) · [기존 프로젝트 초안](carsayo-projects-draft.md) · [경력 데이터](../src/data/career.ts)

모노레포 근거는 이화진 작성 커밋과 `dev`의 `93e8217c4` 시점 구현을 대조했다. 아래 커밋은 개인 확인용이며, 공개용 사례는 [포트폴리오 초안](carsayo-projects-draft.md#대표-사례)에 정리했다.

### 서비스 통합 모노레포 · 2026.05~

**기술 스택** — TypeScript · React 19 · Next.js 16 · React Native 0.86 · pnpm Workspaces · Turborepo · Vitest · Cypress · GitHub Actions · Docker · AWS S3

- pnpm Workspaces와 Turborepo로 React Native 앱 2개와 Next.js 웹 4개의 빌드·검증 절차를 통합. 디자인 시스템 카탈로그는 내부 도구로 별도 관리.
- 로그인한 고객 앱과 비회원 홈페이지가 서로 다른 API 클라이언트를 쓰면서도 차종·트림·즉시출고 조회 코드를 공유하도록 TanStack Query 훅에 클라이언트를 주입. 인증과 캐시 유효 시간은 호출하는 쪽에서 설정.
- RN 타입 검사와 OTA 호환성 검사를 분리. 제휴 웹의 도메인 패키지 연결과 자산 카탈로그의 개발용 SVG 의존성 때문에 앱 배포가 차단되는 오탐을 수정. 두 앱에서 링크 경로나 의존성 해석 결과가 달라지는 반례도 테스트.

작업 근거 · 초기 구성·조회 훅 `45c1e4969`, `9b7c508bc`, `54980c63f` · 배포 검사 `9588cd842`, `8e2fbf9df`, `8d2588b7d`

#### 면접에서 다시 볼 구현과 테스트

모노레포 루트 기준 경로다. 공개 이력서에는 개인 저장소 경로나 커밋 번호를 싣지 않는다.

| 주제 | 확인할 파일 | 작성 커밋 |
|---|---|---|
| 패키지 의존성·배포 대상 검사 | `scripts/check-workspace-boundaries.mts`, `scripts/ci-workflows.test.ts` | `54980c63f`, `4cac0ec5e` |
| Docker 빌드·딜러 앱 OTA | `apps/web/Dockerfile`, `.github/workflows/ci-cd.yml` | `35e80061f`, `76c9101f1` |
| iOS 빌드·업로드 | `apps/app/scripts/deploy-ios.mjs` | `725be1f52` |
| 워치 연동 | `apps/app/widgets/watchos/TransportWatchApp.swift`, `apps/app/widgets/wear-os/`, `apps/app/src/lib/transport-watch-host.test.tsx` | `ebbf446a1` |
| Android 음성 복구 | `FcmTtsPlaybackService.kt`, `FcmTtsLifecycleTest.kt` | `0e7e1e71c` |
| 앱 복귀·푸시·주문 갱신 | `packages/native/serial-poller.test.ts`, `use-proxy-driving-order-polling.ts` | `a37088fc4`, `fa29eed5e`, `31287ab0a` |
| WebGL·Cypress | `apps/web/src/components/ui/CurvedGallery.tsx`, `apps/web/cypress/e2e/service-content-recovery.cy.ts` | `5d57dd34b` |
| 견적·딜러 알림 E2E | `apps/web/cypress/e2e/quote-request.cy.ts`, `apps/usedcar-dealer-web/cypress/e2e/dealer-alarm.cy.ts` | `c78bd4e4c`, `f8cebd47f` |

### 약관 동의 · 고객·딜러 앱과 웹

**기술 스택** — TypeScript · React Native · Next.js · TanStack Query · Vitest

- 서버가 제공하는 노출 순서와 약관 버전을 기준으로 동의 상태를 관리. 약관이 개정되면 해당 항목만 다시 동의받고, 이전 버전의 응답이 늦게 도착해도 현재 본문을 덮어쓰지 않도록 처리.
- 상담 신청에서 약관이 정상적으로 0건인 경우와 조회 실패를 구분해 실패 시 재시도를 제공. 고객 앱의 광고 수신 설정은 최신 마케팅 약관 동의가 확인돼야 채널을 변경할 수 있도록 구현.

작업 근거 · 버전 변경·조회 실패 `e83c861b6`, `64be7620c` · 알림 설정 `f8cebd47f`, `316ce1c42`

### 디자인 시스템 · Web/RN 공통

**기술 스택** — TypeScript · Next.js 16 · React Native · Tailwind CSS 4(웹) · NativeWind 4(앱) · Figma

- Figma의 색상·타이포그래피·레이아웃을 시맨틱 토큰으로 옮기고 버튼, 선택 항목, 토스트 등 공통 UI를 Web/RN 소비 앱에 적용.
- 이미지·아이콘 원본에서 앱별 자산을 생성하는 흐름을 구축하고, 내부 카탈로그에 공통 컴포넌트의 변형과 미리보기를 정리.
- 대리운전 이용 고객 정보와 이용 내역의 날짜·시간 표시를 웹과 RN 공통 규격으로 통합. 제휴사 브랜드 색과 버튼의 로딩·비활성 상태를 구분해 테마를 적용.

작업 근거 · 모노레포 `5afd0b9ca`, `ccecb9930`, `2e5eeef99`, `31e230da4`, `0ac9fb6dd`, `005b8f525`

### 카사요 사용자 앱 · 신규 React Native

**기술 스택** — TypeScript · React Native 0.86 · Expo SDK 57 · Expo Router · NativeWind · TanStack Query · Zustand · SwiftUI · Kotlin · Compose · EAS Submit

- 내 차 팔기 등록, 딜러 선택, 상태별 거래 상세 및 재견적 흐름을 API에 연결하고 제출 실패·중단 후 복귀를 보완.
- 신차·장기렌트·리스·즉시출고의 차량·옵션·색상 선택과 월 납입금 비교, 회원 상담 신청을 Vehicle API에 연결.
- 버스·지하철 도착 및 경로 조회와 승하차 알림을 연결하고, 휴대폰 위젯과 워치에서 자주 쓰는 경로의 앱 화면으로 진입하도록 구현.
- MY에서 본인이 작성한 리뷰를 마지막 페이지까지 조회해 주문별로 연결. 같은 페이지가 반복되거나 조회에 실패하면 이미 작성한 리뷰를 미작성으로 표시하지 않도록 처리.

작업 근거 · 모노레포 `93e8217c4`, `530eafdd3`, `17794ca6d`, `ebbf446a1`, `5c47286f5`

### 카사요 사용자 앱 · 구 WebView

**기술 스택** — TypeScript · React · Vite · Zustand · React Query · iOS WKWebView · Android WebView · Toss Payments

- 내 차 팔기 5단계 신청을 프런트엔드 단독으로 리뉴얼하고 딜러 경매와 연결. 사진 크롭·압축·업로드와 토스페이먼츠 카드·가상계좌 결제를 구현.
- iOS·Android WebView의 사진 선택·푸시·딥링크 브리지를 유지보수하고 대중교통 안내 음성의 백그라운드 재생과 중단 후 복구를 보완.

작업 근거 · [이력서 초안의 카사요 앱](resume-final.md#카사요-carsayo) · 구 사용자 앱 iOS `2e83621`, Android `2b4733f`

### 카사요 홈페이지 · 차량 복지몰

**기술 스택** — TypeScript · Next.js 16 · React 19 · Tailwind CSS 4 · TanStack Query · Zustand · Zod

- React 홈페이지를 Next.js로 전환하고 반응형 메인 영상, 즉시출고 차량 캐러셀, 빠른 상담 및 Open Graph·JSON-LD 메타데이터를 적용.
- Vehicle API 기반 차량 선택·실시간 견적 작성·공개 견적 열람을 연결하고, 공개 웹의 비회원 상담과 계약사 차량 복지몰의 견적 신청 흐름을 개선.

작업 근거 · 모노레포 `99698310b`, `cec99a67c`, `a383e52c5` · [기존 프로젝트 초안](carsayo-projects-draft.md)

### 카사요 중고차 딜러 · 구 웹

**기술 스택** — TypeScript · Next.js · MUI · React Query · Zustand · React Hook Form · Zod · Toss Payments

- 고객 내 차 팔기와 연결되는 B2B 경매 웹을 구축. PC는 다중 컬럼, 모바일은 단계형 탐색으로 구성.
- 경매 목록 무한 스크롤, 입찰, 낙찰~정산 상태 카드, 증빙 업로드와 폼 검증을 구현하고 경매 필터의 세션 저장을 적용.

작업 근거 · 구 딜러 웹 `726aba5`, `c071927` · [기존 프로젝트 초안](carsayo-projects-draft.md)

### 카사요 중고차 딜러 · 신규 RN 앱과 웹

**기술 스택** — TypeScript · React Native 0.86 / Expo SDK 57(앱) · Next.js 16(웹) · TanStack Query · React Hook Form · Zod

- 웹과 RN의 경매 조회 로직을 공통화. 별도 매입시세 메뉴를 숨기고 차량 상세에서 고객이 등록한 주행거리와 가장 가까운 시세의 기준 거리와 금액을 함께 표시.
- 딜러 앱에서 차량번호 한 번으로 경매장·내 입찰·내 거래를 통합 검색. 공백과 하이픈을 제거한 검색어를 API에 전달하고, 한 목록의 다음 페이지 조회가 실패해도 다른 결과는 유지.
- 다이렉트 거래 단계별 화면과 증빙 처리를 정비하고, 상담 채팅의 재접속 및 읽음 상태 복구를 보완.

작업 근거 · 모노레포 `41fdea8d1`, `b725e69a5`, `fe2134858`, `31411bd75` · 검색·시세 근거 · `fb1e22a02`, `74f7af9a8`, `3837f7ec2`

### 제휴 모빌리티 플랫폼 웹 · 대리운전·대중교통

**기술 스택** — TypeScript · Next.js 16 · Tailwind CSS 4 · TanStack Query · Zustand · Zod

- 지도에서 출발지·도착지·경유지를 선택하는 대리운전 접수에 기업 결제를 연결하고, 배차 실패 시 재호출과 반복 실패 후 전화 접수 흐름을 구현.
- 고객 앱과 제휴 웹의 전화 접수에서 지도에 표시한 위치를 스마트콜에 전달. 위치 권한이 없거나 등록 API가 실패해도 같은 버튼으로 상담원에게 전화할 수 있도록 구현.
- 사용자 RN과 버스 도착정보 표시·알림 복구 규칙을 맞추고, 제휴 호스트를 통해 이동 중 음성 안내를 재생하도록 연결.

작업 근거 · 모노레포 `882f6a083`, `6925e158d`, `fc6b459ac`, `a9e76cff7`, `831f4cae4`

### 법인 직원 초대 웹

**기술 스택** — TypeScript · Next.js 16 · React 19 · Tailwind CSS 4 · TanStack Query

- 법인 직원 초대를 별도 공개 웹으로 분리하고, 초대 링크에서 임직원 코드·SMS 인증·약관 동의·승인 요청까지 이어지는 단계를 구현.
- 인증번호 재발송과 만료, 약관 조회 실패 시 진행을 제어하는 화면을 보완.

작업 근거 · 모노레포 `14751e912`, `3f495b212`

### 인슈어런스 홈페이지 · 보험 복지몰

**기술 스택** — TypeScript · Next.js · MUI · React Query · React Hook Form · Zod · OAuth 2.0

- 신규 프런트엔드를 단독으로 구축. 보험 상담 신청, 본인 확인 후 보험사별 견적 비교, 다단계 약관 동의와 보안 키패드 폼을 구현.
- 제휴 복지몰 OAuth2 토큰 발급·캐시·재시도 흐름과 FAQ 콘텐츠 갱신을 연결.

### 인슈어런스 앱 · 설계사·카매니저

**기술 스택** — TypeScript · Next.js · WebView · Zustand · React Query · React Hook Form · Web Crypto API

- 설계사·카매니저용 하이브리드 앱의 프런트엔드 구축과 업무 화면 리뉴얼을 단독으로 담당. 본인인증 중심에서 아이디·비밀번호 로그인으로 전환하고 세션 흐름을 재구성.
- 정산 계좌 입력에 WebCrypto와 iOS WebView 호환 처리를 적용하고 가입 단계의 본인인증 확인을 보완.

작업 근거 · 설계사 앱 `a10b96f` · [기존 프로젝트 초안](carsayo-projects-draft.md)

### 카사요 관리자

**기술 스택** — 기존 관리자 기준 · TypeScript · React · Vite · MUI · Zustand · React Query · Recharts

- 기존 관리자에서 고객·신청·결제·딜러 등 운영 업무 화면을 유지보수하고 Recharts 대시보드를 구현.
- 신규 백오피스에서 카매니저 등록·관리 화면과 서버 메뉴 데이터를 사용하는 사이드바를 정비.

작업 근거 · 신규 백오피스 `d8a57e3`, `99d8fbf` · [이력서 초안](resume-final.md)

### 인슈어런스 관리자

**기술 스택** — TypeScript · Next.js · Tailwind CSS · Zustand · React Query · FullCalendar · ApexCharts

- 설계사·고객·상담·계약·정산 운영 화면을 개발. 상담 요청별 보험사 견적 비교와 결과지 제공 흐름을 연결.

작업 근거 · 인슈어런스 관리자 `bb1536d` · [이력서 초안](resume-final.md)

## 이전 경력

과거 기간과 기여는 [이력서 초안](resume-final.md)과 [프로젝트 데이터](../src/data/projects.ts) 기준. 아래 수치는 기존 이력서에 기록된 값으로, 이력서에 다시 쓸 때 측정 기준과 원자료를 확인한다.

### LMEDRP · LUVMOM · 2024.06~2024.08

**기술 스택** — JavaScript · JSP · AJAX · MySQL

- 촬영 일정의 일·월 조회, 상태별 표시·필터와 계약 상품·결제 내역 화면을 구현. 다중 파일 청크 업로드에 진행률과 미리보기를 추가.
- 기존 기록상 AJAX 전환 후 페이지 로딩 30% 단축, 청크 적용 후 업로드 시간 50% 단축.

### WE 돌봄이 · 퓨쳐솔루션 · 2024.03~2024.05

**기술 스택** — JavaScript · JSP · Java · Spring · MariaDB

- 환자 건강 정보, 식사·운동 기록, 차트·운동 영상 화면과 소셜 로그인·가입 흐름을 구현.

### 링크오더 · 퓨쳐솔루션 · 2023.08~2024.03

**기술 스택** — JavaScript · JSP · Java · Spring · MariaDB

- 공유 링크로 진입하는 구매 화면에서 댓글 주문을 장바구니로 전환. 상품 목록을 세션에서 불러오고 주문 수량을 표시했으며 점포 등록·직원 관리 화면을 개선.
- 기존 기록상 페이지 로딩 약 3초 → 1.5초. 주문 관련 15% 증가는 완료 건수와 구매 전환율의 구분이 불명확해 원자료 확인 전까지 이력서에서 제외.

### 면세점 사이트 · 퓨쳐솔루션 · 2022.09~2023.07

**기술 스택** — JavaScript · JSP · React · Java · Spring · Oracle

- 입금·결제수단 관리와 프로모션 이력 관리자 화면을 구현하고, 사용자 장바구니에 SessionStorage를 적용.

### 포켓데이터 · 퓨쳐솔루션 · 2022.06~2022.10

**기술 스택** — JavaScript · jQuery → React · Java · Spring · MySQL

- 입찰·지원사업 검색 사이트의 서버와 클라이언트를 분리하고 기존 jQuery 화면과 상태 관리를 React로 전환.

### 너의 운동은 · 퓨쳐솔루션 · 2022.02~2022.05

**기술 스택** — JavaScript · React · Redux · Java · Spring · MySQL

- Redux로 비동기 데이터 흐름을 정리하고 운동 커뮤니티 화면의 공통 컴포넌트와 폴더 구조를 개선.

### Digital Real Trip (DRT) · 퓨쳐솔루션 · 2021.10~2022.09

**기술 스택** — JavaScript · JSP · Java · Spring · MySQL

- 체험 게임 UI를 개편하고 BGM·체험 이미지 LMS·카카오/네이버 로그인을 추가. 스토리 템플릿을 관리자 화면에서 관리하도록 구현.
- 기존 기록상 월간 활성 사용자 20% 증가(GA 기준), 스토리 진행 이탈률 50% → 20%.

### 분양이부장 · 퓨쳐솔루션 · 2021.05~2022.05

**기술 스택** — JavaScript · JSP · Java · Spring · MySQL · 카카오맵 API

- 카카오맵과 공공 API로 분양 정보를 지도·상세 화면에 표시. 문자 인증, 파일 업로드·다운로드, 견적과 수수료 계산을 구현.

### Pleisure · 퓨쳐솔루션 · 2021.05~2022.02

**기술 스택** — JavaScript · JSP · Java · Spring · MySQL

- 코치·팀별 레슨 캘린더와 팀원·레슨 관리 화면을 개발하고 레슨 결제와 카카오톡 링크 공유를 연결.

### KT GiGA Live CMS · A2TEC · 2018.11~2020.01

**기술 스택** — JavaScript · JSP · Java · Spring · 전자정부프레임워크 · PostgreSQL

- VR 콘텐츠와 제공사 관리 화면을 개발·개편하고 웹 접근성을 개선.

## 개인 프로젝트

### Portfolio OS · 2024.10~

**기술 스택** — TypeScript · Next.js 14 · React 18 · Tailwind CSS · Zustand · Framer Motion · Vercel

- Next.js와 Zustand로 드래그·리사이즈·최소화·최대화·포커스를 지원하는 데스크톱형 창과 Dock을 구현.
- 프로젝트 필터·검색·상세 모달을 만들고 프로젝트 데이터를 경력 타임라인과 연결. [프로젝트 데이터](../src/data/projects.ts) · [경력 데이터](../src/data/career.ts)

### 기록해 · 2026.01~

**기술 스택** — TypeScript · React 18 · Vite · Tailwind CSS · Supabase(PostgreSQL, Edge Functions) · Zod · PWA

- React PWA에 일상·독서·시청 기록 UI를 만들고, 기기 공유 메뉴에서 링크를 북마크로 바로 등록하도록 구현.
- 네트워크가 끊긴 상태에서도 변경을 화면에 먼저 반영하고 큐에 쌓인 변경을 재연결 시 동기화. [프로젝트 분석](banya-log-analysis.md)
