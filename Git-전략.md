## Git Branch 전략
| 브랜치 | 역할 | 규칙 |
| -- | -- | -- |
| main | 배포 | 사용자들에게 배포하는 버전을 관리한다.<br> develop 브랜치에서 `merge`한다. 
| develop | 공동 개발 | 기능, 버그 수정 등 주요 기록들이 모여있다. <br> feature 브랜치에서 `merge`한다.
| feature | 기능 구현 | 이슈 별로 브랜치를 생성한다. <br> 브랜치명은 `feature-{기능이름}-{상세내용}` <br> `merge` 후에 자동 삭제된다. 


## Pull Request 규칙
1. PR은 모든 내용을 채워서 올린다.
    - PR 메시지는 템플릿에 맞춰서 올린다.
    - close #{이슈 번호}를 작성하여 PR merge와 동시에 이슈가 닫히도록 한다.
    - Assignees(본인), Reviewers(팀원 모두), Label을 모두 선택한다.
2. PR을 올리고 팀원들에게 바로 말한다.
3. 팀원의 PR이 올라오면 최대한 빠르게 확인한다.
4. 모든 PR에 간단하게라도 코드리뷰를 남긴다.

## Merge 규칙
1. Approve가 2명 이상일 때 merge 한다.
2. 모든 merge는 `squash and merge`로 한다.