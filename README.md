# SOVIA 1.0 · BOA

> 2026-12-26 · 자체 ML 분석 엔진과 IL LABS Quality Engine(QE)은 설계·구현·검수·발표 범위에서 제외한다. 일반 회귀 시험과 대회 필수 기술은 유지한다.

## 확정 구성 · 2026-12-25

ORBIT에서 승인 대기 사건을 열어 AX 워크스페이스에서 배분 변경을 확인한다. 새 승인 뒤 모의 업무함에 한 번만 반영한다.

**검증 설계** — 제품별 테스트에서 권한, 관제 지연과 재연결을 확인한다. 마감 시각과 대기 시간을 기준으로 알린다. 알림은 승인을 해제할 수 없다.

**다음 검증** — 기한 직전·정각·직후와 중복 알림, 관제 지연에서 승인 결과를 대조한다.

[Design](REQUIREMENTS.md) · [Portfolio](https://github.com/hibi89/hackathon-command-center-2026/blob/main/projects/SOVIA.md) · [Engine scope](https://github.com/hibi89/IL-LABS-SOVIA/blob/main/docs/ENGINE-SCOPE.md)

**첫 세대 설계 · 구현과 검증 전**

BOA는 기업이 데이터 유입, 접근, AI 처리, 보존, 반출을 직접 통제하는 SOVIA의 첫 형태다. MACHINE AGE는 이 플랫폼을 처음 통합 시연하는 목표다. 대회 종료 뒤에도 같은 사건 기록과 정책을 바탕으로 연결 범위를 넓힌다.

**ORBIT은 BOA의 통합 관제 화면이다.** 전체 현황, 에이전트, 실행 흐름과 병목, 비용, 승인 대기, 장애와 복구, 권한과 감사를 한 사건 ID로 연결한다. 첫 시연에서는 전체 현황에서 실행 흐름을 따라 승인 대기 사유까지 확인한다. BOA의 몸을 따라 멈춘 지점을 선택하면 AX 워크스페이스에서 근거를 확인하고 조치한다. 같은 기능을 키보드와 텍스트 목록으로도 제공한다.

[전체 기술 스택과 단계별 계획](STACK.md) · [검증 항목](REQUIREMENTS.md)

Pre-competition design • MACHINE AGE • 2026-12-24

A team lead wants to automate repetitive work without losing control of exceptions. SOVIA identifies a candidate step, previews the proposed action and lets a reviewer decide whether to apply it.

## MACHINE AGE · SOVIA 첫 통합 시연

2027년 3월 공개 목표인 **SOVIA**가 출품 제품이다. **AX 워크스페이스**는 SOVIA 내부에서 담당자가 근거와 변경 전후를 비교하고 승인·반려한 뒤 처리 결과를 보는 화면이다.

첫 장면에서 총액 100만 원은 그대로지만 지급 대상이 바뀐다. SOVIA는 이전 승인을 멈추고 중복 물량과 변경된 규정을 보여준다. 담당자가 새 배분을 승인해야 로컬 시연 업무함에 한 번 반영한다. 실제 지급은 없다.

### 독립 개발과 선택 연결

| 역할 | 연결 없이 실행하는 범위 | 필요할 때 연결할 대상 |
|---|---|---|
| 출처 대조 | 합성 자료로 중복 수량과 근거 확인 | Cognizant |
| 전화 확인 | 확인이 필요한 건만 보류 | Twilio |
| 규정 비교 | 버전이 명시된 예시 규정으로 대안 비교 | RuleLens |
| 모의 실행 | SOVIA가 격리된 로컬 업무함에서 결과 예측 | 외부 연결 불필요 |
| 통합 관제 | ORBIT 화면에 로컬 사건 기록 표시 | 독립 ORBIT 서비스의 이벤트 연동 |
| 승인 통제 | 최신 승인 확인과 중복 실행 차단을 항상 적용 | Arbitrum을 통한 외부 검증 |

연결은 기본적으로 꺼 둔다. 각 기능을 SOVIA 쪽 어댑터로 분리하고 MCP는 선택 가능한 연결 방식으로 둔다. 다른 저장소가 없어도 설치·기동·독립 시연이 가능해야 한다. 외부 증명이 필수인 건은 연결이 끊기면 보류한다. 로컬 예시를 실제 검증으로 대체 표시하지 않는다.

[요구사항과 연결 시험](REQUIREMENTS.md) · [인계](HANDOFF.md) · [현재 상태](STATUS.md)

## Demonstration · Independent routing test

Load 12 synthetic service requests. Eight contain a clear routing category, two lack an owner and two share a duplicate reference. Preview eight proposed assignments and four exceptions. Reject one proposal, approve seven, then retry the batch. The local queue should show seven assignments and zero duplicates. This is a target scenario, not a measured result.

## 업무 흐름과 승인 경계

```mermaid
flowchart TD
  A[Event log] --> B[Find repetitive steps]
  B --> C[Simulate routing]
  C --> D{Safe to propose?}
  D -->|No| E[Exception queue]
  D -->|Yes| F{Reviewer approval}
  F -->|Approved and current| G[Apply once locally]
  F -->|Rejected or stale| H[Hold]
  G --> I[Compare results]
```

기존 프로젝트에서 입력 형식과 실행 기록 구조를 재사용할 수 있는지 먼저 확인한다. 새로 개발할 핵심은 반복 작업을 찾고 모의 실행한 뒤 승인된 건만 한 번씩 처리하는 과정이다. 2027년 1월 1일 대회 시작 전에는 기획과 구현 이력을 구분한다.

## Planned implementation during the competition

1. REQ-M1 · Read a CSV event log with case ID, reference, step, owner, category and elapsed seconds. Group repeated steps and rank them by observed effort. Exclude exceptions from savings estimates.
2. REQ-M2 · Use a local model to propose a routing rule with examples and counterexamples. Show evidence and assumptions. Validate against allowed queue names. Missing owners, ambiguous cases, duplicated references and invalid outputs require review.
3. REQ-M3 · Simulate assignments in SOVIA’s isolated local queue. Expose run status to the ORBIT dashboard through read-only events. Bind approval to the exact plan version and input snapshot. Rejected or stale plans cannot execute. No external writes during preview.
4. REQ-M4 · Apply approved assignments to a local demo queue. Persist a unique action key per case and plan version, record each result and retry only failed actions. Report actual processing time separately from projected savings.

## Reuse and evaluation

Local fixtures exercise evidence checks and approval controls. Live providers are optional. An optional Arbitrum receipt may reference a synthetic event only. No account, call or blockchain transaction should be required for the demo. Reuse the event format after a rights check. The new work is the discovery, simulation and supervised execution loop.

Check the 12-case fixture, a changed plan after approval, offline model failure, interrupted execution and replay. Compare manual and assisted runs on identical cases. Report reviewer time, incorrect assignments and duplicate writes.

## Handoff

[Official rules](https://machineage.devpost.com/rules) §6 allow prior foundations and require substantial development during the competition. Preserve this planning baseline. Begin REQ-M1 during the Jan 1–Mar 31, 2027 competition window. Log new commits and distinguish reused components. Prepare a working demo, video, source repository, technical documentation, project description and team information. No implementation, deployment or submission yet.

---

AX Hackathons 2027 — public Haechong development workspace

## SOVIA 연동 설계 · 2026-12-24

**MACHINE AGE · SOVIA의 역할** — 반복되는 대조와 승인 요청을 찾아 격리된 업무함에서 모의 실행한다. ORBIT에서 보류 사유를 선택하면 해당 사건의 AX 워크스페이스가 열린다. 승인과 실행 권한은 SOVIA 서버가 검사한다. 독립 시연에서는 합성 기록만으로 변경 전후 계획을 비교하고, 승인받은 최신 계획에 한해 로컬 업무함을 갱신한다. 재시도해도 중복 등록이 없어야 한다.

**공통 기반**은 출처 대조와 승인 버전 확인이라는 두 규칙이다. Cognizant와 Arbitrum 서비스는 독립 실행에 필요하지 않다. Twilio는 현장 확인이 필요할 때만 연결한다. 전화 연결이 없어도 자료로 확인된 건은 진행하고, 확인이 필요한 건은 보류한다.

### 구매 100개로 보는 연결 순서

| 단계 | 프로젝트 | 판단과 다음 단계 |
|---|---|---|
| 1 | [Cognizant](https://github.com/hibi89/Cognizant-Open-Agentic-Web-2027) | A 60개와 B 40개에서 24개가 겹친다. 확인된 수량은 76개다. |
| 2 | [Twilio](https://github.com/hibi89/Twilio-Voice-AI-Hackathon-2027) | 담당자가 같은 상자라고 정정한다. 부족한 24개는 C에서 조달하는 안을 만든다. |
| 3 | [Nebius · RuleLens](https://github.com/hibi89/Nebius-AI-Builder-2027) | 새 공급처 C에 적용할 조항을 찾아 필요한 검토와 근거를 제시한다. |
| 4 | [Arbitrum](https://github.com/hibi89/Arbitrum-Robinhood-Buildathon-2027) | 총액은 100만 원이지만 A·B 각 60만·40만 원에서 A·B·C 각 60만·16만·24만 원으로 바뀐다. 이전 승인을 차단하고 다시 승인을 받는다. |
| 5 | [MACHINE AGE · SOVIA](https://github.com/hibi89/Machine-Age-2027) | 검토 과정을 조율하고 승인된 최신 계획만 한 번 처리한다. |

같은 주문 번호 아래 근거, 배분표, 규정 버전을 함께 추적한다. 승인 후 어느 하나라도 바뀌면 실행을 멈추고 다시 검토한다. [합성 구매 예제](https://github.com/hibi89/Cognizant-Open-Agentic-Web-2027/blob/main/docs/case-100.json)는 시연용이며 실제 지급은 없다.

각 출품작은 다른 네 서비스 없이 자체 예제로 시연한다. 공통 예제와 기존 설계, 대회 기간에 새로 개발한 기능은 별도로 기록한다. 이 연동 계획은 구현 및 통합 검증 전이다.
