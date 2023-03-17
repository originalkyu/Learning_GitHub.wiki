오타 수정처럼 기록을 남길 필요가 없는 commit들을 하나로 압축합니다.

```
git rebase -i CommitId
``` 
* 이때 CommitId는 압축될 Commit들의 직전 Id입니다.
* 남겨둘 Commit을 제외하고 pick을 s로 바꿔주고 :wq하여 마칩니다. 
```
pick 26f3b86 1
s 4f73kdw 1
s 98dag3d 1
```
이제 pick을 해둔 Commit의 메시지가 Commit 메시지가 됩니다.  
pick을 한 Commit의 메시지를 적절히 수정하여 :wq 합니다.
이제 push를 해주면 정리된 Commit이 push됩니다.
