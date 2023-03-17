```
git reset HEAD 파일명
```
add를 취소합니다.  

```
git reset HEAD^
```
최근의 commit을 취소합니다.  
commit은 사라지지만 수정한 것은 유지됩니다.

```
git reset --soft HEAD^
git reset --hard HEAD^
```
* --soft: commit을 취소하고 파일을 staged 상태로 워킹 디렉터리에 보존. 
* --hard: commit을 취소하고 파일을 unstaged 상태로 워킹 디렉터리에 보존. 

hard 옵션을 사용한다면 수정한 내용이 모두 사라집니다.


```
git reset --hard HEAD~2
```
2개의 commit을 삭제합니다.  

```
git reset --hard HEAD
```
이렇게 한다면 가장 최근의 commit으로 돌아갈 수 있어요.  
git reset --hard HEAD^ 이렇게 하면 가장 최근의 commit이 사라져버리니 주의합니다.  

```
git commit --amend
```
가장 최근에 한 commit의 메시지를 수정할 수 있습니다. vi 사용 주의  