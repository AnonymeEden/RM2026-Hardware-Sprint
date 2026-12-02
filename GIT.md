# Git 要求

## 1. 分支和文件夹一一对应

| 项目 | 规则 | 例子 |
|---|---|---|
| 分支 | stu/<name> | stu/zhangsan |
| 文件夹 | students/<name>/ | students/zhangsan/ |
| 合并目标 | main | — |

- 一个分支只对应一个人，不要多人共用一个分支。
- 分支从 main 拉出，不要从别人的分支拉。
- 所有提交只放在 students/<name>/ 下。
- 不要改 day1/ ... day7/、README.md、GIT.md、.github/、别人的 students/<other>/。
- 分支名和文件夹名一致，用拼音或英文，不要中文。

## 2. 第一次

    git clone <仓库地址>
    cd RM2026-Hardware-Sprint
    git config user.name "你的名字"
    git config user.email "你的邮箱"
    git checkout main
    git pull
    git checkout -b stu/<name>
    cp -r students/_template students/<name>
    # 编辑 students/<name>/README.md
    git add students/<name>/README.md
    git commit -m "day0: create my folder"
    git push -u origin stu/<name>

## 3. 每天

    git checkout stu/<name>
    git pull --rebase origin main
    # 做当天的任务，文件放 students/<name>/dayX/
    git add students/<name>/dayX
    git commit -m "dayX: 一句话说清做了什么"
    git push

commit message 用英文短句，例如：

- day1: run three demos, change C to 1u
- day2: divider loaded vs unloaded, rc tau
- day3: rl slope and buck switch node
- day4: rc/lc ripple table
- day5: ldo 5v, dropout, 7w loss
- day6: buck design and load step
- day7: pr and retrospective

至少每天一次 commit；不要最后一天一次性提交。

## 4. 提 PR 前

    git fetch origin
    git rebase origin/main
    # 解决冲突（只应该出现在自己的文件夹）
    git push --force-with-lease

- PR 前必须 rebase 到最新 main；否则 PR 里会带别人的提交。
- 如果冲突出现在 dayX/、README.md、GIT.md、别人的文件夹：不要覆盖，git rebase --abort，开 Issue 问。
- 只能对自己的分支用 --force-with-lease，不要对 main 用。

## 5. 提 PR

- base：main
- compare：stu/<name>
- 标题：[Day7] <name> - hardware sprint
- 描述按 .github/pull_request_template.md 填：完成到哪一天、改了哪些参数、还不确定什么；不需要额外材料。
- 不要自己点 Merge；由验收人合并。
- 合并后，main 的 students/<name>/ 里就是你的文件。

## 6. Issue 的作用

Issue 是提问和记录问题的地方，不是交作业的地方。

用来：

- 卡住超过 30 分钟，自己查 datasheet、改参数后仍然不明白。
- 仿真报错、收敛失败，或者波形和预期差很多。
- 题目参数有歧义，或不确定自己的理解对不对。
- PR 冲突出现在自己文件夹之外。
- 想让别人确认一个思路，而不是要完整答案。

不要用来：

- 直接要答案、要完整 .asc、要别人替你算。
- 交作业；作业走 PR。
- 重复开同一个问题，或在不同地方重复问。
- 闲聊。

一个 Issue 至少写清：

- 标题：[DayX] 一句话说清问题。
- 目标：你想做什么。
- 已尝试：查了哪页 datasheet、改了哪个参数、试了哪几种分析。
- 期望 vs 实际：你以为会看到什么，实际看到什么。
- 证据：报错原文、文件名、commit、波形截图（如果有助于定位）。
- 需要什么帮助：是思路、报错定位，还是参数确认。

| Issue | PR |
|---|---|
| 问题、讨论、求助 | 完成的改动，准备合并 |
| 可以没有代码 | 必须有 commit |
| 关闭 = 问题解决 | 合并 = 进入 main |

流程：开 Issue → 讨论 → 自己改 → 关 Issue。commit/PR 里可以写 “see #12” 或 “closes #12”。

Issue 不是“求助按钮”：先自己查、自己试；Issue 里要体现你已经试过什么。

## 7. “把分支合并进主分支的文件夹”是什么意思

Git 合并的是提交，不是把分支当成一个文件塞进去。分支本身不会变成一个文件夹。

正确做法：

1. 在你的分支 stu/<name> 里，所有文件放在 students/<name>/。
2. 提 PR，base 选 main。
3. 合并后，main 的 students/<name>/ 里出现你的文件。

合并后的 main：

    students/
      zhangsan/
        README.md
        day1/
        day2/
        ...
      lisi/
        README.md
        day1/
        ...

不要新建 stu-xxx/ 目录，也不要把文件放在仓库根目录。

## 8. 冲突

    git rebase origin/main
    # 打开冲突文件，保留自己的改动
    git add <冲突文件>
    git rebase --continue

不确定就：

    git rebase --abort

然后开 Issue，附上冲突文件和 git 报错原文。不要用 git push --force 覆盖别人的提交。

## 9. 不要提交

- *.raw、*.log、*.fft、*.op、*.db、*.tmp、*.bak、*.plt、*.sav、*.st、*.mout、*.net
- 别人的 students/<other>/
- 大文件、压缩包、视频
- .git/、系统文件

## 10. 检查表

- [ ] 分支 stu/<name>
- [ ] 只改 students/<name>/
- [ ] 每天有 commit
- [ ] PR 前 rebase origin/main
- [ ] 没有 .raw/.log
- [ ] PR 描述写清完成到哪一天
- [ ] 没有自己 merge
