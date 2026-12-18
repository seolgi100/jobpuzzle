<div align="center">

# 🧩 JobPuzzle (잡퍼즐)

**공고가 찾는 조각을, 당신의 경험에서 찾아냅니다.**

채용 공고와 지원자의 자료(이력서·자기소개서·포트폴리오)를 함께 분석해<br>
공고가 요구하는 역량과 경험을 맞추고, 맞춤 모의면접까지 제공하는 AI 면접 준비 서비스입니다.

<br>

<img src="https://img.shields.io/badge/Java%2021-007396?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Boot%203.5-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white"/>
<img src="https://img.shields.io/badge/JPA-6DB33F?style=flat-square&logo=spring&logoColor=white"/>
<img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white"/>
<img src="https://img.shields.io/badge/Claude%20API-D97757?style=flat-square&logo=claude&logoColor=white"/>
<img src="https://img.shields.io/badge/Google%20Cloud%20Vision-4285F4?style=flat-square&logo=googlecloud&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square"/>

<br><br>

<img src="docs/images/main.png" width="100%"/>

</div>

<br>

## 📌 저장소 안내

4인 팀 프로젝트로 개발한 서비스를 팀 프로젝트가 끝난 뒤 혼자 이어서 개선하고 있는 저장소입니다.

- 팀 프로젝트 원본: https://github.com/yjuny03/jobpuzzle

| 항목 | 내용 |
| --- | --- |
| 기간 | 팀 프로젝트 2026.07 ~ 2026.08 · 개인 개선 2026.09 ~ |
| 인원 | 4명 (팀장) |
| 구분 | 대우능력개발원 AI 에이전트 클라우드·보안코딩 개발자 양성 과정 팀 프로젝트 |
| 배포 | 팀 프로젝트 당시 AWS EC2에 배포했으며, 현재는 서버를 내려 두었습니다. |

<br>

## ✨ 주요 기능

- **자료 등록·추출**: 이력서·자기소개서·포트폴리오를 등록하면 PDF·OCR로 텍스트를 추출합니다.
- **공고 맞춤 분석**: 등록한 채용 공고와 지원자 자료를 AI로 분석해, 공고가 요구하는 역량과 지원자 경험을 맞춰 봅니다.
- **맞춤 면접 질문**: 면접을 기초 지식·자료 기반·인성 세 모드로 나눠 질문을 준비합니다. 기초 지식·자료 기반은 분석 결과를 바탕으로 AI가 질문을 생성하고, 인성은 관리자가 등록한 질문 중 지원자의 경력 수준에 맞는 질문을 고릅니다.
- **AI 모의면접**: 생성된 질문으로 실제 면접처럼 답변을 작성하고 제출합니다.
- **면접 리포트**: 제출한 답변을 AI가 평가해 점수와 역량 태그별 평가를 보여 주고, 리포트가 5개 이상 쌓이면 역량 태그별 강점·아쉬운 점을 모은 종합 평가를 제공합니다.
- **액션 플랜**: 분석 결과를 바탕으로 지원자가 채워야 할 경험·준비 항목을 정리해 보여 줍니다.
- **회원·관리자**: 회원가입·로그인(카카오·구글 소셜 로그인 포함), 면접 이용권 구매, 관리자용 회원·직무 분류·가이드·역량 태그 관리 화면을 제공합니다.

<br>

## 🖥️ 주요 화면

| 대시보드 | 공고 맞춤 분석 |
| :---: | :---: |
| <img src="docs/images/dashboard.png" width="100%"/> | <img src="docs/images/analysis.png" width="100%"/> |
| **모의면접** | **면접 리포트** |
| <img src="docs/images/interview.png" width="100%"/> | <img src="docs/images/report.png" width="100%"/> |
| **종합 평가 (리포트 5개 이상)** | **관리자 · 회원 관리** |
| <img src="docs/images/summary.png" width="100%"/> | <img src="docs/images/admin-users.png" width="100%"/> |

<details>
<summary>리포트 목록 화면 더 보기</summary>
<br>
<img src="docs/images/report-list.png" width="100%"/>
</details>

<br>

## 🔄 서비스 흐름

```mermaid
flowchart TD
    A[회원가입 / 로그인] --> B[희망 직무 설정]
    B --> C[자료 등록<br/>이력서·자기소개서·포트폴리오]
    C --> D[PDF/OCR 텍스트 추출]
    D --> E[채용 공고 등록]
    E --> F[공고 맞춤 분석 - AI]
    F --> L[액션 플랜 확인]
    F --> G[면접 모드 선택<br/>기초 지식 / 자료 기반 / 인성]
    G --> H[면접 질문 생성]
    H --> I[AI 모의면접 진행]
    I --> J[답변 평가 - AI]
    J --> K[면접 리포트 확인]
    K --> M[같은 질문 / 새 질문으로 다시 응시]
    K --> N{리포트 5개 이상?}
    N -->|예| O[역량 태그별 종합 평가]
```

<br>

## 🏗️ 시스템 구성

