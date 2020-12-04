As we are newbie in GitHub, we are going to use simple workflow.  
Yet, we are using code reviews and pull request for our enhancement.

--------------------------------------------------------
# 1. About GitHub
이 글은 이해를 돕기 위한 글이다. 우리 팀의 pull request policy를 보려면 --로 가자.  
참고한 글: https://github.com/cheese10yun/github-project-management
## 1-1. Git & GitHub
먼저 깃과 깃허브에 대해서 정확히 이해하고 있어야한다.  
깃은 소스코드를 버전별로 관리해주는 시스템인 것이고, 깃허브는 깃을 활용하여 버전별로 되어있는 코드를 온라인에 저장하는 것인 셈이다.  
그러면 이러한 그림을 그릴 수가 있다.  
//이미지  
서버에 레포지터리가 존재하고, 로컬 컴퓨터에서 그것은 clone 하여 사용한다.  
## 1-2. Collaborator
깃허브 레포지터리에서 콜라보레이터로 계정을 추가하면 원본 레포지토리 소유자의 권한을 일부 갖게 된다. 공유되는 권한에는 Push, Pull request 수락, Wiki 작성 등등이 있다.
## 1-3. Branches
깃에는 브랜치라는 개념이 존재한다. 레포지터리를 생성하면 기본적으로 마스터 브랜치가 존재한다.  
여기에서 새로운 기능을 만들거나 협업을 할때 브랜치를 많이 사용하는데, 말 그대로 Branch(가지) 인 것이다. 나무에서 가지가 뻗어나가면 서로 다른 길로 진행하듯이 브랜치를 생성하고 내용을 수정하면 마스터 브랜치와 새로운 브랜치는 다른 내용을 가지게 된다. //이미지  
이렇게 하면 새로운 기능을 만들다가도 잘못된 것 같으면 브랜치를 버리고 마스터 브랜치로 돌아갈 수도 있고, 협업을 할때 서로 꼬이는 일이 덜하여 편리하다.  
- **Merge Branch**  
서로 다른 내용을 가지고 있는 브랜치끼리는 합칠 수가 있다. 합친다는 것은 두 개중 하나가 다른 하나로 대체된다는 것이 아니라 서로의 변경사항이 합쳐진다는 것이다.  
```
Branch1: 파일1->파일1'으로 수정
Branch2: 파일2->파일2'으로 수정  
Branch1 <- Branch2 (Merge)  
Branch1,2 상태: 파일1', 파일2'
```
이렇게 파일을 추가/삭제하거나 수정된 사항 모두 합쳐진다. 단, 같은 파일을 수정하고 Merge하면 Merge conflict가 나므로 주의해야한다.  
- **Rebase**  
Rebase는 Branch를 합칠때 Merge하지 않고 한쪽으로 완전히 대체되는 것이다.  

## 1-4. Issue
issue는 깃허브에서 제공하는 기능인데, 새로 추가할 기능, 개선되어야 할 기능, 버그 등등 모든 것이 이슈라고 할 수 있다. issue가 편리한 이유는 issue를 기반으로 하여 Branch를 만들어낼 수 있기 때문이다. 그렇게 하면 이 Branch가 무슨 작업을 하는 브랜치인지 알기도 쉽고, 체계적인 작업이 가능하다.
- **open**  
issue를 생성하면 open되고, 해결되거나 pull request에서 resolved되기 전까지 open된 상태를 유지한다.
- **close**  
issue가 해결/완료되면 close된다.
## 1-5. Issue 기반 Branch 만들기
우선 안드로이드 스튜디오에서 한가지 설정을 바꾸어야한다.  
1. file->settings->Tasks->servers에서 서버를 추가한다.  
2. Host: https://github.com, Repository: eunjijeon11/ctrl_c, API token:은 보내준 API token을 사용  
3. Test를 눌렀을 때 success가 뜨면 세팅을 종료시킨다.  
4. shift+Alt+N을 누르면 Task를 선택할 수 있다. Task를 선책하면 Branch를 생성하는 창이 뜨는데, 여기서 Branch이름은 "[#이슈넘버] 사용자이름(영어로)" 이렇게 짓기로 하자!
```
예시: #3 eunji
```

## 1-6. Pull Request (PR)
pull request는 브랜치를 merge할 때 쓰이는 기능이다. 보통 깃허브에서 오픈소스에 contribution을 할때는 이 방법을 많이 사용한다.  
- **open**   
pull request를 신청(?) 한다는 개념이다. open된 pull request는 원본 소유자가 commit들을 보고 댓글도 달 수 있다. 이것을 코드리뷰라고 한다!
- **close**  
open된 pull request는 원본 소유자나 collaborator들이 수락(Merge 버튼)하거나 거절(reject)할 수 있다.

만약 원본 repository에 collaborator로 추가되어있다면(지금이 그렇다) pull request를 하지않고 바로 push하는 것도 가능하다. 또한 open된 pull request를 수락하는 권한도 주어진다.

-------------------------------------------------------
# 2. Workflow
전체 플로우는 이러하다.  
- 이슈 발급  
- 이슈기반 브랜치에서 작업
- create pull request
- 코드 리뷰
- issue 반영, close