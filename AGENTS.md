# AGENTS.md — 업무 말투 변환기 (`biztalk_antigravity`)

이 문서는 `biztalk_antigravity` 프로젝트의 개요와, 본 워크스페이스에서 Antigravity 에이전트가 코드를 계획·작성·검증할 때 반드시 준수해야 하는 프로젝트 규칙을 정의합니다.

---

## 1. 프로젝트 개요

- **서비스명**: 업무 말투 변환기 (`biztalk_antigravity`, One Day 실습 프로젝트)
- **목적**: 사용자가 일상적인 말투로 입력한 내용을 선택한 수신 대상에 맞는 비즈니스 어조로 변환하고 복사할 수 있는 웹 서비스 구현
- **기준 문서**:
  - [개요서_업무말투변환기.md](./개요서_업무말투변환기.md): 서비스 목적, 사용자 시나리오, 전체 흐름
  - [PRD_업무말투변환기.md](./PRD_업무말투변환기.md): 완료 체크리스트, 기술 스택, API 명세, 구현 순서의 **단일 기준 문서(Single Source of Truth)**
  - *(참고)* 개요서 일부에 `Solar-Pro3` 표기가 있으나, 실제 구현 모델은 PRD 명세에 따라 Upstage **`solar-pro4`**를 사용합니다.

### 기술 스택

| 영역 | 기술 | 비고 |
| :--- | :--- | :--- |
| **Frontend** | HTML5 / CSS3 / Vanilla JavaScript (ES6+) | 프레임워크·번들러 미사용 |
| **Backend** | Python 3.11+ / FastAPI / Uvicorn / Pydantic | Swagger UI (`/docs`), 정적 페이지(`index.html`) 서빙 포함 |
| **AI / LLM** | `langchain`, `langchain-upstage`, Upstage `solar-pro4` | `.env`의 `UPSTAGE_API_KEY` 사용 (`python-dotenv`) |
| **배포** | Git / GitHub, Vercel | 프론트엔드·백엔드 배포 |

### 핵심 API 및 수신 대상 명세

- **`GET /health`**: `{ "status": "ok" }`
- **`POST /api/convert`**:
  - 요청: `{ "text": string (1자 이상), "target_audience": "boss" | "colleague" | "client" | "team" }`
  - 응답(200): `{ "converted_text": string, "target_audience": string, "original_text": string }`
  - 오류: 입력 검증 실패 `422`, LLM API 호출 실패 `500`
- **수신 대상 코드 (`target_audience`)**:
  - `boss`: 상사 / 임원 (격식 있는 경어체, 공손하고 간결)
  - `colleague`: 타팀 동료 (정중하고 협조적인 업무 어조)
  - `client`: 고객 / 외부 (친절하고 신뢰감을 주는 서비스 어조)
  - `team`: 팀 내 동료 (간결하고 실무적인 어조)

---

## 2. 디렉토리 구조

### 현재 워크스페이스 구성
- `PRD_업무말투변환기.md`, `개요서_업무말투변환기.md`: 기획 및 구현 명세
- `.env`: Upstage API 키 보관 (Git 제외)
- `.gitignore`: Git 추적 제외 설정
- `.agents/`: 워크스페이스 커스터마이징
  - `mcp_config.json`: MCP 서버 설정 (`context7`, `github`, `playwright`)
  - `skills/karpathy-guidelines/SKILL.md`: LLM 코딩 행동 지침
  - `skills/frontend-design/SKILL.md`: 프론트엔드 UI/UX 및 카피라이팅 지침

### 목표 구현 구조 (PRD 기준)
```text
biztalk_antigravity/
├── .venv/                       # Python 가상환경
├── backend/
│   ├── main.py                  # FastAPI 앱, CORS, 정적 페이지 라우팅
│   ├── routers/convert.py       # POST /api/convert 및 라우터
│   ├── services/tone_converter.py # LangChain + solar-pro4 연동
│   ├── prompts/templates.py     # 수신 대상별 프롬프트 템플릿
│   ├── models/schemas.py        # Pydantic 요청/응답 스키마
│   └── requirements.txt         # 최신 검증된 패키지 버전 명시
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   └── js/app.js
├── .env
├── .gitignore
├── AGENTS.md
├── 개요서_업무말투변환기.md
└── PRD_업무말투변환기.md
```

---

## 3. 핵심 개발 원칙

### A. PRD 바이브 코딩 3원칙
1. **완료 기준 우선**: 구현 전 PRD의 완료 체크리스트와 필수 기능(`F-01`~`F-06`)을 기준으로 작업 범위를 확정한다.
2. **조사 먼저, 구현 나중**: 외부 라이브러리나 LLM 연동 코드를 작성하기 전에 `context7` MCP 또는 공식 문서로 최신 패키지 버전, import 경로, `ChatUpstage` 사용법과 인증 방식을 먼저 확인한다.
3. **분석 먼저, 수정 나중**: 오류나 버그가 발생하면 임의로 코드를 덮어쓰지 않고, 원인을 먼저 분석·설명한 뒤 합의하여 수정한다.

