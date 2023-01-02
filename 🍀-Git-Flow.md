## 🌿 Git Flow 전략
메인 레포에서 브랜치를 형성하는 것이 아닌, 각자 레포를 fork한 후 본인 레포지토리에서 작업 이후 메인 레포지토리에 PR을 요청하는 방식으로 진행합니다.
1. 팀 프로젝트 repo를 포크한다.(이하 팀 레포, DO-NOTTO-DO/NotToDo-iOS)
2. 포크한 개인 repo(이하 개인 repo)를 clone한다.
3. 개인 repo에서 작업하고 `개인 repo`의 원격저장소로 push한다.
    
    개인 레포가 origin으로 연결되어 있을 경우 git push `origin` [작업브랜치명]
    
4. pull request를 통해서 팀 repo로 merge한다.
5. pull 받아야 할 때에는 팀 repo에서 pull 받는다.
    
    git pull `upstream` devlop

<br>
<br>

### 🌱 작업의 전체적인 과정
1. 깃헙에서 이슈 파기
    1. UI 구현 단위, 기능 하나 추가 단위로 가져간다.
    ex) [Feat] 홈 뷰 구현하기
2. local에 있는 develop 최신화하기
    1. git pull `upstream` develop
3. local에 있는 develop 기준으로 작업할 브랜치 파기
    1. 위에서 판 이슈가 1번이었다면, `feature/#1`
4. 작업 및 커밋하기
    1. 커밋은 잘게 쪼게서 하는 연습하기!
    2. 커밋 내용별로 prefix 잘 붙여주기!
    3. 작업 끝나면 PR을 올리지 않더라도 항상 push까지 해주기
    4. push를 해야 다른 팀원의 forked repository에 접근해서 내용을 확인 가능하기 때문!
5. PR 만들기
6. 다른 팀원 코드리뷰 받고, 반영할 내용 반영하기
7. Merge하기
    1. Merge 전에 git pull upstream develop 해서 내용 항상 최신화하기
    2. pull 받은 내용이 프로젝트에서 잘 실행되는지 확인하기
    3. 최종적으로 Merge 전에 다른 팀원들에게 Merge해도 되는지 물어보기
    4. approve 받고 merge하기
    5. 더 이상 사용하지 않는 branch라면 delete branch 해주기