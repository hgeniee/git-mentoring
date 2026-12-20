# 제혜린

- GitHub ID: jelai00
- 실습 3 이후 `git log --oneline -n 5` 결과:

  ```text
  f272c8c Revert "Add: 실수로 추가한 줄"
  c3ddea2 Add: 실수로 추가한 줄
  d03834a Add: 명령어 목록에 git revert 추가
  bdf699a Add: .gitignore 추가
  bee6587 Fix: title.md 충돌 해결
  ```

- 내 `.gitignore` 내용:

  ```text
  memo.md
  *.log
  ```

- `.gitignore`에 꼭 넣어야 할 파일의 예와 이유: 개인 메모인 `memo.md`와 실행할 때마다 생기는 로그 파일을 넣었다. `git status --ignored`로 확인하니 `memo.md`와 `debug.log`가 둘 다 무시 목록에 있었다. 토큰이 들어 있는 `.env` 같은 파일도 처음부터 제외해야 한다. 이미 커밋한 뒤에 추가하면 이전 기록에 내용이 남기 때문이다.
- amend 전후로 바뀐 것과 바뀌지 않은 것: 커밋 메시지의 `git revrt`를 `git revert`로 고쳤더니 해시가 `6fefe0f`에서 `d03834a`로 바뀌었다. `commands.md`의 내용과 전체 커밋 수는 그대로였다.
- push한 커밋에 amend 대신 revert를 쓰는 이유: 다른 사람이 이미 받아 간 커밋을 바꾸면 서로 가진 기록이 달라진다. `git revert`는 기존 커밋을 남기고 변경을 취소하는 커밋을 하나 더 만든다. 실습에서도 줄을 넣은 `c3ddea2`와 그 줄을 지운 `f272c8c`를 둘 다 볼 수 있었다.
- 가장 유용할 것 같은 되돌리기 방법: `git restore --staged 파일명`. 여러 파일을 작성하다가 이번 주 과제에 넣을 파일만 다시 고르고 싶을 때, 작성한 내용은 그대로 두고 스테이징만 취소할 수 있다.
- 이번 주 소감: 되돌리기를 했는데도 로그에 실수한 커밋이 남아 있는 게 신기했다. `git show HEAD~1`의 `+`와 `git show HEAD`의 `-`를 비교하니 두 커밋이 한 쌍으로 보였다.
