## [Git Rebase vs. Merge](https://blog.nonstopio.com/navigating-git-rebase-from-confusion-to-mastery-92eff38c451e)
- <img width="664" alt="image" src="https://github.com/user-attachments/assets/8f032215-e364-4d26-9496-81c9e754cded">
- Git에서 `rebase`, `merge`, `reset`과 `cherry-picking`, 그리고 커밋을 `squash`(압축)하는 것은 각기 다른 상황에서 프로젝트의 커밋 히스토리를 깔끔하고 이해하기 쉽게 유지하기 위한 도구와 방법들입니다.
  - **Rebase**는 두 브랜치의 변경사항을 병합할 때, 새로운 커밋을 생성하지 않고 히스토리를 재정렬하여 깔끔한, 직선형 히스토리를 만듭니다.
  - **Merge**는 두 브랜치를 합치는 방법으로, 양쪽의 커밋 기록을 모두 유지하며 별도의 병합 커밋을 생성합니다.
  - **Reset**과 **Cherry-Picking**은 특정 커밋을 선택적으로 적용하거나, 필요 없는 변경 사항을 제거하여 히스토리를 관리할 때 유용합니다.
  - **Squash(커밋압축)**는 여러 커밋을 하나로 합쳐, 작은 변경 사항들을 하나의 커밋으로 정리해 히스토리를 단순화하는 데 사용됩니다.
- 이러한 도구와 방법들을 적절히 활용하면, 프로젝트 히스토리를 더 잘 관리하고, 협업 시 혼란을 줄일 수 있습니다.
- https://git-school.github.io/visualizing-git/
### rebase
```
Have fun!
git branch
* master
git commit -m"A"
git commit -m"B"
git checkout -b test
git commit -m"C"
git commit -m"D"
git checkout master
git commit -m"E"
git commit -m"F"
git checkout test
git rebase master
```
### merge
```
Have fun!
git branch
* master
git commit -m"A"
git commit -m"B"
git checkout -b test
git commit -m"C"
git commit -m"D"
git checkout master
git commit -m"E"
git commit -m"F"
git checkout test
git merge master
git log
```
### `git reset --hard origin/base-branch` and then Cherry Pick Commits
```
Have fun!
git branch
* master
git commit -m"A"
git commit -m"B"
git checkout -b test
git commit -m"C"
git commit -m"D"
git checkout master
git commit -m"E"
git commit -m"F"
git checkout test
git reset --hard master
git cherry-pick 713888e
git cherry-pick 34b2417
git log
```
### `git squash`는 여러 개의 커밋을 하나로 합치는 작업을 의미합니다. 
- 보통 브랜치에서 여러 개의 커밋을 만든 후, 이를 하나로 묶어서 깔끔하게 병합하고 싶을 때 사용합니다. `git squash`를 통해 커밋 로그를 더 깔끔하게 정리할 수 있습니다.
- 다음은 `git squash`를 수행하는 방법을 단계별로 설명한 것입니다:

### 1. **인터랙티브 리베이스 시작하기**

커밋을 합치기 위해서는 `git rebase` 명령어를 사용합니다. 터미널에서 다음 명령어를 입력하세요:

```bash
git rebase -i HEAD~n
```

여기서 `n`은 합치고 싶은 커밋의 개수입니다. 예를 들어, 최근 3개의 커밋을 합치고 싶다면 `HEAD~3`을 입력합니다.

### 2. **리베이스 파일 편집하기**

위 명령어를 입력하면 기본 편집기에서 커밋 목록이 열립니다. 각 커밋 앞에 `pick`이라는 단어가 보일 것입니다. 이 목록에서 합치고 싶은 커밋을 `squash` 또는 `s`로 변경합니다.

예를 들어:

```plaintext
pick a1b2c3d 첫 번째 커밋 메시지
squash e4f5g6h 두 번째 커밋 메시지
squash i7j8k9l 세 번째 커밋 메시지
```

이렇게 하면 첫 번째 커밋과 나머지 두 개의 커밋이 하나로 합쳐집니다.

### 3. **커밋 메시지 수정하기**

편집기를 저장하고 종료하면, 다음 단계로 커밋 메시지를 수정할 수 있는 화면이 열립니다. 합쳐진 커밋의 메시지를 작성하거나 기존 메시지를 수정할 수 있습니다. 원하는 대로 메시지를 수정한 후 저장하고 종료합니다.

### 4. **리베이스 완료하기**

편집기를 저장하고 종료하면, Git이 커밋을 하나로 합치고 리베이스를 완료합니다. 만약 충돌이 발생한다면, Git이 충돌 해결을 요구할 것입니다. 충돌을 해결한 후 `git rebase --continue`를 사용하여 리베이스를 계속 진행할 수 있습니다.

### 5. **변경 사항 푸시하기**

리베이스 후에는 로컬 브랜치가 변경되었기 때문에 원격 브랜치에 푸시해야 합니다. 만약 원격 브랜치에 이미 푸시한 커밋이 있다면 `--force` 플래그를 사용하여 강제로 푸시해야 합니다:

```bash
git push origin 브랜치이름 --force
```

### 요약

1. `git rebase -i HEAD~n`으로 리베이스 시작
2. `pick`을 `squash`로 변경
3. 커밋 메시지 수정
4. 리베이스 완료 및 충돌 해결
5. 원격 브랜치에 `--force`로 푸시

이렇게 하면 여러 개의 커밋을 하나로 합쳐서 깔끔하게 정리할 수 있습니다! 추가로 궁금한 점이 있으면 언제든지 물어보세요.

##
- [git add](https://github.com/changjurhee/changjurhee.github.io/wiki/git-add) | [shorts](https://github.com/changjurhee/changjurhee.github.io/wiki/shorts)