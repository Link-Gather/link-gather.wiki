# 브랜치는 항상 개인 브랜치에서 작업 후 develop에 머지해서 확인 후 pr을 통해 main브랜치로 머지한다.

### ex) 게시판 작업을 할때 순서
1. 개인 브랜치 생성 -> git checkout -b post
2. 개인 브랜치에서 작업 후 커밋 -> git commit -m "feat: add post function"
3. develop 브랜치에 머지 -> git checkout develop, git merge post, git push
4. 로컬에서 확인 후 pr (develop 서버가 있으면 좋겠지만...)

리뷰어는 develop 브랜치를 pull 하여 동작을 확인한다.