### B. Karpathy Guidelines (`.agents/skills/karpathy-guidelines/SKILL.md`)
- **Think Before Coding**: 가정을 숨기거나 모호한 요구를 임의로 해석하지 말고, 대안이나 불명확한 점을 먼저 밝힌다.
- **Simplicity First**: 요청되지 않은 기능, 단발성 코드의 과도한 추상화, 불필요한 설정/예외 처리를 추가하지 않는다.
- **Surgical Changes**: 요청과 직접 관련된 코드만 수정한다. 기존 인접 코드·주석·포맷을 임의로 변경하지 않으며, 본인의 변경으로 인해 사용되지 않게 된 import/변수/함수만 정리한다.
- **Goal-Driven Execution**: "동작하게 만들기" 같은 모호한 기준 대신 실행·응답 확인·테스트 등 검증 가능한 성공 기준을 세우고 확인될 때까지 검증한다.

---

## 4. 구현 및 범위 제약 (Scope Guardrails)

### 구현 범위 준수
- **포함 (`F-01`~`F-06`)**: 텍스트 입력, 수신 대상 4종 단일 선택(`active` 토글), `POST /api/convert` 호출, 로딩 상태 표시, 결과 출력, 클립보드 복사, `/health` 및 `/docs`, 정적 페이지(`index.html`) 서빙.
- **제외 (임의 구현 금지)**: 로그인/회원가입/인증, DB 연동 및 변환 이력 저장, 복잡한 에러 재시도 로직, PRD 범위를 벗어나는 과도한 기능 확장.

### 백엔드 구현 규칙
- `backend/requirements.txt` 작성 시 `context7` MCP 등을 통해 최신 안정 버전과 호환성을 확인한 뒤 명시한다.
- API 키는 코드에 하드코딩하지 않고 `python-dotenv`를 통해 `.env`의 `UPSTAGE_API_KEY`를 로드한다.
- 구현 순서 권장: `schemas.py` → `templates.py` → `tone_converter.py` → `convert.py` → `main.py` → 로컬 서버(`uvicorn main:app --reload`) 및 `/health`, `/docs`, `/api/convert` 검증.
- 프론트엔드 연동을 위해 CORS 설정을 포함하며, 배포 시 허용 오리진과 URL 구성을 점검한다.

### 프론트엔드 구현 규칙
- 프레임워크나 빌드 도구 없이 `frontend/index.html`, `css/style.css`, `js/app.js`로 구성한다.
- UI를 설계하거나 개편할 때는 `.agents/skills/frontend-design/SKILL.md`를 읽어 적용하되, One Day 프로젝트 범위와 Vanilla HTML/CSS/JS 제약을 넘지 않는다.
- 수신 대상 버튼은 한 번에 하나만 선택(`active`)되도록 제어하고, 입력값·대상 미선택 시 명확한 사용자 안내를 제공한다.
- UI 문구는 사용자 관점의 평이한 한국어와 일관된 동사를 사용한다(예: `변환하기`, `복사하기`, 명확한 오류 안내).

---

## 5. 워크스페이스 스킬 및 MCP 활용

작업 성격이 아래 스킬과 맞닿아 있을 때는 해당 `SKILL.md`를 먼저 읽고 지침을 따릅니다.
- **코드 작성·리뷰·리팩토링**: `.agents/skills/karpathy-guidelines/SKILL.md`
- **UI/UX 설계 및 스타일·카피 개선**: `.agents/skills/frontend-design/SKILL.md`
- **라이브러리·프레임워크 최신 문서 조회**: `context7` MCP를 우선 활용해 `fastapi`, `langchain`, `langchain-upstage`, `pydantic` 등의 최신 API 시그니처를 확인한다.

---

## 6. 보안 · 환경 · Git 규칙

1. **민감 정보 절대 보호**: `.env` 파일(및 `.env.*`, API 키·토큰 포함 설정)의 내용을 읽거나 터미널/응답에 출력하지 않으며, 절대 Git에 커밋하지 않는다.
2. **`.gitignore` 유지**: 현재 `.gitignore`에는 `.env`만 등록되어 있으므로, 코드 구현 시작 시 `.venv/`, `__pycache__/`, `*.pyc`, `.DS_Store`, `node_modules/` 등을 포함하도록 관리한다.
3. **안전한 Git 및 명령 실행**: 사용자 확인 없는 `git commit` / `git push`, 강제 푸시(`--force`), `git reset --hard`, `git clean -fd`, 패키지 설치·외부 요청 등 주의/금지 작업은 사전 승인 없이 수행하지 않는다.
4. **소통 언어**: 모든 설명, 계획, 주석(필요 시), 에러 원인 분석은 한국어로 작성하며, IT 전문 용어는 필요에 따라 영문을 병기한다.
