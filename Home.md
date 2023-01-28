### github 사용시 주의사항

1. 로컬에서 파일 수정시 github 연동여부 확인할 것.
- 연동 안되어있으면 연동 먼저.
- 연동 후 작업전 현재 접속중인 branch 먼저 확인.

2. 파일이 완전히 없을 때 처음 불러올 땐 git clone, 이후에는 git pull 명령어 사용.
- 파일 불러오기는 master branch에서만 불러오기.

3. 파일 올리는 순서는 git add > git commit > git push 순서로 진행.
- 올리는 branch는 무조건 본인의 branch에만 올리며, master 브랜치에 직접 올리기 절대 금지.

4. 본인의 branch에 push한 이후에 merge는 master가 직접 진행.

5. 본인의 branch에 push후 master에서 merge를 한 후에 master의 branch에서 pull 한 후 싱크를 맞춰야 함.