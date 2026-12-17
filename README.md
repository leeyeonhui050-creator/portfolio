# 👋 안녕하세요, 웹 서비스를 기획하고 구현하는 신입 개발자입니다.

아이디어를 실제로 사용할 수 있는 웹 서비스로 만드는 과정에 관심이 있습니다. HTML, CSS, JavaScript를 기반으로 프로젝트를 진행하고, AI 도구를 활용해 기능을 구체화하고 코드를 작성·검토·수정하며 결과물을 완성해 왔습니다.

AI가 만든 코드를 그대로 사용하는 것보다 실행 결과를 확인하고, 오류를 재현하고, 프로젝트에 맞게 수정하는 과정을 중요하게 생각합니다.

## 🛠 Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **API & Data:** REST API, Google Apps Script, Google Sheets
- **AI Tools:** ChatGPT, Gemini, GitHub Copilot, Suno AI
- **Deployment:** Vercel, Cloudflare Workers
- **Collaboration:** Git, GitHub

## 🚀 Projects

### 1. Resona — Music-based Rhythm Game

음악 파일을 브라우저에서 분석해 리듬게임용 채보 초안을 생성하고, 생성된 채보로 플레이할 수 있는 웹 리듬게임입니다.

- 오디오 에너지 변화와 onset을 분석해 리듬 이벤트 추정
- BPM 및 박자 위상 추정 결과를 활용한 채보 초안 생성
- 4레인 리듬게임, 난이도별 차트, 점수·콤보·판정 처리
- Web Audio 기반 음악 재생 및 판정음
- Service Worker와 IndexedDB를 활용한 오프라인 기능
- Node.js 로컬 서버를 통한 음악·차트 파일 관리

**기술:** HTML, CSS, JavaScript, Web Audio API, Web Worker, Service Worker, IndexedDB, Node.js

- [Live Demo](https://resona-worker.leeyeonhui050.workers.dev)
- [Source Code](https://github.com/leeyeonhui050-creator/RE_SONA)

> 자동 채보는 외부 생성형 AI 모델이 아니라 브라우저 내 오디오 신호 분석을 이용해 생성하는 초안입니다. 곡에 따라 타이밍을 직접 검수·보정해야 합니다.

### 2. MOV — Personal Style Consulting

퍼스널 스타일 컨설팅 브랜드의 웹사이트와 상담 신청 흐름을 구현한 프로젝트입니다.

- 브랜드 소개, 컨설팅 안내, 진행 과정, 리뷰 및 FAQ 페이지 구성
- 재사용 가능한 페이지 컴포넌트 로딩
- 모바일 메뉴와 팝업 등 사용자 인터랙션 구현
- 상담 신청 폼 및 Google Apps Script / Google Sheets 연동
- Vercel 배포

**기술:** HTML, CSS, JavaScript, Google Apps Script, Google Sheets, Vercel

- [Live Demo](https://mov-phi.vercel.app/)
- [Source Code](https://github.com/leeyeonhui050-creator/mov)

### 3. AI MBTI & Fortune

MBTI 기반 운세 정보를 제공하는 웹 서비스입니다.

- 사용자 입력을 바탕으로 운세 결과 제공
- Tarot API 및 Gemini API 연동
- API 응답을 화면에 표시하는 흐름 구현
- Vercel 배포

**기술:** JavaScript, REST API, Gemini API, Tarot API, Vercel

- [Live Demo](https://project2-black-beta.vercel.app/)
- [Source Code Repository](https://github.com/leeyeonhui050-creator/project2) — 현재 저장소에는 소스 파일이 등록되어 있지 않습니다.

## 🤖 AI-Assisted Development

개발 과정에서 AI 도구를 다음과 같이 활용합니다.

1. 구현할 기능과 조건을 구체적으로 정리해 설계 방향 탐색
2. 코드 초안 작성 및 기존 코드 구조 파악
3. 오류 상황과 재현 조건을 바탕으로 원인 및 해결 방법 탐색
4. 제안된 수정 사항을 직접 적용하고 실행 결과 확인
5. 실제 동작과 요구사항을 기준으로 반복 개선

## 📚 Learning Goals

- JavaScript 기초와 브라우저 동작 원리 강화
- 비동기 처리, API 통신 및 데이터 흐름 이해
- 작성된 코드의 구조를 설명하고 직접 유지보수하는 역량 향상
- 테스트와 디버깅을 통해 안정적인 웹 서비스 구현
- AI 도구를 효과적으로 활용하되 결과물을 검증하고 책임지는 개발자 성장

## 📬 Contact

- Email: leeyeonhui050@naver.com
- GitHub: https://github.com/leeyeonhui050-creator
