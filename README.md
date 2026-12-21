# Git for Everyone · 두 장의 글로 읽는 버전 관리

노마드 코더 · [모두를 위한 깃 & 깃허브](https://nomadcoders.co/git-for-beginners) · [git](https://github.com/bioroid17-nomad/git) · [변경 이력](https://github.com/bioroid17-nomad/git/commits/main/)

`chapter_one.txt`와 `chapter_two.txt`를 예제로 파일 변경 기록을 읽습니다. 한 파일의 이력만 따라가는 방법과 여러 브랜치의 변경 흐름을 함께 보는 방법을 비교합니다.

**Git · GitHub · CLI**

**브랜치**  
[main](https://github.com/bioroid17-nomad/git/tree/main) 기본 코드 · [with_main](https://github.com/bioroid17-nomad/git/tree/with_main) 초기 글 작성 단계가 남아 있는 브랜치

## 주요 학습 내용

| 주제         | 학습과 적용                                                                                                   | 실습 시점                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 변경 단위    | 글의 제목과 부제목을 따로 수정하고 각 커밋이 바꾼 줄을 비교합니다.                                            | [코드](https://github.com/bioroid17-nomad/git/tree/0ca76e04f4b1dd8c9db6b146299e93c3190ace9c) |
| 분기와 병합  | 서로 다른 결말을 작성한 시점부터 병합 커밋까지 그래프로 추적합니다. 두 부모 커밋의 차이도 살펴볼 수 있습니다. | [코드](https://github.com/bioroid17-nomad/git/tree/9873262b8d05abd40c1ea46e8420a5cfabe95883) |
| 파일의 이력  | 두 번째 장을 추가·삭제하고 다시 작성한 기록을 통해 현재 폴더에 보이는 파일과 과거 기록의 차이를 확인합니다.   | [코드](https://github.com/bioroid17-nomad/git/tree/7ce2a07c920da84c95b4b54163f4cf412db28fc1) |
| GitHub와 CLI | 원격 저장소, 커밋, 푸시와 브랜치 전환을 다뤘습니다. 작업 트리와 인덱스, 커밋이 가리키는 상태를 구분합니다.    | [코드](https://github.com/bioroid17-nomad/git/tree/0df6dac3381383e1bf315be6465068cd1ff62c33) |

## 기록을 읽는 세 가지 관점

| 구분          | 구현 내용                                                                                           |
| ------------- | --------------------------------------------------------------------------------------------------- |
| 작업 디렉터리 | `git status`로 수정되거나 새로 생긴 파일을 찾고 `git diff`로 아직 스테이징하지 않은 변경을 봅니다.  |
| 커밋          | `git log --oneline -- chapter_one.txt`로 첫 번째 글과 관련한 이력만 추립니다.                       |
| 협업          | 이슈에 변경 이유를 기록하고 별도 브랜치에서 작업한 뒤 Pull Request의 파일별 변경 사항을 검토합니다. |

병합 결과는 [결말을 합친 시점](https://github.com/bioroid17-nomad/git/tree/9873262b8d05abd40c1ea46e8420a5cfabe95883)에서 볼 수 있습니다. 두 부모 커밋을 비교하려면 `git log --merges --oneline`으로 병합 이력을 찾아봅니다.

## 이력 확인

저장소 루트에서 다음 명령을 실행합니다. 작업 파일이나 커밋을 변경하지 않고 이력을 확인할 수 있습니다.

```bash
git status --short
git log --oneline --graph --all -n 12
git log --oneline -- chapter_one.txt
git log --oneline -- chapter_two.txt
```

## 이력 비교

두 파일에 대한 로그를 비교하고 한 커밋에서 함께 바뀐 적이 있는지 찾아보세요. `git show` 뒤에 해당 커밋 ID를 붙이면 그 시점에 변경된 줄을 확인할 수 있습니다.
