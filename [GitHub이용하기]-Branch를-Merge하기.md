```
git branch service1
git checkout service1
<수정 작업>
git checkout main
git merge service1
git branch -d service1
```
* service1 이라는 branch를 만듭니다.
* service1 branch로 이동합니다.
* main branch로 이동합니다.
* main에서 merge하여 service1 브랜치에서 수정한 작업을 반영합니다.
* 브랜치의 변경 사항이 main에 적용된 후 브랜치를 유지할 필요가 없다면 삭제합니다.

### fast-forward
이 때 main branch의 HEAD가 service1 branch로 이동하는 것이므로 main branch에서는 add, commit이 필요없습니다.  
이것은 가장 기본적인 merge 방식으로 fast-forward merge라고 합니다.


### Three-way-merge
s1 branch에서 s1.c를, s2 branch에서 s2.c를 추가하였고 각각 commit을 했다.  
main에서 s1을 merge하고 s2를 merge하면 다음과 같은 텍스트가 vi로 열린다.  
이제 :wq로 vi를 종료하면 merge가 완료된다.  
```
Merge branch 's2'
# Please enter a commit message to explain why this merge is necessary,
# especially if it merges an updated upstream into a topic branch.
#
# Lines starting with '#' will be ignored, and an empty message aborts
# the commit.
```

### git merge --no-ff
fast-forward merge에서는 HEAD가 옮겨질 뿐이므로 merge log가 남지 않는다.  
-no-ff 옵션을 이용하면 fast-forward 관계에서도 merge log가 남는다.  