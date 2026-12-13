# 📋 B2-2 Git 협업 미션 최종 제출서 (SUBMISSION)

## 1. 프로젝트 및 팀원 정보
- **저장소 URL:** https://github.com/teamp2-2/codyssey2-2mission
- **협업 전략:** GitHub Flow (`main` 브랜치 보호 규칙 적용 — 직접 push 금지, 최소 1인 Approve 필수)
- **팀원 구성:**
  - **팀원 1:** 신재은 (`@jaeeun-y`)
  - **팀원 2:** 설영빈 (`@youngbin0315`)

---

## 2. 팀원별 PR · 코드 리뷰 · 피드백 반영 증빙

### 🧑‍💻 팀원 1: 신재은 (`@jaeeun-y`)
- **병합된 PR 목록 (2개 이상):**
  1. [PR #1 - 협업 기본 문서 및 템플릿 세팅](https://github.com/teamp2-2/codyssey2-2mission/pull/1) (`Closes #1`)
  2. [PR #4 - 신재은 개인 소개 문서 작성](https://github.com/teamp2-2/codyssey2-2mission/pull/4) (`Closes #2`)
  3. [PR #8 - 트러블슈팅 로그(revert, amend) 작성](https://github.com/teamp2-2/codyssey2-2mission/pull/8) (`Closes #이슈번호`)
  4. [PR #충돌PR번호 - 머지 충돌 해결 및 문서 반영](https://github.com/teamp2-2/codyssey2-2mission/pull/충돌PR번호) (`Closes #이슈번호`)
- **작성한 코드 리뷰 (2개 이상):**
  1. [PR #10 코드 리뷰](https://github.com/teamp2-2/codyssey2-2mission/pull/10) — `Closes #10` 이슈 연동 문법 수정 및 `reset --soft` 기록 가독성 보완 제안
  2. [PR #12 코드 리뷰](https://github.com/teamp2-2/codyssey2-2mission/pull/12) — `git stash pop` 충돌 발생 시 `git stash drop` 주의사항 추가 제안
- **본인 PR에 리뷰 피드백 반영 사례 (1회 이상):**
  - [PR #4 리뷰 반영 커밋](https://github.com/teamp2-2/codyssey2-2mission/pull/4) — 리뷰어 피드백 반영하여 개인 소개 문서 내용 보완 후 재병합

### 🧑‍💻 팀원 2: 설영빈 (`@youngbin0315`)
- **병합된 PR 목록 (2개 이상):**
  1. [PR #번호 - 설영빈 개인 소개 문서 작성](https://github.com/teamp2-2/codyssey2-2mission/pull/번호) (`Closes #번호`)
  2. [PR #11 - 트러블슈팅 로그(reset --soft) 시나리오 작성](https://github.com/teamp2-2/codyssey2-2mission/pull/11) (`Closes #10`)
  3. [PR #12 - 트러블슈팅 로그(stash) 시나리오 작성](https://github.com/teamp2-2/codyssey2-2mission/pull/12) (`Closes #번호`)
- **작성한 코드 리뷰 (2개 이상):**
  1. [PR #4 코드 리뷰](https://github.com/teamp2-2/codyssey2-2mission/pull/4) — 개인 소개 문서 피드백 및 Approve
  2. [PR #8 코드 리뷰](https://github.com/teamp2-2/codyssey2-2mission/pull/8) — `revert` 및 `amend` 트러블슈팅 로그 검토 및 Approve
- **본인 PR에 리뷰 피드백 반영 사례 (1회 이상):**
  - [PR #11 리뷰 반영 커밋](https://github.com/teamp2-2/codyssey2-2mission/pull/11) — 리뷰 코멘트를 반영하여 `Closes #10` 연동 형식 및 설명 보완

---

## 3. 의도적 머지 충돌(Merge Conflict) 해결 내역 (총 2회)
상세 충돌 마커 원문 및 합의 기준은 [`docs/conflict-resolution.md`](./docs/conflict-resolution.md)에 기록했습니다.

| 회차 | 유형 | 대상 파일 | 관련 PR | 해결 담당 | 요약 |
| :---: | :---: | :--- | :---: | :---: | :--- |
| **1회차** | 비자영 충돌 | `README.md` (핵심 목표/룰) | [PR #번호](https://github.com/teamp2-2/codyssey2-2mission/pull/번호) | `@jaeeun-y` | 동일 섹션 동시 수정 충돌 발생 후 양측 핵심 규칙을 통합하여 해결 |
| **2회차** | 구조/문구 충돌 | `README.md` (회고/개요) | [PR #번호](https://github.com/teamp2-2/codyssey2-2mission/pull/번호) | `@youngbin0315` | 동일 문단 수정 충돌 발생 후 팀 합의 기준으로 정리하여 해결 |

---

## 4. Git 트러블슈팅 4종 실습 및 문서화 내역
전체 재현 명령어 및 검증 로그는 [`docs/troubleshooting-log.md`](./docs/troubleshooting-log.md)에 기록했습니다.

| 명령어 유형 | 실습 시나리오 요약 | 담당자 | 관련 PR |
| :---: | :--- | :---: | :---: |
| **`revert`** | 리뷰 반영 전 오병합된 PR 커밋을 원격 히스토리 보존하며 취소 | `@jaeeun-y` | [PR #8](https://github.com/teamp2-2/codyssey2-2mission/pull/8) |
| **`amend`** | 원격 푸시 전 직전 커밋 메시지 컨벤션 오류 수정 | `@jaeeun-y` | [PR #8](https://github.com/teamp2-2/codyssey2-2mission/pull/8) |
| **`reset`** | 푸시 전 로컬 초안 커밋 취소(`--soft`) 및 스테이징 상태 유지 검증 | `@youngbin0315` | [PR #11](https://github.com/teamp2-2/codyssey2-2mission/pull/11) |
| **`stash`** | 브랜치 전환 전 미완성 작업 임시 보관 및 `pop` 복구 검증 | `@youngbin0315` | [PR #12](https://github.com/teamp2-2/codyssey2-2mission/pull/12) |

---

## 5. 최종 자체 점검 체크리스트
- [x] `main` 브랜치 보호 규칙(직접 push 차단, PR 리뷰 승인 필수)이 정상 작동하는가?
- [x] 모든 PR이 이슈와 연동(`Closes #n` 또는 `Reverts`)되어 추적 가능한가?
- [x] 팀원 전원(2명)이 각각 PR 2개 이상 병합, 코드 리뷰 2개 이상, 리뷰 반영 1회 이상을 완료했는가?
- [x] 비자영 충돌을 포함한 총 2회의 머지 충돌을 해결하고 `docs/conflict-resolution.md`에 기록했는가?
- [x] `amend`, `reset`, `revert`, `stash` 4가지 트러블슈팅을 모두 수행하고 `docs/troubleshooting-log.md`에 기록했는가?