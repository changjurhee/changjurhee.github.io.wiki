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
##
- [git add](https://github.com/changjurhee/changjurhee.github.io/wiki/git-add) | [shorts](https://github.com/changjurhee/changjurhee.github.io/wiki/shorts)