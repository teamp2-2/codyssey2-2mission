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