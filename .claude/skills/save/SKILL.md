---
name: save
description: 변경한 내용을 확인하고 커밋한 뒤 GitHub에 푸시한다. 사용자가 "커밋하고 푸시해줘", "저장하고 올려줘"처럼 직접 요청했을 때만 쓴다.
model: haiku
context: fork
background: false
allowed-tools: Bash(git status *) Bash(git diff *) Bash(git log *) Bash(git add *) Bash(git commit *) Bash(git push)
---
이 프로젝트의 변경 내용을 커밋하고 GitHub에 푸시한다. 코드는 고치지 않는다.

사용자가 덧붙인 말(커밋 메시지에 참고): $ARGUMENTS

1. `git status --short`와 `git diff HEAD`로 바뀐 내용을 모두 읽는다. 새 파일은 열어서 내용을 확인한다. 바뀐 것이 없으면 그렇게 알리고 끝낸다.
2. 아래에 해당하면 커밋하지 말고, 무엇 때문인지 알리고 끝낸다.
   - 개인 기록이 든 백업 파일(`macro-backup-*.json`)이나 비밀번호, API 키가 있다.
   - 현재 브랜치가 `main`이 아니다.
3. 바뀐 파일을 이름으로 하나씩 `git add` 한다. `git add .`와 `git add -A`는 쓰지 않는다.
4. 한국어로 커밋 메시지를 쓰고 커밋한다. 첫 줄은 무엇이 바뀌었는지 한 문장으로, 여러 가지가 바뀌었으면 한 줄 띄우고 `-` 목록으로 적는다. 코드에서 확인한 것만 적고 이유를 추측하지 않는다.
5. `git push` 한다. 실패하면 오류를 그대로 알리고 멈춘다. 강제 푸시(`--force`)나 `pull`, `reset`으로 해결하려 하지 않는다.
6. `git status -sb`로 GitHub와 같은 상태인지 확인하고, 커밋 번호, 메시지 첫 줄, 바뀐 파일을 짧게 알린다.
