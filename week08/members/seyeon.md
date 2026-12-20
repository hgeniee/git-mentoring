# 김세연

- GitHub ID: gseyeon74
- 실습 3에서 push가 거절될 때 나온 메시지 (첫 줄):
  `! [rejected]        main -> main (fetch first)`
- 실습 3에서 `git status` 에 나온 메시지:
  `Your branch and 'origin/main' have diverged, and have 1 and 1 different commits each, respectively.`
- 실습 4 이후 `git log --oneline --graph -n 5` 결과:
  ```
  *   c2ced00 (HEAD -> main, origin/main) Fix: title.md 충돌 해결
  |\
  | * 844a84e Fix: 친구가 제목 변경
  * | f34153d Fix: 내가 제목 변경
  |/
  * 8ab7edc Revert "Add: 실수로 추가한 줄"
  * ead7ae9 Add: 실수로 추가한 줄
  ```
- push가 거절된 이유를 내 말로 설명하기:
  친구가 GitHub에 먼저 `844a84e` 커밋을 올렸는데, 내 컴퓨터는 그 커밋을 모른 채로 `f34153d` 를 만들었다.
  이대로 내 push를 받아 주면 친구 커밋이 덮여서 사라지기 때문에, GitHub가 "먼저 받아서 합친 다음에 올려라"라고 막은 것이다.
- `git fetch` 와 `git pull` 의 차이:
  `git fetch` 는 GitHub의 새 커밋을 받아서 `origin/main` 위치만 옮기고, 내 `main` 과 파일은 그대로 둔다. 그래서 `git log --graph --all` 로 갈라진 모양을 미리 볼 수 있었다.
  `git pull` 은 fetch 후 merge까지 해서 내 브랜치에 합친다. 그래서 충돌은 `pull` 단계에서 났다.
- git-mentoring에서 "본인 파일만 만들기" 규칙이 있는 이유:
  여러 사람이 같은 파일의 같은 줄을 고치면 이번 `title.md` 처럼 Git이 어느 쪽을 남길지 몰라 충돌이 난다.
  각자 자기 이름 파일만 만들면 바뀌는 줄이 겹치지 않아서, 여러 명의 PR이 동시에 와도 충돌 없이 Merge될 수 있다.
- 이번 주 소감:
  혼자서 두 폴더를 오가며 친구 역할까지 해 보니, push 거절 메시지가 에러가 아니라 "남의 작업을 지켜 주는 안전장치"라는 게 와닿았다.
  5주차에는 충돌 표시 뒤에 브랜치 이름이 보였는데 이번에는 `>>>>>>> 844a84e...` 처럼 커밋 해시가 보여서, GitHub에서 받아 온 커밋과 부딪혔다는 걸 바로 알 수 있었다.
