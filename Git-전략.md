## GitHub Flow 전략
<img width="999" alt="image" src="https://github.com/Party-Time-Job/Party-Time-Job/assets/150772344/22b94d59-6938-4643-a92c-94004f3e4cdd">

- 기본적으로 remote repositories에서 rocal repositories로 clone하여 작업합니다.

| 브랜치 | 역할 | 규칙 |
| -- | -- | -- |
| main | 배포 | 사용자들에게 배포하는 버전을 관리한다.<br> develop 브랜치에서 `merge`한다. 
| develop | 공동 개발 | 기능, 버그 수정 등 주요 기록들이 모여있다. <br> feature 브랜치에서 `merge`한다.
| feature | 기능 구현 | 이슈 별로 브랜치를 생성한다. <br> 브랜치명은 `feature-{기능이름}-{상세내용}` <br> `merge` 후에 자동 삭제된다. 