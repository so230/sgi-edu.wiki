
1. 기본 GitFlow 전략에서 Release Branch 를 제거
- 참고(기본 GitFlow) : https://techblog.woowahan.com/2553/

2. 기본 브랜치 master, develop 에서 신규기능 개발은 develop 에서 feature 브랜치를 핫픽스(긴급수정) 은 master 에서 hotfix 브랜치를 새성 한다.

3. develop 브랜치 머지는 로컬에서 테스트시 이상이 없을때 작업자가 알아서 진행 한다 (툴에서 허용)

4. master merger 는 github 의 pull request 를 통해 요청 한다.