```mermaid
flowchart LR
    U[사용자 브라우저] --> S

    subgraph EC2[AWS EC2]
        S[Spring Boot<br/>Thymeleaf · Spring Security]
    end

    S --> DB[(MariaDB)]
    S --> CL[Claude API<br/>분석 · 질문 생성 · 평가]
    S --> GV[Google Cloud Vision<br/>이미지 OCR]
    S --> Q[(Qdrant<br/>가이드 문서 RAG)]
    S --> OE[OpenAI Embedding]
    S --> TP[토스페이먼츠<br/>이용권 결제]
    S --> OA[카카오 · 구글<br/>소셜 로그인]
```

<br>

## 🗂️ ERD (핵심 테이블)

엔티티가 40개가 넘어, 회원 → 자료 → 공고 → 면접 → 평가로 이어지는 핵심 흐름만 추렸습니다.

```mermaid
erDiagram
    JOB_CATEGORY ||--o{ USER : "희망 직무"
    USER ||--o{ USER_DOCUMENT : "등록"
    USER_DOCUMENT ||--o{ USER_DOCUMENT_FILE : "파일"
    USER_DOCUMENT ||--o{ DOCUMENT_EXTRACTION : "텍스트 추출"
    USER ||--o{ JOB_POSTING : "등록"
    JOB_CATEGORY ||--o{ JOB_POSTING : "직무"
    USER ||--o{ QUESTION_SET : "생성"
    QUESTION_SET ||--o{ INTERVIEW_QUESTION : "질문"
    USER ||--o{ INTERVIEW_SESSION : "응시"
    QUESTION_SET ||--o{ INTERVIEW_SESSION : "사용"
    INTERVIEW_SESSION ||--o| INTERVIEW_SESSION : "이전 회차"
    INTERVIEW_SESSION ||--o{ INTERVIEW_SESSION_QUESTION : "출제"
    INTERVIEW_QUESTION ||--o{ INTERVIEW_SESSION_QUESTION : "출제"
    INTERVIEW_SESSION_QUESTION ||--o{ INTERVIEW_MESSAGE : "답변"
    INTERVIEW_MESSAGE ||--o{ ANSWER_EVALUATION : "평가"
```

<br>

## 👥 팀원 및 담당

