```
git checkout desc
git rebase main
git checkout main
git merge desc
```


## rebase 충돌
```
git checkout desc
git rebase main
<충돌 파일 적절히 수정>
<커밋 메시지 적절히 작성>
git add .
git rebase --continue
<충돌 파일 적절히 수정>
<커밋 메시지 적절히 작성>
```