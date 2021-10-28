- 아래의 2가지 그림 참고(최초 1, 2번 진행 후 3번 부터 반복)
![git 전략 그림(2)](https://user-images.githubusercontent.com/31230442/139171112-ddc3d296-94d1-4ac6-a0b9-2487e7bb6d0c.png)
![git 전략 그림(1)](https://user-images.githubusercontent.com/31230442/139171117-397b2c41-dffb-487e-985c-874135dff903.png)

- 전략 관련 로직 설명
```
    1. origin Repository : main / dev 브랜치 생성
    2. 최초 1회 Local로 dev 브랜치 clone 후 directory 이동
      - (local) git clone -b dev xxx.git
      - cd REPO_NAME
    3. 기능별 브랜치 생성(feat/{example})
    4. 개인별 작업 브랜치로 이동
      - git checkout feat/{example}
      - git checkout -b {example}/#?
    5. Local 작업 브랜치 코드 수정 및 commit 진행
      - ({example/#??) git add && git commit
    6. Local 기능 브랜치(feat/{example})에 단순 merge
      - (feat/{example}) git merge {example}/#??
    7. Local 작업 브랜치를 origin 대상 기능 브랜치에 push
      - (feat/{example}) git push origin feat/{example}
      - 이 때, Conflict 발생 시, rebase 후 conflict 해소 이후 push
         - (feat/{example}) git pull --rebase origin feat/{example} 진행 후 conflict 해소, commit, rebase --continue
    8. origin feat/{example} -> origin dev으로 PR
      - PR 리뷰 및 Squash and Merge
      - Conflict 발생 시 - (Local feat/{example}) git pull --rebase origin dev (conflict 해소 후 다시 Push && PR)
      - Conflict 미 발생 시 - (Local feat/{example} -> origin feat/{example}) git push feat/{example} && PR
    9. 배포판 구성 시, origin dev -> origin main 으로 PR
      - create and merge의 경우 origin main -> origin develop으로 fetch 해주어야 함
    10. Local 작업 브랜치 fetch and rebase
    - (Local dev branch) git pull --rebase origin dev
    11. 신규 기능, 3번 부터 반복
```