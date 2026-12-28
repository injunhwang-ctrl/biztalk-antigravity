# AGENTS.md — 업무 말투 변환기 (`biztalk_antigravity`)

이 파일은 `biztalk_antigravity` 프로젝트에서 Antigravity가 코드를 계획·작성·검증할 때 반드시 준수해야 할 프로젝트 개요 및 개발 규칙을 정의합니다.

---

## 1. 프로젝트 개요 (Project Overview)

- **프로젝트명**: 업무 말투 변환기 (`biztalk_antigravity`)
- **프로젝트 성격**: One Day 실습 프로젝트 (바이브 코딩 기반 웹 서비스 개발)
- **목적**: 사용자가 하고 싶은 말을 자유롭게 입력하고 수신 대상(4종)을 선택하면, 상황에 맞는 적절한 비즈니스 말투로 자동 변환해 주는 웹 서비스
- **핵심 기준 문서**:
  - `PRD_업무말투변환기.md`: 구현 완료 기준(체크리스트), 기술 스택, API 명세, 디렉토리 구조, 단계별 구현 순서
  - `개요서_업무말투변환기.md`: 서비스 배경, 사용자 시나리오, 화면 흐름 개요

> **모델 표기 기준**: `개요서_업무말투변환기.md` 일부에 `Solar-Pro3` 표기가 남아 있으나, 실제 구현과 API 연동은 `PRD_업무말투변환기.md`에 명시된 **Upstage `solar-pro4`**를 공식 기준으로 따릅니다.

---

## 2. 기술 스택 (Tech Stack)

| 영역 | 기술 | 비고 |
|------|------|------|
| 프론트엔드 | HTML5 / CSS3 / Vanilla JavaScript (ES6+) | 별도 프레임워크 미사용 |
| 백엔드 | Python 3.11+ / FastAPI / Uvicorn / Pydantic | REST API + 정적 페이지(`index.html`) 서빙 + `/docs` |
| AI 연동 | `langchain`, `langchain-upstage` (`ChatUpstage`) | 모델: `solar-pro4` |
| 환경 변수 | `python-dotenv` | `.env` 내 `UPSTAGE_API_KEY` 관리 |
| 배포 목표 | GitHub / Vercel | 프론트엔드 및 백엔드 배포 |

---

## 3. 디렉토리 구조 (Directory Structure)

### 3-1. 현재 워크스페이스 상태
현재 저장소 루트에는 기획 문서와 에이전트 설정 파일이 준비되어 있습니다. (`backend/`, `frontend/`, `.venv/`는 PRD 단계별 구현 순서에 따라 생성 예정)

```text
biztalk_antigravity/
├── .agents/
│   ├── mcp_config.json                 # MCP 서버 설정 (github, context7, playwright)
│   └── skills/
│       ├── frontend-design/SKILL.md    # 프론트엔드 UI/디자인 가이드 스킬
│       └── karpathy-guidelines/SKILL.md # 코딩 단순성·정확성 가이드 스킬
├── .env                                # API 키 환경변수 파일 (Git 제외, 읽기/출력/수정 금지)
├── .gitignore                          # .env, .venv/, __pycache__/ 등 제외
├── AGENTS.md                           # 프로젝트 규칙 및 개요 (본 파일)
├── PRD_업무말투변환기.md                 # 제품 요구사항 명세서
└── 개요서_업무말투변환기.md               # 프로그램 개요서
```

### 3-2. 구현 목표 구조 (PRD 기준)
```text
biztalk_antigravity/
├── .venv/                              # Python 가상환경
├── backend/
│   ├── main.py                         # FastAPI 앱 진입점, CORS, 정적 페이지 라우팅
│   ├── requirements.txt                # 최신 검증된 패키지 버전 명시
│   ├── models/
│   │   └── schemas.py                  # Pydantic 요청/응답 스키마
│   ├── prompts/
│   │   └── templates.py                # 수신 대상 4종 프롬프트 템플릿
│   ├── services/
│   │   └── tone_converter.py           # LangChain + Upstage solar-pro4 연동 로직
│   └── routers/
│       └── convert.py                  # /api/convert 라우터
└── frontend/
    ├── index.html                      # 메인 화면
    ├── css/
    │   └── style.css                   # 스타일시트
    └── js/
        └── app.js                      # 이벤트 처리, API 호출, 복사 기능
```

