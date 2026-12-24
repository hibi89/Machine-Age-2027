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
