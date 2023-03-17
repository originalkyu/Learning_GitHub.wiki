```
To https://github.com/originalkyu/Learning_GitHub.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/originalkyu/Learning_GitHub.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
상황:  
local에서 a.c를 수정하고 main에 push했지만 오류가 나타났다. 원격 리포지토리에서 이미 a.c를 수정한 commit이 merge되었기 때문이다.  

해결:  
```
git reset HEAD^
git stash
git pull
git stash apply
<both modified된 파일을 수정한다::conflict된 부분을 수정>
git stash drop
```