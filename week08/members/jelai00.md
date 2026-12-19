# 제혜린

- GitHub ID: jelai00
- 실습 3에서 push가 거절될 때 나온 메시지 (첫 줄):

  ```text
  ! [rejected]        main -> main (fetch first)
  ```

- 실습 3에서 `git fetch` 후 `git status`에 나온 메시지:

  ```text
  On branch main
  Your branch and 'origin/main' have diverged,
  and have 1 and 1 different commits each, respectively.
    (use "git pull" if you want to integrate the remote branch with yours)

  nothing to commit, working tree clean
  ```

- 실습 4 이후 `git log --oneline --graph -n 5` 결과:

  ```text
  *   e9d70c7 Fix: title.md 충돌 해결
  |\
  | * 6f53216 Fix: 친구가 제목 변경
  * | cf0ca32 Fix: 내가 제목 변경
  |/
  * f272c8c Revert "Add: 실수로 추가한 줄"
  * c3ddea2 Add: 실수로 추가한 줄
  ```

- push가 거절된 이유: 친구가 먼저 올린 `6f53216`이 내 브랜치에는 없었다. 내 커밋 `cf0ca32`로 원격 브랜치를 바로 옮기면 친구의 작업이 그 브랜치에서 빠지기 때문에 Git이 막아 줬다. 서로 다른 파일을 고쳤더라도 커밋이 이렇게 갈라지면 push는 거절된다.
- `git fetch`와 `git pull`의 차이: fetch는 원격의 새 기록을 받아 `origin/main`을 갱신한다. 이때 내 `title.md`에는 여전히 내가 쓴 제목만 있었다. pull은 받아 온 기록을 현재 브랜치에 합치는 단계까지 진행한다. 이번에는 병합 방식으로 진행했고, 같은 줄을 다르게 고쳐서 충돌이 났다.
- git-mentoring에서 본인 파일만 만드는 이유: 모두 같은 README의 마지막 줄에 과제를 쓰면 누가 먼저 병합되느냐에 따라 충돌이 날 수 있다. 각자 `members` 폴더에 자기 파일을 만들면 다른 사람의 내용을 건드리지 않고 내 변경만 검토받기도 쉽다.
- 이번 주 소감: `working tree clean`과 `have diverged`가 같이 뜨는 게 인상적이었다. 커밋하지 않은 변경이 없어도 원격과 기록은 다를 수 있다. 충돌을 해결하고 친구 폴더에서도 pull을 하니 두 곳에 똑같이 ‘친구와 함께 쓰는 Git 연습장’이 보였다.