---

## 4. 핵심 기능 및 API 계약 (PRD 명세)

### 4-1. 엔드포인트 계약
- **Health Check**: `GET /health` → `200 OK` (`{"status": "ok"}`)
- **말투 변환**: `POST /api/convert`
  - Request Body (`application/json`):
    - `text` (`string`, 필수, 1자 이상)
    - `target_audience` (`string`, 필수, `"boss"` | `"colleague"` | `"client"` | `"team"`)
  - Response Body (`200 OK`):
    - `converted_text` (`string`)
    - `target_audience` (`string`)
    - `original_text` (`string`)
  - 오류 응답: `422` (입력 검증 오류), `500` (LLM API 호출 오류)
- **API 문서**: FastAPI 기본 Swagger UI (`/docs`) 제공
- **정적 페이지**: FastAPI 서버에서 `index.html` 라우팅 지원

### 4-2. 수신 대상 4종 (`target_audience`)
- `boss` (상사 / 임원): 격식 있는 경어체, 공손하고 간결하게
- `colleague` (타팀 동료): 정중하되 협조적인 업무 어조
- `client` (고객 / 외부): 친절하고 신뢰감을 주는 서비스 어조
- `team` (팀 내 동료): 간결하고 실무적인 어조

### 4-3. 범위 제외 항목 (Out of Scope)
PRD의 완료 체크리스트를 모두 달성하기 전까지 아래 기능은 임의로 추가하지 않습니다.
- 로그인 / 회원 기능
- DB 기반 변환 이력 저장
- 과도한 디자인 고도화
- 복잡한 에러 재시도 로직

---

## 5. 개발 및 검증 명령어 (Commands)

> `backend/` 및 `.venv/` 구축 후 아래 명령어를 기준으로 실행·검증합니다. (패키지 설치는 사용자 사전 확인 후 진행)

- **가상환경 생성 및 의존성 설치**:
  - `.venv` 생성 후 `pip install -r backend/requirements.txt`
- **백엔드 로컬 서버 실행** (`backend/` 기준):
  - `uvicorn main:app --reload --port 8000`
- **동작 확인**:
  - Health Check: `http://localhost:8000/health`
  - Swagger UI: `http://localhost:8000/docs`
  - 프론트엔드 UI: `http://localhost:8000/` (정적 서빙) 또는 `frontend/index.html` 브라우저 확인

---

## 6. Antigravity 개발 준수 규칙 (Agent Guidelines)

### 6-1. 바이브 코딩 3원칙 (`PRD_업무말투변환기.md` 준수)
1. **완료 기준 우선**: 구현 전 PRD 2장 체크리스트 기준으로 목표 범위를 확인하고, 요청 범위를 벗어난 부가 기능을 추가하지 않습니다.
2. **조사 먼저, 구현 나중**: `langchain`, `langchain-upstage`, `solar-pro4` 등 외부 라이브러리·API 연동이나 `requirements.txt` 작성 시, 코드를 바로 작성하지 말고 먼저 최신 버전과 사용법을 조사·설명한 뒤 구현합니다.
3. **버그 분석 먼저, 수정 나중**: 에러 발생 시 즉시 코드를 임의 수정하지 않고, 발생 원인을 먼저 분석·설명한 뒤 사용자와 합의하여 수정합니다.

### 6-2. 프로젝트 내 Skills 및 MCP 활용 규칙
- **코딩 원칙 (`.agents/skills/karpathy-guidelines/SKILL.md`)**:
  - 구현 전 가정과 모호한 점을 명확히 밝히고, 불확실할 때는 추측 대신 질문합니다.
  - 요청된 문제를 해결하는 가장 단순하고 최소한의 코드만 작성하며, 과도한 추상화나 불필요한 설정 옵션을 만들지 않습니다.
  - 기존 파일 수정 시 요청과 무관한 코드·주석·포맷을 건드리지 않고 외과적 변경(Surgical Changes)만 수행합니다.
