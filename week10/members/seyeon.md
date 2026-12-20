# 김세연

> 매주 PR 하나씩, 에러 메시지와 친해지며 Git을 배운 멘티입니다.

- GitHub: [@gseyeon74](https://github.com/gseyeon74)
- 졸업 앨범에 남길 한 단어: **꾸준함**

## 📊 10주 돌아보기

- 저장소의 전체 커밋 수: 89개 (`git log --oneline | wc -l`)
- 내 커밋 수: 8개 (`git shortlog -sn --no-merges` 기준 4위, 8·9주차 PR이 Merge되면 10개!)

## 🧰 10주 동안 배운 것 중 가장 쓸모 있는 명령어 3가지

1. `git status` — 지금 어느 브랜치인지, 무엇을 add/commit 해야 하는지, origin과 갈라졌는지까지 다 알려 준다. 막히면 무조건 이것부터.
2. `git log --oneline --graph --all` — 브랜치가 갈라지고 다시 합쳐지는 모양이 그림으로 보여서, 충돌이 왜 났는지 이해하는 데 가장 도움이 됐다.
3. `git revert` — 이미 push한 실수도 기록을 지우지 않고 안전하게 되돌릴 수 있다. 협업할 때 마음이 제일 편한 되돌리기.

## 💥 가장 기억에 남는 에러와 해결 방법

```
! [rejected]        main -> main (fetch first)
```

8주차에 친구 역할 폴더에서 먼저 push하고 내 쪽에서 push했더니 거절됐다.
`git fetch` → `git status` 로 `have diverged` 를 확인하고, `git pull` 에서 난 `title.md` 충돌을 직접 고친 뒤 다시 `git push` 해서 해결했다.
처음엔 에러처럼 보였지만, 사실 다른 사람의 커밋을 지켜 주는 안전장치였다.

## 🌱 앞으로 Git으로 해 보고 싶은 것

- [first-contributions](https://github.com/firstcontributions/first-contributions)로 진짜 오픈소스에 첫 PR 보내기
- 내 프로젝트 코드도 브랜치 → PR → 리뷰 흐름으로 관리하기
- 프로필 README의 "배운 것" 표를 계속 늘려 가기

## 💌 수료 소감

1주차에는 `git add` 와 `git commit` 이 왜 따로 있는지도 몰랐는데, 이제는 충돌이 나도 `git status` 부터 차분히 보면 된다는 걸 안다.
매주 리뷰해 주신 튜터님과, 같은 저장소에 PR을 쌓아 온 멘티분들 덕분에 10주를 끝까지 올 수 있었다. 감사합니다! 🎉
