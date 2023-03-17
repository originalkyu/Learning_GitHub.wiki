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