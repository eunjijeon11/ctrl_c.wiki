In this page, we are introducing git & github.  
Through this, you can understand deeper about our following workflow.

목차  
- [about github](#1.-about-github)
- [workflow](#2.-workflow)
- [schedule](#3.-schedule)

--------------------------------------------------------
# 1. About GitHub
이 글은 이해를 돕기 위한 글이다.   
참고한 글: https://github.com/cheese10yun/github-project-management  
깃허브 설명서: https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests
## 1-1. Git & GitHub
먼저 깃과 깃허브에 대해서 정확히 이해하고 있어야한다.  
- 깃: 소스코드를 버전별로 관리해주는 시스템  
- 깃허브: 깃을 활용하여 코드를 온라인에 저장하는 서버나 저장소라고 생각하면 될 것 같다. 깃허브 내에서 제공하는 여러 기능을 활용하면 더 효율적인 작업이 가능하다.  
![local&clone](https://www.google.com/url?sa=i&url=https%3A%2F%2Ftrailhead.salesforce.com%2Fen%2Fcontent%2Flearn%2Fprojects%2Fdevelop-app-with-salesforce-cli-and-source-control%2Fadd-salesforce-dx-project-to-source-control&psig=AOvVaw1lzoAiH-l5eqiWc9uSIJX4&ust=1608793020946000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCMjb4srE4-0CFQAAAAAdAAAAABAD)  
서버(깃허브)에 레포지터리가 존재하고, 로컬 컴퓨터에서 git을 이용해 그 레포지터리를 clone 하여 사용한다.  
- **clone**  
깃허브에 있는 레포지터리를 로컬 컴퓨터로 받아올 수 있다. 단순한 다운로드의 개념이 아니라 서버와 로컬 컴퓨터가 서로 연결이 되어있다!  

    git bash 명령어:  

    ```
    $ git clone (url)
    ```
    이 작업은 이미 첫 시간에 다 했었다.
- **commit**✔  
작업이 한단락 마무리 되었을 때 하는 것으로, 로컬 브랜치에는 바로 반영이 되지만 서버에 있는 브랜치(origin)에는 push후에 반영이 된다.  
    ```
    $ git commit -m (커밋 메세지)
    ```
- **pull**📥  
clone한 레포지터리에 다른 사람의 변경사항을 가져오고 싶을 때 사용한다.  
    ```
    $ git pull
    ```
- **push**📤  
commit한 내용을 서버에 반영하는 것이다. 따라서 commit이 먼저 이뤄져야 push가 가능하다.  
    ```
    $ git push
    ```

## 1-2. Collaborators👬
깃허브 레포지터리의 콜라보레이터가 되면 레포지토리 소유자의 권한을 일부 갖게 된다. 공유되는 권한에는 Push, Merge Pull request, Wiki 작성 등등이 있다.  
+현재 우리 팀원은 전부 collaborator로 설정되어있다.
## 1-3. Branches🔱
깃에는 브랜치라는 개념이 존재한다.  
브랜치는 말 그대로 Branch(가지)인데, 나무에서 가지가 뻗어나가면 서로 다른 길로 진행하듯이 마스터 브랜치와 다른 내용을 가지는 브랜치를 생성할 수 있다.  
![branch](https://www.google.com/url?sa=i&url=https%3A%2F%2Fvelog.io%2F%40cos%2FGithub%25EC%2597%2590%25EC%2584%259C-%25ED%2598%2591%25EC%2597%2585%25ED%2595%2598%25EB%258A%2594-%25EB%25B0%25A9%25EB%25B2%2595&psig=AOvVaw1vso9SVD0AGQYkmKwMiEsW&ust=1608792937405000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCOC0ifnE4-0CFQAAAAAdAAAAABAD)  
이렇게 하면 새로운 기능을 만들다가도 잘못된 것 같으면 브랜치를 버리고 마스터 브랜치로 돌아갈 수도 있고, 협업을 할때 서로 꼬이는 일이 덜하여 편리하다.  
- **origin & local**  
브랜치에는 주가지 종류가 있다. origin은 서버에 올라와있고 모두가 공유하는 브랜치이고, local은 자기 컴퓨터에서만 볼 수 있는 브랜치이다. origin 브랜치는 origin/master 이런식으로 표시된다.
- **Merge Branch**  
서로 다른 내용을 가지고 있는 브랜치끼리는 합칠 수가 있다. 합친다는 것은 두 개 중 하나가 다른 하나로 대체된다는 것이 아니라 서로의 변경사항이 합쳐진다는 것이다.  
    ```
    Branch 1 상태: 파일1, 파일2
    Branch 1에서 파생된 Branch 2 생성.
    Branch1: 파일1->파일1'으로 수정
    Branch2: 파일2->파일2'으로 수정  
    Branch1 <- Branch2 (Merge)  
    Branch1,2 상태: 파일1', 파일2'
    ```  
    이렇게 파일을 추가/삭제하거나 수정된 사항 모두 합쳐진다. 단, 같은 파일을 수정하고 Merge하면 Merge conflict가 나므로 주의해야한다.  
    브랜치를 머지하는 방법은 대표적으로 pull request가 있다.
- **Rebase** (re+base)  
Rebase는 Branch를 합칠때 Merge하지 않고 한쪽으로 완전히 대체되는 것이다. master 브랜치에서 새 브랜치를 따서 작업을 하다가 돌아가고 싶을 때는 master브랜치로 rebase 하면 된다.

## 1-4. Issue💬
issue는 깃허브에서 제공하는 기능인데, 새로 추가할 기능, 개선되어야 할 기능, 버그 등등 모든 것이 이슈라고 할 수 있다. 누구나 작성할 수 있다.  
이슈를 생성하면 각 이슈마다 #2 같이 번호가 붙는다. 번호는 이슈 각의 고유적인 것으로, 이슈넘버라고 한다.  
issue가 편리한 이유는 issue를 기반으로 하여 Branch를 만들어낼 수 있기 때문이다. 그렇게 하면 이 Branch가 무슨 작업을 하는 브랜치인지 알기도 쉽고, 체계적인 작업이 가능하다.
- **open**💌  
issue를 생성하면 open되고, 해결되기 전까지 open된 상태를 유지한다.
- **close**✉  
issue가 해결/완료되면 close된다.  

이슈에는 그 이슈를 담당할 사람(assignee), 이슈의 종류(labels), 프로젝트, 릴리즈될 버전정보(milestone) 등을 설정할 수도 있다. 이슈 탭에서 볼 수 있다.  
링크: https://github.com/eunjijeon11/ctrl_c/issues
## 1-5. Issue 기반 Branch 만들기 **✨중요✨**
우선 안드로이드 스튜디오에서 한가지 설정을 바꾸어야한다.  
1. file->settings->Tasks->servers에서 서버를 추가한다.  
2. Host: https://github.com, Repository: eunjijeon11/ctrl_c, API token:은 보내준 API token을 입력칸에 쓴다.  
3. Test를 눌렀을 때 success가 뜨면 세팅을 종료시킨다.  
4. shift+Alt+N을 누르면 Task를 선택할 수 있다. Task를 선책하면 Branch를 생성하는 창이 뜨는데, 여기서 Branch이름은 "사용자이름(영어)_#이슈넘버" 이렇게 짓기로 하자!
    ```
    예시: eunji_#3
    ```
    branch를 생성할 때 보면 master 브랜치에서 만들것인지, origin/master에서 만들것인지를 정할 수 있다. origin/master를 선택하자!
## 1-6. Pull Request (PR)
pull request는 브랜치를 merge할 때 쓰이는 기능이다. PR도 이슈의 일종이어서 고유 넘버가 붙는다.
- **open**  
pull request를 신청(?) 한다는 개념이다. open된 pull request는 원본 소유자가 commit들을 보고 댓글도 달 수 있다.
- **close**  
open된 pull request는 원본 소유자나 collaborator들이 수락(Merge 버튼)하거나 거절(reject)하면 close 된다.

만약 원본 repository에 collaborator로 추가되어있다면(지금이 그렇다) pull request를 하지않고 바로 push하는 것도 가능하다. 또한 open된 pull request를 수락하는 권한도 주어진다. 하지만 pull request를 사용하는걸 권장한다.

-------------------------------------------------------
# 2. Workflow  

**전체 흐름은 이러하다:**  
1. 이슈 발급(분배)
2. 이슈기반 브랜치에서 작업
3. 작업이 끝나면 pull request
4. 코드 리뷰
5. pull request 반영(Merge), issue close 
6. 반복

______________________________
## 2-1. 이슈 발급
이슈를 사용하여 작업을 분배해놓았다. 자신이 assignee로 설정되어 있는 이슈를 작업하면 된다. 체크리스트를 만들어 놓았으니, 잘 따라가면서 작업하면 될 것이다😀(체크도 가능)  

+만약 추후에 issue를 추가하고 싶으면 추가하여도 된다(추가 기능, 버그제보)
## 2-2. 이슈기반 브랜치에서 작업  
[위의 설명글](#1-5.-issue-기반-branch-만들기-✨중요✨)에서 issue 기반 branch 만드는 법을 참고하여 자신의 issue를 해결해나간다.  
- **중간에 어려운 부분이 생겨서 도움을 받고 싶을 때, 코드를 공유하는 좋은 방법:**  
    1. 자기 브랜치에 push를 한 다음에, pull request에 가서 new pull request를 누른다.  
    2. base: master ⬅ compare: _____이 부분에 자기 브랜치를 선택한다.  
    3. create pull request를 한 번 누르면 title과 comment를 쓰는 란이 나온다. 뭐가 문제인지 잘 설명하고, logcat에 에러가 났다면 comment에 에러를 복붙하자. 마지막 부분에 "issue: #이슈넘버"를 적어주자.
    4. 다시 create pull request를 선택한다.
    5. 성공하면 pull request 된 화면으로 넘어오는데, 절대로 절대로 merge 버튼을 누르면 안된다!(우리는 모두 merge 권한이 있으니 조심!)
    6. 톡방에 질문이 있다고 올린다.
    7. 코드리뷰를 받는다
## 2-3. 작업이 끝나면 PR
**📌pull request policy**
- issue에 대한 작업이 완전히 끝났고, 오류가 나지 않음을 확인했다면 PR을 한다.  
- comment 부분에 "issue:" 대신 "resolved: #이슈넘버"를 적는다. comment에는 자신이 어떤 작업을 했는지 적으면 좋다.  
그 외에는 위에서 질문할 때와 크게 다를 것 없이 pull request를 하면 된다.  
- 1명 이상에게 리뷰를 받아야지 merge가 가능해지도록 설정해두었다.  
- 톡방에 끝났다고 알린다.
## 2-4. 코드리뷰
>이 부분은 조금 내 욕심이긴 한데..ㅎㅎ 보통 큰 회사를 가면 시니어 개발자들이 주니어 개발자에게 가르침을 주거나 어떤 코드가 더 좋은지 토론을 할 때 코드리뷰를 많이 한다! 특히 이번 프로젝트에서는 각자 맡은 부분의 기능이 크게 다르지 않아서, 1학년 친구들에게는 다른 사람은 이 부분을 왜 이렇게 썼는지 알아보는 것도 괜찮은 경험일 것 같다😅  

open된 상태의 pull request에 들어가서 상대의 코드를 보고 댓글을 남기면 된다. 코드 줄에 댓글을 남길 수도 있다.
## 2-5. PR 반영, issue close
코드리뷰를 통해서 이 코드가 괜찮다고 생각이 되면 Merge를 할 것이다. (거부할 수도 있다)  
resolved가 쓰여있었으면 issue가 자동으로 종료될 것이다.
## 2-5-1. 백엔드 작업
현재 issue에 있는 작업내용은 프론트엔드(눈에 보이는 영역)들이다. 완료되면 데이터베이스와 연동하는 백엔드 issue를 배분해 줄 것이다.

----------------------------------------------------
# 3. Schedule
- **셤 끝~1.3:**  
    - 초보자들은 안드로이드 스튜디오를 다루는 법을 배우는 시간을 가진다.  
    https://www.youtube.com/playlist?list=PLC51MBz7PMyyyR2l4gGBMFMMUfYmBkZxm  
    1강, 2강, 3강, 5강, 6강, 12강을 보면 된다. 12강이 리사이클러뷰에 관한 내용이다. 새로운 파일을 만들어서 하루에 하나씩 해보면 좋을 것 같다.(짧음)  
    - 디자인팀은 이 사이에 레이아웃을 완성하고 id 부여를 마쳐야한다. 디자인은 안 들어가도 괜찮다. 
    - 디자인과 기초적인 작업을 할 것이기 때문에 이 기간에는 새로운 브랜치를 따지 않는다.
- **1.4~1.15:**  
각자 이슈를 맡아서 작업한다. 빨리 끝난 사람은 백엔드까지 끝내면 좋을 것 같다.
- **1.16~1.25:**  
백엔드 작업을 한다.
- **1.26~1.31:**  
직접 사용해보고 불편한 점이 있으면 제보한다.
- **2.1~제출일:**  
최대한 빨리 작업해서 2월 초에는 끝내는게 목표이다!