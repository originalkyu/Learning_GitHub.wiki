```
git stash
```
* 수정했지만 commit하지 않은 파일들을 임시로 저장합니다.
* 수정 전으로 돌아갑니다.
* commit 한 내용은 해당되지 않습니다.

```
git stash list
```
여러 번 stash를 했다면 목록을 보여줍니다.  

```
git stash apply
git stash apply stash이름
   ex) git stash apply stash@{1}
```
이렇게 stash를 불러올 수 있습니다.  
이 때 stash를 삭제하고 싶다면 다음과 같이 합니다.
```
git stash drop
git stash clear
   모두 삭제
```

```
git stash pop
```
git stash apply와 git stash drop을 한번에 합니다.  

