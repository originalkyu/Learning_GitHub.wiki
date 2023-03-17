```
error: Your local changes to the following files would be overwritten by merge:
        README.md
Please commit your changes or stash them before you merge.
Aborting
```
상황:  
local에서 README.md를 수정하는 중 오늘 작업을 시작하기 전에 main을 pull하지 않았다는 사실을 깨달았다.  
당황하여 git pull을 했지만 위와같은 error message가 나타났다.  

해결:  
```
git stash
git pull origin main

```