| 이름 | GitHub | 담당 |
| ---- | --- | --- |
| 홍은표 (팀장) | [@seolgi100](https://github.com/seolgi100) | 자료 등록·텍스트 추출(PDF, OCR), 최종 리포트 AI, 관리자 화면(회원 관리·직무 분류 관리·AI 오류 로그 등, 가이드 등록 제외), API·클래스·테이블 정의서 |
| 이명균 | [@meongkune](https://github.com/meongkune) | 모의면접 세션 진행, 답변 평가 AI, 심화 질문·재답변 처리, 리포트 확정 |
| 유준영 | [@yjuny03](https://github.com/yjuny03) | 공고·지원자 자료 맞춤 분석 AI, 가이드 문서 RAG(Qdrant), AI 호출 로그, 요구사항 정의서·기능 정의서 |
| 김지혜 | [@gupopu](https://github.com/gupopu) | 회원가입·로그인, 카카오·구글 소셜 로그인, Spring Security 설정, 설정 화면 |

각자 담당한 기능의 화면과 서버를 함께 개발했습니다. AI 기능을 맡은 3명(홍은표, 이명균, 유준영)은 각자 담당 파트의 프롬프트와 응답 검증·재시도를 직접 설계하고 관리했습니다.

<br>

## 🛠️ 개인 개선 내역

팀 프로젝트가 끝난 뒤(2026.09~) 혼자 이어서 개선한 내용입니다.

- **결제 기능 추가**: 면접 이용권 구매와 토스페이먼츠 결제를 붙였습니다.
- **답변 평가 v2**: 점수 계산 방식을 바꾸고, 기존 약점 보완 모드를 역량 태그 기반 평가로 대체했습니다.
- **면접 모드 세 가지 분리**: 면접 질문 생성을 기초 지식·자료 기반·인성 세 모드로 나눴습니다. 기초 지식·자료 기반은 분석 결과로 AI가 질문을 생성하고, 인성은 관리자가 등록한 질문 중 경력 수준에 맞게 무작위로 고릅니다.
- **다회차 재응시**: 끝난 면접을 같은 질문 또는 새 질문으로 다시 응시할 수 있게 했습니다.
- **화면 리디자인**: 서비스 전체 화면을 새 디자인 시안으로 다시 구성했습니다.

<details>
<summary>개선 내역 더 보기</summary>
<br>

- 직무별 역량 태그·인성 질문을 관리자가 등록·관리하는 기능을 추가했습니다.
- 면접 리포트를 v2 평가 기준으로 저장하고, 리포트 5개 이상 누적 시 역량 태그별 강점·아쉬운 점을 보여 주는 종합 평가를 추가했습니다.
- 면접 준비 화면을 공고 중심 퍼즐판으로 재구성하고, 질문 고르기 없이 바로 면접 시작·면접 중 건너뛰기를 추가했습니다.
- 면접 중 작성하던 답변 임시 저장, 빈 제출·남은 기회 안내를 추가했습니다.
- 자동 로그인 서명 키를 환경 변수(`REMEMBER_ME_KEY`)로 분리했습니다.
- 시연용 시뮬레이션 계정을 추가했습니다. (AI 호출 없이 저장된 결과를 다시 보여 줍니다.)
- 팀 프로젝트 때 쓰던 v1 면접 모드·약점 보완·리포트 화면·API·CSS 등 더 쓰지 않는 코드를 정리했습니다.
- stub 모드 전체 흐름 테스트, AI 호출 실패·시간 초과 처리 테스트 등 테스트를 보강했습니다.

</details>

<br>

## ⚙️ 기술 스택

| 구분 | 기술 |
| --- | --- |
| 언어 / 프레임워크 | Java 21, Spring Boot 3.5 |
| 데이터 접근 | Spring Data JPA |
| 보안 / 인증 | Spring Security, OAuth2 Client (카카오·구글 소셜 로그인) |
| 데이터베이스 | MariaDB |
| 벡터 데이터베이스 | Qdrant |
| 생성 AI | Claude API (Anthropic) |
| OCR | Google Cloud Vision |
| 임베딩 | OpenAI Embedding |
| 문서 처리 | Apache PDFBox |
| 템플릿 엔진 | Thymeleaf |
| 결제 | 토스페이먼츠 |
| 배포 | AWS EC2 |
| 테스트 | JUnit5, Mockito, Testcontainers |

<br>

## 📁 프로젝트 구조

<details>
<summary>패키지 구조 보기</summary>
<br>

```
com.example.jobpuzzle
├─ admin          관리자 화면·API (가이드, AI 호출 로그, 직무 카테고리, 회원 관리)
├─ ai             AI 호출 클라이언트(Anthropic)·프롬프트·호출 로그·응답 검증
├─ analysis       공고·지원자 자료 분석, RAG 검색, 분석 실행 관리
├─ competency     직무별 역량 태그·인성 질문 관리
├─ document       이력서·자기소개서·포트폴리오 등록, 텍스트 추출(PDF/OCR)
├─ evaluation     답변 평가, 면접 리포트, 사용자 종합 평가
├─ global         공통 설정(비동기, 보안, 에러 코드 등), 초기 데이터 적재
├─ guide          직무별 가이드 문서 RAG 컨텍스트
├─ interview      면접 세션 진행, 질문 생성, 다회차 재응시
├─ jobcategory    직무 카테고리
├─ jobposting     채용 공고 등록·저장
├─ simulation     시연용 시뮬레이션 계정 (저장된 결과 재생)
├─ ticket         면접 이용권·토스페이먼츠 결제
└─ user           회원가입·로그인·소셜 로그인·설정
```

</details>

<br>

## ▶️ 실행 방법

<details>
<summary>실행 방법과 환경 변수 보기</summary>
<br>

### 준비물

- Java 21
- MariaDB
- Docker (Qdrant 실행용, 선택 — RAG를 실제로 쓰지 않으면 없어도 됩니다)

### 실행

```bash
./gradlew bootRun
```

접속 주소: http://localhost:8080/jobpuzzle

기본값은 AI 생성(`AI_MODE=stub`)과 RAG(`RAG_MODE=fake`) 모두 Mock 모드이므로, 외부 API 키 없이 DB 연결만으로 실행할 수 있습니다.

### 주요 환경 변수

`src/main/resources/application.yaml` 기준이며, 값을 지정하지 않으면 기본값이 적용됩니다.

| 변수 | 설명 | 기본값 |
| --- | --- | --- |
| `DB_URL` | DB 접속 주소 | `jdbc:mariadb://localhost:3306/jobpuzzle` |
| `DB_USERNAME` | DB 사용자명 | `root` |
| `DB_PASSWORD` | DB 비밀번호 | (없음) |
| `AI_MODE` | AI 생성 모드 (`stub`\|`live`) | `stub` |
| `ANTHROPIC_API_KEY` | Claude API 키 (`live`일 때 필요) | (없음) |
| `RAG_MODE` | RAG 모드 (`fake`\|`real`) | `fake` |
| `OPENAI_API_KEY` | 임베딩용 OpenAI API 키 (`real`일 때 필요) | (없음) |
| `QDRANT_URL` | Qdrant 접속 주소 (`real`일 때 필요) | `http://localhost:6333` |
| `KAKAO_CLIENT_ID` / `KAKAO_CLIENT_SECRET` | 카카오 소셜 로그인 | (없음) |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | 구글 소셜 로그인 | (없음) |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | 이메일 인증·비밀번호 재설정 발신 계정 | (없음) |
| `TOSS_CLIENT_KEY` / `TOSS_SECRET_KEY` | 토스페이먼츠 결제 | (없음) |
| `REMEMBER_ME_KEY` | 자동 로그인 토큰 서명 키 | 실행마다 무작위 값 |
| `SIMULATION_LOGIN_IDS` | 시연용 시뮬레이션 계정 아이디(쉼표로 구분) | (없음) |

</details>
