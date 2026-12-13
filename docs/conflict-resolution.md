# 충돌 해결 기록

## 충돌 기록 #1 — README.md의 GitHub Flow 설명과 임시 문구

2026년 12월 14일 · **비자명 충돌** · [PR #15 병합 완료](https://github.com/teamp2-2/codyssey2-2mission/pull/15)

### 1. 참여자

| 참여자 | 작업 브랜치 | 역할 |
| --- | --- | --- |
| 설영빈 (`@youngbin0315`) | `docs/#7-temporary-conflict-branch2` | [PR #14](https://github.com/teamp2-2/codyssey2-2mission/pull/14)에서 충돌 실습용 문구 추가, PR #15 검토 |
| 신재은 (`@jaeeun-y`) | `docs/#8-temporary-conflict-branch1` | [PR #15](https://github.com/teamp2-2/codyssey2-2mission/pull/15)에서 PR 승인 이유 추가, 충돌 공유 및 해결, 최종 병합 |

### 2. 충돌 발생 상황

[공통 조상 ac064fe](https://github.com/teamp2-2/codyssey2-2mission/blob/ac064fe2b8be15de96813e584040c85cd02588e8/README.md)의 마지막 문장은 줄바꿈 없이 끝났다. 설영빈은 이 문장 뒤에 줄바꿈과 실습용 문구를 추가했고, 신재은은 같은 줄에 PR 승인이 필요한 이유를 이어 썼다. 두 변경이 마지막 줄을 포함한 같은 구간(hunk)에 겹쳐 **비자명 충돌**이 발생했다.

[PR #14가 먼저 병합](https://github.com/teamp2-2/codyssey2-2mission/commit/1c95a111f77cdd1f6f79d2234c3bd1d464615bd3)되면서 PR #15를 자동으로 병합할 수 없게 됐다. 신재은은 [PR #15 댓글에 충돌 화면을 첨부](https://github.com/teamp2-2/codyssey2-2mission/pull/15#issuecomment-7679731797)하고 설영빈을 태그해 확인을 요청했다.

### 3. 충돌 마커 원문

공통 조상과 양쪽 README로 재현한 충돌 구간이다. 구분선 위는 [신재은의 작업본](https://github.com/teamp2-2/codyssey2-2mission/blob/0d5c65740fe4e71f6c7c773c2cad25b05564b25f/README.md), 아래는 [PR #14 병합 직후의 main](https://github.com/teamp2-2/codyssey2-2mission/blob/1c95a111f77cdd1f6f79d2234c3bd1d464615bd3/README.md)이다.

```text
<<<<<<< docs/#8-temporary-conflict-branch1
main 브랜치를 항상 배포 가능한 상태로 유지하면서 기능 단위의 짧은 브랜치와 PR로 빠르게 협업할 수 있어 소규모 팀(3~5명)의 작업 추적성과 코드 품질을 높이기에 가장 적합합니다. main 브랜치는 언제든 배포 가능한 상태를 유지해야 하는 기준선입니다. 직접 push 대신 PR과 승인을 거치는 이유는, ① 리뷰어 검증과 자동화 체크로 결함이 main에 유입되는 것을 막아 코드 품질을 지키고, ② 작성자와 승인자가 함께 검토함으로써 한 사람의 실수로 인한 사고를 예방하며 팀 전체가 코드 맥락을 공유하는 공동 책임을 지기 위함입니다. 또한 ③ 이슈(Closes #n), 변경 이유(Why), 리뷰 논의 내역이 PR 단위로 기록되어 추후 장애 분석이나 revert 시 명확한 추적성을 확보할 수 있습니다.
=======
main 브랜치를 항상 배포 가능한 상태로 유지하면서 기능 단위의 짧은 브랜치와 PR로 빠르게 협업할 수 있어 소규모 팀(3~5명)의 작업 추적성과 코드 품질을 높이기에 가장 적합합니다.

(github 충돌 실험을 위한 임시 내용 추가)
>>>>>>> main
```

### 4. 해결 과정 및 선택 이유

1. 두 버전에 공통으로 들어 있는 GitHub Flow 선택 이유와 각자 추가한 문장을 구분했다.
2. 신재은이 작업 브랜치에 `main`을 병합하면서 충돌 구간에서 `main` 쪽을 선택했다. 기존 설명과 실습용 문구를 한 번씩 남기고, 작업 브랜치에서 덧붙인 PR 승인 설명과 충돌 마커는 제거했다.
3. [해결 커밋 a2d0ca4](https://github.com/teamp2-2/codyssey2-2mission/commit/a2d0ca49db719aeb9ed1b04867b898a1f8917439)를 PR #14 병합본과 비교했다. 두 파일은 마지막 줄바꿈 유무만 달랐다.

두 버전을 그대로 합치면 첫 문장이 반복된다. 병합 결과를 보면 먼저 반영된 내용을 유지하면서 중복을 피한 것으로 해석할 수 있다. 당시 선택 이유는 PR 댓글에 별도로 기록되지 않았다.

### 5. 최종 병합 결과

신재은이 PR #15를 [main에 병합](https://github.com/teamp2-2/codyssey2-2mission/commit/cf06599ab06053e596c3dd702c7db4f700cf3c39)했다. 해결 커밋과 [병합 직후 README](https://github.com/teamp2-2/codyssey2-2mission/blob/cf06599ab06053e596c3dd702c7db4f700cf3c39/README.md)의 내용이 일치했고, 충돌 마커가 남아 있지 않았다.

```markdown
- GitHub Flow를 선택한 이유
main 브랜치를 항상 배포 가능한 상태로 유지하면서 기능 단위의 짧은 브랜치와 PR로 빠르게 협업할 수 있어 소규모 팀(3~5명)의 작업 추적성과 코드 품질을 높이기에 가장 적합합니다.

(github 충돌 실험을 위한 임시 내용 추가)
```

### 6. 배운 점 및 재발 방지책

문서 끝에 새 문단을 추가하는 작업도 기존 마지막 줄을 수정하는 작업과 충돌할 수 있다. 공통 문서의 마지막 줄에는 줄바꿈을 유지하고, 편집 전에 같은 문단을 수정할 팀원이 있는지 확인한다. 충돌을 해결할 때는 어떤 문장을 남기기로 했는지와 그 이유를 PR 댓글에 함께 남긴다.

---

## 충돌 기록 #2 — README.md의 팀 목표 선택

2026년 12월 14일 · **비자명 충돌** · [PR #17 병합 완료](https://github.com/teamp2-2/codyssey2-2mission/pull/17)

### 1. 참여자

| 참여자 | 작업 브랜치 | 역할 |
| --- | --- | --- |
| 신재은 (`@jaeeun-y`) | `docs/#8-temporary-conflict-branch1` | [PR #16](https://github.com/teamp2-2/codyssey2-2mission/pull/16)에서 평가 일정 목표 추가, 해결 후 PR #17 병합 |
| 설영빈 (`@youngbin0315`) | `docs/#7-temporary-conflict-branch2` | [PR #17](https://github.com/teamp2-2/codyssey2-2mission/pull/17)에서 팀 목표 추가, 충돌 공유 및 해결 |

### 2. 충돌 발생 상황

두 팀원이 각각 `README.md` 마지막에 `- team goal`을 추가하고 바로 아래에 서로 다른 목표를 작성했다. 신재은의 [PR #16이 먼저 병합](https://github.com/teamp2-2/codyssey2-2mission/commit/a7c77da9a3aac36c9f40fb82f2ca734502750512)되면서 설영빈의 PR #17에서 자동 병합이 막혔다. 같은 파일의 같은 구간(hunk)에 서로 다른 문장을 추가한 비자명 충돌이다.

설영빈은 [PR #17 댓글에 충돌 화면을 첨부](https://github.com/teamp2-2/codyssey2-2mission/pull/17#issuecomment-7680019414)하고 신재은을 태그해 확인을 요청했다.

### 3. 충돌 마커 원문

[공통 조상](https://github.com/teamp2-2/codyssey2-2mission/commit/0efed39e6b131a03b3da8f4174fb405712d9f858)과 양쪽 README를 사용해 Git으로 재현한 충돌 구간이다. 구분선 위는 [설영빈의 작업본](https://github.com/teamp2-2/codyssey2-2mission/blob/7d7e2698ea168f3af113ead989160a6b4a9893ed/README.md), 아래는 [PR #16 병합 직후의 main](https://github.com/teamp2-2/codyssey2-2mission/blob/a7c77da9a3aac36c9f40fb82f2ca734502750512/README.md)이다.

```text
- team goal

<<<<<<< docs/#7-temporary-conflict-branch2
사이렌 탈출하기!!
=======
12/14 까지 2-1 평가3번 완료하기!
>>>>>>> main
```

### 4. 해결 과정 및 선택 이유

1. 두 문구를 비교했다. 신재은의 문구는 12월 14일까지 달성할 구체적인 평가 일정이고, 설영빈의 문구는 팀 전체가 공유하는 목표였다.
2. 두 사람은 README의 `team goal` 항목에 **팀의 공통 목표를 남기기로 합의**했다. 이에 따라 해당 구간에는 `사이렌 탈출하기!!`만 남겼다.
3. 설영빈이 작업 브랜치에 `main`을 병합하면서 충돌 마커와 평가 일정 문구를 제거했다. 충돌 구간 밖에서 신재은이 추가한 줄바꿈은 유지했다. [해결 커밋 75f43e0](https://github.com/teamp2-2/codyssey2-2mission/commit/75f43e0eab3b2f6281f729519961c3ca2580ef58)

### 5. 최종 병합 결과

신재은이 PR #17을 [main에 병합](https://github.com/teamp2-2/codyssey2-2mission/commit/5880dce10993dc6c0020fe52ddf634d38951ba9b)했다. 해결 커밋과 [병합 직후 README](https://github.com/teamp2-2/codyssey2-2mission/blob/5880dce10993dc6c0020fe52ddf634d38951ba9b/README.md)의 파일 내용이 일치했고, 충돌 마커가 남아 있지 않았다.

```markdown
- team goal

사이렌 탈출하기!!
```

### 6. 배운 점 및 재발 방지책

같은 제목을 추가해도 바로 아래의 문장이 다르면 Git이 어느 문구를 남길지 결정할 수 없다. 이번에는 두 문장의 용도를 비교해 공통 목표를 선택했다. 앞으로는 README에 팀의 공통 목표를 적고, 기한이 있는 평가 일정은 이슈에서 관리한다. 같은 문단을 함께 수정해야 할 때는 먼저 담당자와 수정 범위를 정한다.
