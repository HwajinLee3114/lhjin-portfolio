# 이화진 (LEE HWAJIN) — Frontend Developer

---

## Contact.

**Email** hwajin3114@gmail.com

**Mobile** 010-5224-2677

**Blog** [https://lhjini.tistory.com](https://lhjini.tistory.com/)

**GitHub** [https://github.com/HwajinLee3114](https://github.com/HwajinLee3114)

**Portfolio** [https://lhjin-portfolio.vercel.app](https://lhjin-portfolio.vercel.app/)

---

## Introduction.

**React·Next.js 웹과 React Native 앱을 함께 개발하는 프론트엔드 개발자 이화진입니다.**

카사요에서 고객의 차량 견적 신청과 딜러의 경매·거래 서비스를 개발합니다. 앱 2개와 웹 4개를
모노레포로 통합하고 고객 앱과 홈페이지의 차량 조회·검증 로직을 공유하도록 설계했습니다. 기기별 처리가 필요한 대중교통 기능은 Swift와 Kotlin으로 구현했습니다.

웹에서는 WebGL 갤러리가 화면에 가까워질 때까지 초기화를 미루고, Cypress로 텍스처 업로드 시점과 예상 용량을 검증했습니다.
모바일에서는 백그라운드 음성 안내 복구부터 iOS 빌드·업로드 자동화까지 담당했습니다.

---

## Work Experience.

### 카사요 (Carsayo)

2024.12 ~ 현재

프론트엔드 개발자 | 계약직(주임) → 정직원(대리)

> 신차 장기렌트·리스, 내 차 팔기, 자동차 보험, 사고수리 서비스를 하나의 구조로 연결한 자동차 통합
> 플랫폼

**| 웹·앱 공통 아키텍처 · 2026.05 ~ 현재**

- **모노레포 설계** — React Native 앱 2개와 Next.js 웹 4개를 pnpm Workspaces·Turborepo로 통합하고, 공유 패키지가 앱 코드를 참조하는 변경을 GitHub Actions에서 검사
- **데이터 조회와 인증 분리** — TanStack Query 훅에 서비스별 API 클라이언트를 주입해 로그인 고객과 비회원의 인증 방식은 유지하고 차종·트림·즉시출고 조회 로직을 공유
- **크로스플랫폼 디자인 시스템** — Figma 디자인 토큰을 웹과 앱에 적용하고, 공통 컴포넌트의 상태별 예시를 내부 카탈로그로 제공

**| 크로스플랫폼 앱 개발 · React Native, Expo, iOS, Android**

- **스마트워치 연동** — watchOS(SwiftUI)와 Wear OS(Kotlin·Compose)에서 대중교통 바로가기를 선택하면 휴대폰 앱의 해당 경로로 연결되도록 구현
- **백그라운드 음성 안내** — Android TTS 서비스가 중단됐을 때 유효한 안내만 복구하고, 만료·중지된 안내가 다시 재생되지 않도록 Kotlin 테스트 작성
- **실시간 주문 상태** — 대리운전·탁송 주문의 상태 또는 변경 시각이 바뀌면 상세 정보를 갱신하고, 앱 복귀와 FCM 수신이 겹쳐도 조회 요청이 동시에 실행되지 않도록 공통 폴링 모듈 구현
- **딜러 앱 통합 검색** — 차량번호로 경매장·내 입찰·내 거래를 함께 검색하고, 다른 결과를 유지한 채 조회에 실패한 페이지만 재시도하도록 구현

**| 빌드·배포 자동화**

- **iOS 배포** — 빌드 번호 갱신부터 Expo Prebuild, Xcode 아카이브, IPA 내보내기와 EAS Submit 업로드까지 CLI로 자동화
- **OTA 호환성 검사** — GitHub Actions에서 두 앱의 타입 검사와 네이티브 호환성 검사를 분리하고, 웹 전용 의존성 변경이 앱 배포를 차단하던 오탐을 회귀 테스트로 검증
- **웹 Docker 빌드** — Next.js 웹 3개의 Dockerfile에서 `turbo prune` 결과에 포함된 패치만 남겨 pnpm 설정과 빌드 대상의 불일치를 해소

**| 카사요 앱 · WebView 리뉴얼**

- React, TypeScript, Vite, TailwindCSS, MUI, Zustand, React Query, Toss Payments, Zod

- **내 차 팔기 전체 프로세스 FE 100% 단독 리뉴얼** — 백엔드 개발자와 API 스펙을 협의하여 5단계
  멀티스텝 위저드 재설계, B2B 딜러 웹앱 연동 프론트엔드 개발
- **하이브리드 네이티브 브릿지** 유지보수 및 이슈 대응 — Android WebView / iOS WKWebView 인터페이스,
  네이티브 이미지 피커, FCM 푸시, 딥링크
- **Toss Payments 결제 연동** — 백엔드 개발자와 결제 플로우를 함께 설계하여 카드/가상계좌 결제 및 상태 관리 구현
- **이미지 처리 파이프라인** — CropperJS 크롭 + 클라이언트 사이드 압축 + S3 Presigned URL 업로드
- 앱 전반 FE 이슈 및 버그 수정 주도 (신차 장기렌트/리스, 사고수리, 결제 등 전 영역)

**| 카사요 중고차 딜러 웹 (신규 구축)**

- Next.js, TypeScript, TailwindCSS, MUI, Zustand, React Query, Toss Payments, Recharts, Zod

- **B2B 온라인 경매 플랫폼 신규 프론트엔드 구축** — 내 차 팔기 리뉴얼과 연계하여 딜러용 웹앱 개발
- **PC/모바일 완전 분리 설계** — 디자이너와 디바이스별 UX를 별도 협의하여 PC는 대시보드형 멀티컬럼,
  모바일은 시퀀셜 플로우로 설계. 미들웨어 디바이스 감지 및 /m 경로 자동 리다이렉트
- **경매/입찰 UI** — useInfiniteQuery 무한 스크롤, 실시간 입찰 시스템, 허위입찰 페널티 결제 플로우
- **거래 상태 관리** — 단계별(낙찰→검수→탁송→완료→정산) 카드 컴포넌트, 문서 업로드, Zustand persist
  필터 상태 유지
- **Zod 기반 폼 검증 체계** — 회원가입, 방문 예약, 탁송, 영수증 등 복잡한 폼 스키마, React Hook Form
  연동

**| 인슈어런스 홈페이지 + 복지몰 (신규 구축, FE 100% 단독)**

- Next.js, TypeScript, TailwindCSS, MUI, React Query, Zustand, React Hook Form, Zod

- **신규 프로젝트 프론트엔드 전체 단독 담당** — 기획 반영부터 디자인 시스템, 공통 컴포넌트, 폴더
  구조, 서버 액션 설계까지 일괄 주도. 디자이너와 UI 시안을 협의하며 구현
- **복지몰 OAuth2 연동 서버 액션** 개발 — 복지몰 파트너사별 토큰 발급, 인메모리
  캐싱, 401 리트라이
- **보험 견적 비교 페이지** — 주민번호 앞자리 인증 후 보험사별 견적 비교 테이블, 모바일 핀치 줌/팬
- **SMS 보안 폼** — 백엔드에서 제공한 RSA 공개키를 활용하여 프론트단 암호화 전송 구현, 랜덤 배열
  보안 키패드, 3단계 약관 동의
- **ISR 적용** (300초 revalidation) — Notion CMS 연동 FAQ, 콘텐츠 빌드 없이 갱신

**| 인슈어런스 앱 (신규 구축 + 리뉴얼, FE 단독)**

- Next.js, TypeScript, TailwindCSS, MUI, Zustand, React Query, React Hook Form, Zod

- **보험 설계사/카매니저 전용 하이브리드 앱 신규 구축** — 프로젝트 셋업부터 디자인 시스템, 네이티브
  브릿지 설계까지
- 서비스 프로세스 변경에 따른 **화면/플로우 전면 리뉴얼** 진행
- **정산 계좌 보안 전송** — 백엔드에서 제공한 RSA 공개키로 WebCrypto API 클라이언트 암호화 구현, iOS
  WebView 미지원 환경은 서버 사이드 폴백으로 대응
- **로그인 방식 전환** — 휴대폰 본인인증 → 아이디/패스워드, 세션 흐름 재구성

**| 카사요 홈페이지 · 차량 복지몰**

- Next.js, TypeScript, TailwindCSS, Zustand, React Query, Framer Motion, Zod

- **React에서 Next.js로 전환** — 반응형 홈페이지와 차량 견적 신청 화면을 개발하고 Open Graph·JSON-LD 적용
- **WebGL 렌더링 최적화** — IntersectionObserver로 갤러리가 화면에 가까워질 때 초기화하고, 화면에서 멀어지거나 탭이 숨겨지면 그리기를 중단
- **Cypress E2E** — 375px·1920px 화면에서 갤러리 접근 전 텍스처 업로드 0건, 접근 후 텍스처 6장의 추정 용량 합계 32MiB 이하를 검증하는 테스트 작성
- **오류 복구** — 서비스 소개의 정상 카드는 유지하고 실패한 요청만 재시도하도록 구현해 일부 콘텐츠 오류에도 나머지 정보를 열람할 수 있도록 처리

**| 카사요 관리자**

- React, TypeScript, Vite, TailwindCSS, MUI, Zustand, React Query, Recharts, Zod

- 대시보드, 고객/신청서/결제/마케팅/딜러/보험/복지몰 등 **전체 서비스 통합 관리 어드민** FE 유지보수
  및 기능 추가
- **Recharts 기반 데이터 시각화** 대시보드 개발

**| 인슈어런스 관리자**

- Next.js, TypeScript, TailwindCSS, Zustand, React Query

- 설계사/고객/상담/계약/정산 관리 어드민 FE 개발
- **보험비교 API 연동** — 고객 상담 요청 기반으로 보험사별 견적을 비교하고 금액 결과지를 제공하는 프로세스 구현

**| 개발 프로세스 개선**

- 백엔드 개발자와 네이밍·컴포넌트 분리 기준을 수립하고, 공유 패키지에 Vitest 단위 테스트 도입
- 운영 브랜치 병합 시 배포 대상 변경이 누락되지 않도록 GitHub Actions의 비교 기준을 해당 브랜치의 직전 커밋으로 수정

---

### LUVMOM (럽맘)

2024.06 ~ 2024.08 (3개월)

프론트엔드 개발자, 프리랜서

**| LMEDRP**

- 기존 `context` 방식을 `AJAX`로 변경하여 **페이지 로딩 시간을 30% 단축**
- 다중 파일 업로드 시 **Chunk 방식을 도입**하여 **업로드 시간을 50% 단축**, 프로그레스 바로 진행
  상황 실시간 제공
  ([트러블슈팅](https://lhjini.tistory.com/entry/파일-다중-업로드-Chunk-적용기-대용량-파일-업로드-최적화))
- 중복 코드 제거 및 함수화로 스케줄 캘린더 **로딩 속도 30% 개선**, 유지보수성 향상

**Tech Stack |** `JavaScript`, `JSP`, `MySQL`

---

### 퓨쳐솔루션

2021.05 ~ 2024.05 (3년 1개월)

SW 개발자, 정직원(사원)

**| 포켓 데이터**

- jQuery 기반 프로젝트를 **서버/클라이언트 분리 후 React로 리팩토링** — 상태 관리, 코드 가독성,
  재사용성 향상 및 불필요한 렌더링 최소화

**| 너의 운동은**

- **Redux를 적용한 비동기 데이터 처리**로 데이터 흐름 관리 효율화
- 공통 컴포넌트 구현 및 폴더 구조 개선으로 유지보수성/확장성 향상

**| 링크오더**

- 기존 댓글 주문 방식에서 **장바구니 UI로 전환**하여 상품 수량을 실시간으로 표시
- **세션 기반 장바구니** 구현으로 매번 DB 조회하던 상품 목록을 세션에서 로딩, **페이지 로딩 시간 약
  3초→1.5초로 단축**
- 점포 등록 및 직원 관리 프로세스 개선으로 **운영 효율성 및 배송 처리 속도 20% 향상**

**| Digital Real Trip (DRT)**

- 사용자 페이지 UI/기능 전체 개선 후 **월간 활성 사용자 수 20% 증가** (GA 기준)
- 스토리 게임에 BGM 추가 및 체험 이미지 LMS 발송으로 **스토리 진행 이탈률 50%→20% 개선** (스토리
  완료율 기준)
- 카카오/네이버 SNS 로그인 추가로 사용자 접근성 향상
- 관리자 스토리 템플릿 관리 기능으로 하드코딩 제거 및 성능 개선

**Tech Stack |** `JavaScript`, `JSP`, `React`, `Spring`, `Java`, `MySQL`, `Oracle`, `MariaDB`

---

### A2TEC

2018.11 ~ 2020.01 (1년 4개월)

SW 개발자, 정직원(연구원)

- VR 계열사 및 관리자 콘텐츠 관리 사이트의 **UI/UX 리뉴얼**로 사용자 만족도 향상
- **웹사이트 접근성 개선**

**Tech Stack |** `전자정부프레임워크`, `Java`, `Spring`, `JavaScript`, `JSP`, `PostgreSQL`

---

## Projects.

### Portfolio

2024.10 ~ 진행 중

[https://lhjin-portfolio.vercel.app](https://lhjin-portfolio.vercel.app/)

**Tech Stack |** `Next.js`, `TypeScript`, `TailwindCSS`, `Zustand`, `Framer Motion`, `Supabase`,
`Vercel`

- **데스크탑 OS 시뮬레이터** 형태의 개인 포트폴리오 — 드래그 가능한 윈도우 기반 독창적 UX
- Next.js App Router 파일 기반 라우팅, TailwindCSS 반응형, Framer Motion 스크롤 애니메이션
- Supabase PostgreSQL 기반 방명록, Vercel 자동 배포

---

## Tech Stack.

### | Front-End

주력: `React`, `Next.js`, `React Native`, `Expo`, `TypeScript`, `TailwindCSS`, `Zustand`,
`TanStack Query`

활용: `Expo Router`, `NativeWind`, `MUI`, `React Hook Form`, `Zod`, `Framer Motion`, `Vite`

경험: `Styled-components`, `Redux`, `JavaScript (ES6+)`

### | Mobile · 네이티브 연동

Swift·SwiftUI·WatchConnectivity(watchOS), Kotlin·Compose(Wear OS), Android TTS, FCM, WebView

### | Testing

Vitest 단위·컴포넌트 테스트, Cypress E2E, Android 음성 안내 생명주기 테스트

### | Back-End

경험: `Java`, `Spring`, `Supabase`

### | Database

`MySQL`, `MariaDB`, `Oracle`, `PostgreSQL`

### | DevOps

GitHub Actions, Docker, pnpm Workspaces, Turborepo, Expo OTA, EAS Submit, Vercel, Netlify

AWS S3 기반 OTA 배포 워크플로 연동

### | Tools

`GitHub`, `GitLab`, `Figma`, `Notion`, `Jira`, `Slack`, `Postman`

---

## Educations.

2021.01 ~ 2021.08 : 학점은행제 / 컴퓨터공학 졸업

2020.07 ~ 2021.01 : 예담 직업전문 학원(대구) / Java 개발자 양성 과정 수료

2016.02 ~ 2019.02 : 영남이공대(대구) / 컴퓨터정보과 졸업

2013.03 ~ 2016.02 : 남산고등학교(대구) / 이과 졸업

---

## Certifications.

2020.11 정보처리 산업기사

---

## Activities.

2024.11 ~ 2025.01 : 유데미 러닝크루 리더 1기 — TypeScript/Next.js 스터디 리더
