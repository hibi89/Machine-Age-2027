# SOVIA 1.0 · BOA 기술 계획

> 2026-12-26 · 자체 ML 분석 엔진과 IL LABS Quality Engine(QE)은 설계·구현·검수·발표 범위에서 제외한다. 일반 회귀 시험과 대회 필수 기술은 유지한다.

2026-12-24 KST · MACHINE AGE 첫 통합 시연 및 이후 제품 개발을 위한 제안. 버전 호환성, 성능, 라이선스는 구현 시 검증한다.

## 첫 시연에 사용할 구성

| 기능 | 선택 기술 | 쓰임 |
|---|---|---|
| 실행 | Windows 11 x64, PowerShell 5.1, Python 3.11, venv | 가상 머신과 컨테이너 없이 로컬 실행 |
| 관제·검토 | React, TypeScript, Vite, CSS, Lucide, Apache ECharts | ORBIT 통합 관제, AX 워크스페이스 검토함과 전후 비교. Node.js LTS와 npm은 빌드용 |
| BOA | SVG, CSS animation, Web Animations API | 실제 이벤트에 연결한 구간 표시, 정적 목록과 동작 축소 지원 |
| API | FastAPI, Uvicorn, Pydantic, OpenAPI, HTTPX | 같은 출처의 정적 화면과 로컬 API, 요청 검증과 제한 시간 |
| 사건 전달 | asyncio, Server-Sent Events, REST | 서버에서 상태 전송, 조치는 별도의 권한 검사된 요청으로 처리 |
| 저장 | SQLite, sqlite3, WAL, FTS5, SQL 마이그레이션 | 한 호스트에서 쓰기 직렬화, 검색, 승인 이력, 고유 키로 중복 방지. FTS5 지원 여부 검사 |
| 분석 | Python csv, SQL 집계, 정수 금액, 버전별 규칙 | 기준안과 대안의 처리량, 예외, 추가 승인 수 비교 |
| AI | Ollama 로컬 전용, Qwen3 4B 양자화 후보, JSON Schema | 개선안과 근거 제안. 모델 동시 실행 1개로 시작하고 실패하면 수동 검토 |
| 정책 | Python 규칙, 허용 목록, 정규식, 역할 기반 권한, 버전별 승인 | 입력·출력·도구 호출 검사, 마스킹, 차단, 보류. 모델에 승인 권한 없음 |
| 접근 | 루프백 바인딩, 일회성 세션 초기화, HttpOnly 세션 쿠키, CSRF 검사, Windows Credential Manager | 로컬 시연과 기업 인증을 구분. 시연 역할은 합성 계정만 사용 |
| 감사 | 구조화 JSON, 사건 ID, 정책 버전, 사유 코드 | 원문, 인증정보, 녹취는 기본 로그에서 제외 |
| 시험 | pytest, Hypothesis, respx, Vitest, Playwright, axe-core | 경계값, 모델 실패, 승인 무효화, 중복 처리, 키보드 접근성 |
| 품질·배포 | Ruff, mypy, ESLint, pip-audit, npm audit, GitHub Actions, PowerShell, ZIP, SHA-256 | 잠금 파일과 재현 가능한 설치, 기본 시연에 외부 계정 불필요. 모델 가중치는 별도 준비 |

### ORBIT 관제와 실행의 분리

SOVIA의 로컬 모의 실행기는 격리된 업무함에서 동작한다. ORBIT은 로컬 API에서 사건 목록을 읽고 SSE로 변경을 받는다. 사건 ID, 실행 ID, 단계, 상태, 시각, 사유 코드, 출처를 연결하고 비용은 실측·추정·미확인으로 구분한다. 연결이 끊기면 마지막 수신 시각을 표시하고 재연결 시 현재 상태를 다시 조회한다.

관제 화면은 같은 사건의 AX 워크스페이스를 연다. 승인과 적용 요청은 SOVIA 서버가 권한과 계획 버전을 다시 검사한다. 별도 ORBIT 서비스는 선택 어댑터로만 연결하며 원본 프로젝트의 코드, 빌드, 진척률에 의존하지 않는다.

## 시연 흐름

합성 구매 100개 → 중복 24개 확인 → 대체 공급처 제안 → 규정 비교 → 이전 승인 무효화 → 담당자 재승인 → 로컬 처리 → 결과 비교. 별도 합성 고객번호 반출 요청은 전송 전에 막는다. 두 사건을 하나의 관제 화면에서 열고 승인 근거와 보류 이유를 확인한다.

관제 화면은 네트워크, 보안 경보, 데이터, DB, AI, 권한을 구분한다. SQLite에는 사건과 판정에 필요한 최소 항목만 기록한다. 저장소 접근 권한과 보존 기간을 별도로 관리한다. SQLite 자체를 암호화 또는 변조 방지 보장으로 간주하지 않는다.

## 대회 중 연결 후보와 대회 이후 확장

| 영역 | 후보와 경계 |
|---|---|
| 통신 | JSON Schema 기반 버전 계약, HTTP 또는 로컬 프로세스, 필요 시 MCP Python SDK. 연결별 허용 동작과 데이터 범위를 분리 |
| 업무 | Cognizant 출처 대조, Arbitrum 승인 검증, RuleLens 규정 시뮬레이션. 독립 시연에는 합성 자료 사용 |
| 음성 | Twilio Media Streams와 WebSocket 또는 사내 Asterisk, SIP, 로컬 음성 인식. 합성 통화 기록부터 시험 |
| AI 연결 | 사내 모델 서버, 전용 클라우드, 외부 API, 혼합 라우팅. Nebius Token Factory 등은 승인된 선택 경로로만 사용 |
| 감시 | Windows Event Log, Defender 경보, 방화벽 기록, psutil. 이후 승인된 장비의 SNMPv3, Syslog, IPFIX와 기존 EDR 경보 수신. 물리 계층은 별도 장비 필요 |
| 데이터 관리 | DBVORA 연동 후보로 구조·크기·보존·백업·복구 결과 표시. 업무 원본은 승인된 저장소가 관리 |
| 조직 운영 | PostgreSQL, OIDC, 기업 IdP, TLS, 필요 시 OPA. 다중 사용자 권한과 복구 시험 후 도입 |
| 운영 측정 | OpenTelemetry, Prometheus, Grafana. 정책 처리 및 모델 응답 지연을 분리하고 p50·p95, 누락, 오탐, 복구 결과 기록 |

연결은 기본 비활성이다. 미연결 브라우저·단말·외부 서비스 내부는 관측 범위 밖이다. 악성코드·침입 경보는 탐지 출처와 확인 상태를 표시한다. 전 계층 실시간 감시나 완전 차단을 주장하지 않는다. 미측정 항목은 그대로 남기고 실연동 시험을 통과한 기능만 실제 연결로 표시한다.
