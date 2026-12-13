# 충돌 해결 기록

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
