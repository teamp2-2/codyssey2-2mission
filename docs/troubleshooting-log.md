# Git 트러블슈팅 로그

## 시나리오별 담당자

**커밋을 취소할 때** 먼저 원격에 공유했는지 확인합니다. 푸시 전이라면 B로 마지막 커밋을 취소하고 변경 내용을 스테이징 상태로 유지할 수 있습니다. 이미 팀에 공유했다면 C로 기존 기록을 보존하면서 취소 커밋을 추가합니다.

| 구분 | 명령어 | 담당자 |
| --- | --- | --- |
| A | `git commit --amend` | 신재은 |
| B | `git reset --soft HEAD~1` | 설영빈 |
| C | `git revert` | 신재은 |
| D | `git stash` / `git stash pop` | 설영빈 |

### [유형: stash / stash pop] 문서 작성 중 브랜치 전환 및 작업 복구
- **담당자:** 설영빈 (`@youngbin0315`)
- **역할 및 기여:** D 시나리오 재현 및 복구 검증 (Codex 실행 지원)
- **발생 일시:** 2026-12-14
- **대상 브랜치:** `feature/#5-stash` (이슈 #12)

#### 1. 상황 (Context)
트러블슈팅 절차를 작성하던 중 `main`에 병합된 B 기록을 확인해야 하는 상황을 재현합니다. 작성 중인 내용이 확인 대상에 섞이지 않도록 임시 보관하고, 원래 브랜치로 돌아와 복구합니다.

#### 2. 재현 및 해결 절차 (Steps & Commands)
기존 stash가 없고 이 문서만 수정된 상태에서 시작합니다. 아래 절차를 작성한 뒤 커밋하기 전에 실행했습니다.

```bash
git status --short
git hash-object docs/troubleshooting-log.md
git stash
git stash list
git status --short
git switch main
git log -1 --oneline
git switch -
git stash pop
git status --short
git hash-object docs/troubleshooting-log.md
git stash list
```

#### 3. 결과 (Outcome)
| 시점 | 확인한 내용 |
| --- | --- |
| 보관 전 | `git status --short`의 두 번째 열에 M 표시 (수정 후 스테이징 전) |
| 보관 직후 | 작업 폴더에 변경 없음. 목록에 `stash@{0}: WIP on feature/#5-stash: f24a182` 표시 |
| main 전환 | 최신 커밋 `bfe0357`에서 PR #11 병합과 B 실습 기록 확인 |
| 복귀 및 복구 | `git stash pop` 성공 후 문서가 다시 수정 상태로 표시되고 stash 목록은 비어 있음 |

**실행 결과 발췌** · 보관 전과 복구 직후의 파일 해시가 일치했습니다. 복구한 절차는 [488e9b9](https://github.com/teamp2-2/codyssey2-2mission/commit/488e9b9)에 별도로 커밋했습니다.

```text
보관 전      dfcd351082d1a8b1d044f2251f1efee841ee06e7
Dropped refs/stash@{0} (c6e94ed90f4f2475435ec3464aca15209b1ccc1c)
복구 직후    dfcd351082d1a8b1d044f2251f1efee841ee06e7
```

#### 4. 주의점과 선택 이유 (Cautions)
- 미완성 문단을 커밋하지 않고 다른 브랜치의 문서를 확인하기 위해 `git stash`를 사용했습니다. 한 번 복구하면 보관본이 더 필요하지 않아 `pop`을 선택했습니다. 보관본을 남기려면 `apply`를 사용합니다.
- 기존 보관본이 있으면 복구 전에 목록과 대상 브랜치를 확인합니다. 기본 stash에는 새 미추적 파일이 포함되지 않습니다.
- 복구 중 충돌하면 보관본이 남습니다. 다시 pop하기 전에 충돌을 해결하고 복구 내용을 확인합니다.

---

### [유형: reset --soft] 푸시 전 로컬 커밋 취소 및 변경 내용 유지
- **담당자:** 설영빈 (`@youngbin0315`)
- **역할 및 기여:** B 시나리오 재현 및 스테이징 상태 검증 (Codex 실행 지원)
- **발생 일시:** 2026-12-14
- **대상 브랜치:** `feature/#10-reset-soft` (이슈 #10)

#### 1. 상황 (Context)
실행 결과를 추가하기 전에 이 문서의 B 초안을 먼저 커밋했습니다. 초안을 스테이징 상태로 유지하면서 결과까지 한 커밋에 담기 위해 `--soft`를 선택했습니다.

#### 2. 재현 및 해결 절차 (Steps & Commands)
최신 `origin/main`에서 만든 개인 작업 브랜치에서 B 초안만 작성한 뒤 실행했습니다.

```bash
git add -- docs/troubleshooting-log.md
git commit -m "docs: 로컬 커밋 취소 시나리오 초안 작성" -- docs/troubleshooting-log.md
git log -2 --oneline
# b3ab5da docs: 로컬 커밋 취소 시나리오 초안 작성
# 0a4250a Merge pull request #8 from teamp2-2/feature/#2-intro-jaeeun

git reset --soft HEAD~1
git log -1 --oneline
# 0a4250a Merge pull request #8 from teamp2-2/feature/#2-intro-jaeeun
git status --short
# M  docs/troubleshooting-log.md
git diff --cached --stat
git reflog -2 --oneline
# 0a4250a HEAD@{0}: reset: moving to HEAD~1
# b3ab5da HEAD@{1}: commit: docs: 로컬 커밋 취소 시나리오 초안 작성
```

#### 3. 결과 (Outcome)
브랜치가 부모 커밋 `0a4250a`로 돌아갔습니다. 상태 출력 첫 열의 `M`은 수정분이 스테이징되어 있다는 뜻입니다. 취소 직후 `git write-tree` 결과가 초안 커밋의 트리와 같았고, `git diff --exit-code`도 0을 반환했습니다. 초안은 스테이징 영역과 작업 파일에 모두 남았습니다.

#### 4. 주의점 (Cautions)
실행 전에 현재 브랜치와 직전 커밋이 아직 공유되지 않았는지 확인합니다. 공유된 변경을 취소할 때는 `revert`를 사용합니다. 취소 후 추가한 결과 문단은 다시 스테이징해야 다음 커밋에 포함됩니다.

#### 5. 추가 실습 기록 · 공유한 기준 커밋에서 재현

담당자 표를 먼저 푸시한 뒤, 설명 초안에서 이미 공유한 커밋의 처리 기준이 빠진 상황을 재현했습니다. 초안만 취소하고 B와 C의 차이를 보완했습니다. 위 1~4절의 첫 실습과 별개의 실행입니다.

| 순서 | 커밋 | 확인할 내용 |
| --- | --- | --- |
| ① 기본 문서 | [48db680](https://github.com/teamp2-2/codyssey2-2mission/commit/48db680) | 담당자 표 추가 후 푸시 |
| ② 로컬 초안 | `77135c2` | 설명 한 줄을 추가하고 푸시하지 않음 |
| ③ 취소 | `48db680` | HEAD만 이전 위치로 이동하고 초안 유지 |
| ④ 보완본 | [63a1071](https://github.com/teamp2-2/codyssey2-2mission/commit/63a1071) | 공유 여부에 따른 선택 기준을 보완해 푸시 |

> **왜 GitHub에서 `77135c2`를 찾을 수 없나요?** 이 초안은 푸시 전에 로컬에서 취소했습니다. GitHub에서는 기준 커밋 `48db680` 다음에 보완본 `63a1071`이 이어집니다.

**실제 터미널 출력 발췌**

```text
$ git log -2 --oneline
77135c2 docs: 로컬 커밋 취소 시점 설명 추가
48db680 docs: 트러블슈팅 로그에 시나리오별 담당자 표 추가 (#10)
$ git rev-parse 'HEAD^{tree}'
baacec5973568014001a37bbcef22949e88fa823
$ git reset --soft HEAD~1
$ git status --short
M  docs/troubleshooting-log.md
$ git write-tree
baacec5973568014001a37bbcef22949e88fa823
$ git reflog -2 --oneline
48db680 HEAD@{0}: reset: moving to HEAD~1
77135c2 HEAD@{1}: commit: docs: 로컬 커밋 취소 시점 설명 추가
```

취소 직후의 `git reflog`에서 `HEAD@{0}`은 `48db680`으로 돌아간 기록이고, `HEAD@{1}`은 초안 `77135c2`를 만든 기록입니다. 이후 커밋이 추가되면 이 번호는 달라집니다.

두 트리 ID가 일치하므로 취소 직후 스테이징된 내용은 초안과 같습니다. 작업 파일과 스테이징 영역을 비교한 `git diff --exit-code`도 종료 코드 0을 반환했습니다. 설명을 보완한 뒤 `git add -- docs/troubleshooting-log.md`로 이 파일만 다시 올려 커밋했습니다.

---

### [유형: revert] 리뷰 피드백 미반영 상태로 병합된 PR 커밋의 원격 히스토리 보존 취소
- **작성자:** 신재은 (`@jaeeun-y`)
- **역할 및 기여:** 원격(`main`) 브랜치 오병합(Premature Merge) 사고 대응 주도, GitHub Revert PR 생성 및 `troubleshooting-log.md` 재현 절차 문서화
- **발생 일시:** 2026-12-14
- **대상 브랜치:** `main` (관련 PR: `#4` → Revert PR: `#6`)

#### 1. 상황 (Context)
- 개인 소개 문서(`team/jaeeun.md`) 작성 PR에서 팀원으로부터 코드 리뷰 코멘트를 받았으나, 리뷰 피드백을 반영한 추가 커밋을 푸시하기 전에 실수로 먼저 **Merge pull request** 버튼을 눌러 `main` 브랜치에 병합해 버린 상황.
- 이미 원격 저장소(`origin/main`)에 반영되어 팀원과 공유된 커밋이므로, 히스토리를 강제로 지우는 `git reset`을 사용하면 팀원과의 커밋 이력이 어긋나는 문제가 발생합니다. 따라서 기존 커밋 기록을 유지하면서 변경 사항만 안전하게 되돌리는 `revert`가 필요했습니다.

#### 2. 재현 및 해결 절차 (Steps & Commands)
*(GitHub 웹 UI의 Revert PR 기능을 통해 수행했으며, 로컬 CLI로 동일하게 재현·확인하는 절차는 다음과 같습니다.)*

```bash
# 1) main 브랜치 최신화 및 잘못 병합된 머지 커밋 해시 확인
git checkout main
git pull origin main
git log --oneline -n 3
# 출력 예시: a1b2c3d Merge pull request #2 from jaeeun-y/feat/#2-intro-jaeeun

# 2) Revert 전용 브랜치 생성 및 머지 커밋 되돌리기 실행
# (-m 1 옵션: 머지 커밋의 첫 번째 부모인 main 브랜치 상태를 기준으로 되돌림)
git checkout -b revert/#2-undo-premature-merge
git revert -m 1 a1b2c3d

# 3) 원격 저장소에 Revert 브랜치 푸시 후 PR 생성 및 팀원 Approve를 거쳐 병합
git push origin revert/#2-undo-premature-merge

### [유형: amend] 원격 푸시(Push) 전 직전 커밋 메시지 규칙 위반 및 오타 수정
- **작성자:** 신재은 (`@jaeeun-y`)
- **역할 및 기여:** 로컬 브랜치 커밋 메시지 규칙(`타입: 작업 요약`) 준수 여부 점검, `git commit --amend`를 통한 직전 커밋 수정 및 재현 가이드 문서화
- **발생 일시:** 2026-12-14
- **대상 브랜치:** `feature/#2-intro-jaeeun`

#### 1. 상황 (Context)
- 로컬 브랜치에서 작업 내용을 커밋한 직후, 원격 저장소(`origin`)에 `git push`를 실행하기 전에 직전 커밋 메시지가 팀 컨벤션(`CONTRIBUTING.md`의 `타입: 작업 요약` 형식)에 어긋나거나 오타가 포함된 것을 발견한 상황입니다.
- 불필요하게 `"fix: 커밋 메시지 오타 수정"` 같은 의미 없는 추가 커밋을 쌓지 않고, 아직 로컬에만 존재하는 직전 커밋을 깔끔하게 덮어써서 정리하기 위해 `git commit --amend`를 사용했습니다.

#### 2. 재현 및 해결 절차 (Steps & Commands)
```bash
# 1) 현재 브랜치 상태 및 직전 커밋 메시지·해시 확인 (원격 푸시 전인지 확인)
git status
git log --oneline -n 2
# 출력 예시: d4e5f6a 문서 수정함  <-- 규칙(타입: 요약)에 어긋난 메시지

# 2) 직전 커밋 메시지를 팀 컨벤션에 맞게 수정 (파일 변경 없이 메시지만 덮어쓰기)
git commit --amend -m "docs: revert 트러블슈팅 시나리오 기록 추가"

# 3) 수정된 커밋 메시지 및 변경된 커밋 해시 확인
git log --oneline -n 2
# 출력 예시: 9f8e7d6 docs: revert 트러블슈팅 시나리오 기록 추가

# 4) 원격 저장소 브랜치에 최초 푸시
git push -u origin feature/#2-intro-jaeeun