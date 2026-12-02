# 김선형

- GitHub ID: linearmik
- 실습 3 이후 `git log --oneline -n 5` 결과:
  ```
  9c21dfc Revert "Add: 실수로 추가한 줄"
  ec14fcc Add: 실수로 추가한 줄
  1f57a2c Add: 명령어 목록에 git revert 추가
  a5ae72d Add: .gitignore 추가
  91a21c6 "Add: 명령어 목록에 git push 추가"
  ```
- 내 `.gitignore` 내용:
  ```
  memo.md
  *.log
  ```
- `.gitignore` 에 꼭 넣어야 할 파일의 예와 이유:
  API 키나 PAT가 들어 있는 `.env` 같은 파일. 한 번 커밋되면 `.gitignore` 에 적어도 기록에 남기 때문에 처음부터 무시해야 한다.
  맥에서 자동으로 생기는 `.DS_Store` 나 학습 중 쌓이는 `*.log`, 모델 가중치처럼 크거나 다시 만들 수 있는 파일도 올릴 필요가 없다.
- amend 전후로 바뀐 것과 바뀌지 않은 것:
  메시지(`revrt` → `revert`)와 해시(`08f0d86` → `1f57a2c`)가 바뀌었다. 커밋 개수, 바뀐 파일 내용, 부모 커밋(`a5ae72d`)은 그대로였다.
  해시는 메시지까지 포함해서 계산되니까, 메시지만 고쳐도 아예 다른 커밋이 된다.
- push한 커밋에 amend 대신 revert 를 쓰는 이유:
  amend는 커밋을 바꿔치기해서 GitHub에 있는 기록과 내 기록이 갈라지고, push하면 non-fast-forward로 거절된다.
  revert는 기존 기록은 그대로 두고 "반대로 되돌리는 커밋"을 위에 하나 쌓는 거라, 이미 그 커밋을 받아 간 사람이 있어도 문제가 없다.
- 지금까지 배운 되돌리기 방법 중 가장 유용할 것 같은 것:
  `git revert`. 팀 저장소에서는 이미 push한 뒤에 문제를 발견하는 경우가 대부분이라, 기록을 안 건드리고 안전하게 되돌릴 수 있는 게 제일 쓸모 있을 것 같다.
- 이번 주 소감:
  실습 3에서 `hello.md` 끝에 줄바꿈이 없어서 `echo >>` 로 넣은 줄이 새 줄이 아니라 앞 줄 끝에 붙었다. 그래서 `git show` 가 `+` 한 줄이 아니라 `-` 한 줄, `+` 한 줄로 나왔고 `\ No newline at end of file` 도 같이 떴다. revert는 그래도 깔끔하게 원래대로 돌려놔서 신기했다!
