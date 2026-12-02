# Day 7：PR + 口述

时间：1 h
目标：把 7 天的工作变成一个可评审的 PR，并能现场解释。

## 步骤

1. git fetch origin && git rebase origin/main；解决冲突；git push --force-with-lease。
2. 检查 students/<name>/：每天都有截图/.asc/notes.md；没有 .raw。
3. 按 PR 模板写：完成到哪一天、截图、计算 vs 仿真、改了哪些参数、还不确定什么、300 字复盘。
4. 提 PR，标题 [Day7] <name> - hardware sprint；不要自己 merge。
5. 合并后，main 的 students/<name>/ 里就是你的文件。
6. 5 分钟口述：挑一天讲；现场随机改一个参数（Vin 12→24、负载 0.5→1 A、fsw×2），现场 Run 并解释。

## 交付

- PR（含 300 字复盘）。
- 口述通过。
- 完成标准自查表（三条）。

## 自检

- [ ] PR 前 rebase 过
- [ ] 只改了 students/<name>/
- [ ] 截图能在 PR 里直接看
- [ ] 能解释至少一个参数的选择
- [ ] 能现场改参并重跑

## 常见坑

- 最后一天一次性提交，没有过程 commit。
- PR 里只有截图，没有计算。
- 把分支当成文件夹，文件放到根目录；正确位置是 students/<name>/。
- 口述时只会念 PPT，不会打开 LTspice。

## 对应标准

完成标准 2 + 3；三条都满足才算完成。
