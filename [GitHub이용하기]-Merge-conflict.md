```
Auto-merging a.c
CONFLICT (content): Merge conflict in a.c
Automatic merge failed; fix conflicts and then commit the result.
```
두 브랜치에서 같은 파일을 수정했다면 main branch에서 merge할 때 충돌이 발생합니다. git status로 확인이 가능합니다.  
```
$ git status

On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   a.c

no changes added to commit (use "git add" and/or "git commit -a")
```

both modified: 에 표시된 a.c를 수정한다
```
<<<<<<< HEAD
fadfdaf
=======
asdgadg
>>>>>>> service2
```
다음처럼 원하는 내용을 남기고 <<<,===,>>>>가 포함된 행을 삭제한다. 
```
asdgadg
```
수정 후 add, commit을 합니다.