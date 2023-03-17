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