- **UI/UX 구현 (`.agents/skills/frontend-design/SKILL.md`)**:
  - 프론트엔드 구현·개선 시 해당 스킬의 디자인 가이드를 참고하되, PRD의 핵심 기능 우선 범위(F-01~F-06)와 반응형/접근성 기본기를 해치지 않는 선에서 간결하게 적용합니다.
- **MCP 서버 (`.agents/mcp_config.json`)**:
  - `context7`: `fastapi`, `uvicorn`, `langchain`, `langchain-upstage` 등 최신 패키지 버전 및 API 사용법 조회 시 적극 활용합니다(PRD STEP 1 참고).
  - `playwright`: 프론트엔드 화면 렌더링, 수신 대상 버튼 선택, 변환 요청/로딩/복사 동작 E2E 검증 시 활용합니다.
  - `github`: 저장소 조회 등에 활용하되, 사용자 확인 없는 커밋·푸시·브랜치 삭제 등 파괴적 Git 작업은 절대 자동 실행하지 않습니다.

### 6-3. 아키텍처 및 코딩 컨벤션
- **계층 분리**: 백엔드는 `models/`(스키마) → `prompts/`(템플릿) → `services/`(LLM 연동) → `routers/`(API 엔드포인트) → `main.py`(앱 조립·CORS·정적 파일) 순으로 책임을 분리합니다.
- **스키마/엔드포인트 일관성**: 프론트엔드(`app.js`)와 백엔드(`schemas.py`, `convert.py`) 간 필드명(`text`, `target_audience`, `converted_text`, `original_text`)과 경로(`/api/convert`, `/health`)가 항상 일치하도록 유지합니다.
- **프론트엔드 규칙**:
  - 순수 HTML5 / CSS3 / ES6+ JavaScript로만 작성하며, 프레임워크나 불필요한 빌드 도구를 도입하지 않습니다.
  - `API_BASE` 설정을 상단에 분리해 로컬(`http://localhost:8000`)과 배포 환경(Vercel) 전환이 쉽도록 작성합니다.
  - 수신 대상 버튼은 단일 선택(`active` 토글)이 명확해야 하며, 로딩 상태 표시와 빈 입력/미선택 방어 로직을 포함합니다.
- **네이밍 컨벤션**:
  - Python: 파일명·함수·변수 `snake_case`, Pydantic 모델·클래스 `PascalCase`, 상수 `UPPER_SNAKE_CASE`
  - Frontend: 파일명 `kebab-case` 또는 소문자, JS 함수·변수 `camelCase`, CSS 클래스 `kebab-case`

### 6-4. 보안, 환경 보호 및 검증 원칙
- **민감 정보 보호**: `.env` 파일은 절대 읽거나, 출력하거나, 수정하지 않습니다. `.agents/mcp_config.json`의 인증 정보도 노출하지 않으며, API 키를 소스 코드에 하드코딩하지 않습니다.
- **Git 추적 방지**: `.gitignore`에 `.env`, `.venv/`, `__pycache__/`, `*.pyc`, `node_modules/`가 항상 포함되도록 유지합니다.
- **단계별 검증**:
  - 백엔드 작성 후 Python 문법/임포트 확인, `/health` 및 `/api/convert` 응답, `/docs` 접속 여부를 확인합니다.
  - 프론트엔드 작성 후 입력 → 대상 선택 → 변환 요청 → 로딩 표시 → 결과 출력 → 복사 버튼 동작을 확인합니다.
  - 실제로 실행·관찰한 테스트 및 명령 결과만 보고하고, 확인하지 않은 동작을 추정해 보고하지 않습니다.

---

## 7. Plan 수립한 결과물 @plans/ 폴더에 md 형식으로 저장하세요.
* 단계별 구현을 요청하면 먼저 단계별 plan markdown 문서를 @plans/ 폴더 아래에 작성하세요.
* plan을 먼저 작성하고 반드시 확인을 받으세요.
