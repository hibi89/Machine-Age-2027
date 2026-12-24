# SOVIA · AX Workspace

Pre-competition design • MACHINE AGE • 2026-12-24

A team lead wants to automate repetitive work without losing control of exceptions. SOVIA identifies a candidate step, previews the proposed action and lets a reviewer decide whether to apply it.

## Demonstration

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
3. REQ-M3 · Use an ORBIT-compatible adapter to simulate assignments in an isolated queue. Bind approval to the exact plan version and input snapshot. Rejected or stale plans cannot execute. No external writes during preview.
4. REQ-M4 · Apply approved assignments to a local demo queue. Persist a unique action key per case and plan version, record each result and retry only failed actions. Report actual processing time separately from projected savings.

## Reuse and evaluation

Potential inputs include Twilio-style transcripts and Cognizant-style task descriptions. An optional Arbitrum receipt may reference a synthetic event only. No account, call or blockchain transaction should be required for the demo. Reuse the event format after a rights check. The new work is the discovery, simulation and supervised execution loop.

Check the 12-case fixture, a changed plan after approval, offline model failure, interrupted execution and replay. Compare manual and assisted runs on identical cases. Report reviewer time, incorrect assignments and duplicate writes.

## Handoff

[Official rules](https://machineage.devpost.com/rules) §6 allow prior foundations and require substantial development during the competition. Preserve this planning baseline. Begin REQ-M1 during the Jan 1–Mar 31, 2027 competition window. Log new commits and distinguish reused components. Prepare a working demo, video, source repository, technical documentation, project description and team information. No implementation, deployment or submission yet.

---

AX Hackathons 2027 — public Haechong development workspace

## SOVIA 연동 설계 · 2026-12-24

**MACHINE AGE · SOVIA의 역할** — 반복되는 대조와 승인 요청을 찾아 ORBIT 연동 방식으로 모의 실행한다. 독립 시연에서는 합성 기록만으로 변경 전후 계획을 비교하고, 승인받은 최신 계획에 한해 로컬 업무함을 갱신한다. 재시도해도 중복 등록이 없어야 한다.

**공통 기반**은 Cognizant의 출처 대조와 Arbitrum의 승인 버전 확인이다. Twilio는 현장 확인이 필요할 때만 연결한다. 전화 연결이 없어도 자료로 확인된 건은 진행하고, 확인이 필요한 건은 보류한다.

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
