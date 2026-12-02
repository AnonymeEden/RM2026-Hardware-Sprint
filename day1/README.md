# Day 1：Git + LTspice 跑通

时间：1.5 h（Git 30 min + LTspice 60 min）
目标：分支能推；LTspice 能打开、Run、改值、读波形。今天不要求懂原理，只要求工具用熟。

## 题目

跑通下面三个演示，每个都改一次参数，记录改前/改后的差异。

| 文件 | 电路 | 要改的参数 | 要观察 |
|---|---|---|---|
| demo_r.asc | 24 V DC，R1=100 kΩ，R2=10 kΩ，out 在中间，.op | R2：10 kΩ → 4.7 kΩ | out 的直流电压 |
| demo_rc.asc | PULSE(0 5 0 1n 1n 5m 10m)，R=10 kΩ，C=100 nF，.tran 0 50m | C：100 nF → 1 µF | out 的充电波形、5 ms 时到了多少 |
| demo_rl.asc | PULSE(0 5 0 1n 1n 1m 2m)，R=100 Ω，L=1 mH，.tran 0 200u | L：1 mH → 470 µH | I(L1) 的上升斜率、稳态电流 |

## 要回答的问题

- 每个演示改值前后，你观察的那个量分别是多少？变大了还是变小了？
- 三个演示里，哪个量“不能突变”？用你截到的波形说明。
- demo_r 是 .op，不是 .tran。你用什么办法读到 out 的直流值？把这个办法写进 notes。
- 你的截图能证明你跑的是哪个参数？如果看不出，重截。

## 交付

- students/<name>/day1/ 下三个改过参数的 .asc 副本。
- 三张波形/读数截图：day1_r.png、day1_rc.png、day1_rl.png。
- notes.md，至少包含下面的表，数字必须来自你自己的仿真。

| 演示 | 改前 | 改后 | 你观察到的变化 | 一句解释 |
|---|---|---|---|---|
| demo_r |  |  |  |  |
| demo_rc |  |  |  |  |
| demo_rl |  |  |  |  |

- 一次 commit，message 例如 day1: run three demos。

## 验收

- 三个 .asc 都能 Run，没有报错。
- 三张截图里，横轴、纵轴、波形名都看得清；demo_r 的截图能看出 out 的读数。
- notes.md 里有改前/改后两组数字，不是只写“变了”。
- 分支是 stu/<name>，只改了 students/<name>/。

## 注意

- 不要改 day1/ 里的题目文件；复制到 students/<name>/day1/ 再改。
- 不要直接改 students/_template/；复制成 students/<name>/。
- 截图只截波形窗口或电路+读数，不要截整个桌面。
- .raw 不用提交，.gitignore 已忽略。
- 卡住超过 30 分钟，按 GIT.md 开 Issue，写清“想做什么、试了什么、期望/实际、报错原文”。

## 对应标准

完成标准 1 的入口；今天只要求跑通和记录，不要求解释原理。
