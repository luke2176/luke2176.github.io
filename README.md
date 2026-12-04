# 이상민 (Lee Sang Min) · 포트폴리오

> 기획부터 배포까지, **A to Z**를 안내하는 AI 서비스 기획자

[![Live](https://img.shields.io/badge/Live-luke2176--homepage.vercel.app-3d3bf3)](https://luke2176-homepage.vercel.app)

개인 브랜드 포트폴리오 웹사이트입니다. 기획에서 멈추지 않고 **리서치 · 설계 · 데이터/AI 검증 · 개발**까지 직접 손대는 과정을 한 페이지에 정리했습니다.

**🔗 사이트:** https://luke2176-homepage.vercel.app

---

## 소개

- **이름:** 이상민 (Lee Sang Min)
- **포지션:** AI Service Planner — UX Research · Data/AI · Build & Ship
- **학력:** 국민대학교 경영정보학 전공 (B.B.A.) · 법학 부전공 · 학점 4.31 / 4.5

기획자로서 문제를 발견하고 서비스를 설계하는 데 그치지 않고, Python 데이터 분석과 생성형 AI·바이브 코딩으로 **실제 동작하는 결과물**까지 만들어 냅니다.

## 할 수 있는 역할 (A to Z)

| 단계 | 역할 | 핵심 역량 |
|---|---|---|
| 01 · Discover | 문제 발견 | UX 리서치, 벤치마킹, 인사이트 도출 |
| 02 · Plan | 기획 · 설계 | PM, 서비스 구조·시스템 설계 |
| 03 · Validate | 데이터 · AI 검증 | Python 데이터 분석, DB 모델링 |
| 04 · Build & Ship | 개발 · 배포 | AI 에이전트 구현, 프론트엔드 개발 |

## 대표 프로젝트

- **Konnect** (2026.08~) — 흩어진 교내 공지를 모아 학생의 학적·학점·어학 정보로 지원 가능 여부를 판정하고, 먼저 참여한 선배와 리뷰·1:1 대화로 연결하는 서비스 · *PM, 데이터 엔지니어링*
- **Halal Lens** (2026.05~07) — OCR로 할랄/하람을 구별하는 AI 서비스 · *팀 리더, 개발* · 🏆 **Grand Prize** (KMU x TUIT Global Startup Hackathon 2026)
- **도리** (2026.03~06) — 사내 소통을 관리하는 B2B AI Agent 서비스 · *PM* · 🏆 캡스톤디자인 경진대회 **우수상**
- **한국어 가짜뉴스 탐지 연구** (2025.03~12) — 생성형 AI로 한국어 가짜뉴스 데이터셋 구축 및 탐지 모델 비교 분석 · *팀 리더* · 지능정보연구 **논문 게재**

## 주요 경력

- **Undergraduate Researcher** · 국민대학교 (2026.07~08, 인턴) — 한국어 가짜뉴스 탐지 이미지 자동화 파이프라인 구축, VLM 성능 개선 연구
- **Educational Product Manager** · Ducogen (2026.02~03, 인턴) — IT 자격증 학습 페이지 기획·구축
- **Data Analyst** · 아이디어노랩 (2025.05~08, 인턴) — Python 기반 상권분석·인구통계·사업업종 DB 모델링, UX 리서치 기반 서비스 개선

## 성과 요약

- 🏆 수상 4건 · 📄 논문 2편 · 💼 인턴 3회
- 자격: Google AI Professional Certificate, Microsoft Azure AI Fundamentals

## 연락처

- LinkedIn: https://www.linkedin.com/in/luke2176

---

## 기술 메모

- 외부 프레임워크 없이 **단일 `index.html`** (바닐라 HTML/CSS/JS)로 구현
- 모든 콘텐츠는 `index.html` 상단의 데이터 객체(`PROFILE`, `EXPERIENCE`, `FEATURED` 등)에서 렌더링 — 데이터만 수정하면 페이지에 반영됩니다
- 다크/라이트 테마 자동 전환, 반응형 레이아웃
- **역할로 보기**: "팀에서 맡을 수 있는 역할"에서 역할을 고르면 그 근거가 된 경력·프로젝트를 모아 보여 줍니다. 각 항목의 `roles` 값으로 연결하며, `?role=plan`처럼 주소로 공유할 수 있습니다. (`docs/feature-ideas.md`)
- **방명록**: 같은 출처의 서버 함수(`api/guestbook.js`)가 Supabase에 저장·조회합니다. 비밀키는 서버 환경변수로만 사용하며 브라우저와 저장소에는 노출되지 않습니다.
- **AI에게 물어보기**: 서버 함수(`api/ask.js`)가 `index.html` 데이터 블록만 근거로 Gemini에게 답을 받아 옵니다. 질문 내용은 저장하지 않고, 방문자별 시간당 10회·사이트 전체 하루 200회로 제한합니다(Supabase `ask_take` 함수). 키는 `GEMINI_API_KEY` 서버 환경변수로만 사용합니다.
- Vercel로 배포 (`main` 병합 시 자동 재배포). 필요한 환경변수는 `.env.example` 참고

> 참고: 과거 이 저장소에 있던 미니 게임은 별도 저장소 [`tunnel-flight`](https://github.com/luke2176/tunnel-flight)로 이전되었습니다. ([플레이](https://luke2176.github.io/tunnel-flight/))
