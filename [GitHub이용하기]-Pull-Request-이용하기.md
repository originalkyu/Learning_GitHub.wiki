GitHub 사용 흐름
```
git branch s1
git checkout s1

<파일 수정 및 추가 작업>

git add .
git commit -m "s1 파일 수정"
git push origin s1

<원격 repository에서 pull request 요청하기>
<원격 repo에서 pull request를 허락하고 main에 merge함>

git checkout main
git pull
git branch -d s1
```

### pull request 하는 법
GitHub에서 요청을 보낸 repository에 접속하면 'compare&pullrequest' 버튼이 보입니다.  
버튼을 누르고 메시지를 작성 후 'create pull request' 버튼을 누르면 pull request를 할 수 있습니다.  

만약 버튼이 눌리지 않는다면 branch 버튼을 누르고 자신의 branch를 찾은 후 pull request를 만들 수 있습니다.  

### 지난 pull request 보기
원격 리포지토리에서 pull request를 누르고 closed를 누르면 지난 pull request를 확인할 수 있습니다.