# Workflow
**4ositive Android Project**에서는 아래와 같은 흐름으로 작업을 진행합니다.

0. 해야할 작업들을 issue tab에 적어둡니다.
1. issue tab에 있는 이슈 중에 본인이 작업할 이슈를 골라서 해당 이슈 처리할 것임을 댓글로 표시합니다. (ex: "작업중")
2. 아까 고른 이슈를 작업할 branch를 만듭니다. 만들때 브랜치명은 유저/이슈이름 으로 만듭니다. (ex: sabgilhun/rename_package, 유저 이름만 확실하게하고 이슈명은 편하게) 
3. 해당 이슈에 대한 작업들을 방금 만든 브랜치에서 진행합니다.
4. 작업이 완료되면 Pull request 탭에서 PR을 만듭니다. 이때 'resolve:' 뒤에 작업한 이슈 번호를 적습니다. (ex: resolve: #1)
5. 해당 PR에 대해 1명이상(상대방) approve(OK)하고 CI 통과하면 merge 합니다.