# RM2026 硬件方向 7 天任务

7 天、每天 1–1.5 小时，从 LTspice 跑通开始，依次做 R / C / L 基础演示、RC/LC 滤波、LDO、Buck，最后交一个 PR 并做 5 分钟口述。

## 完成标准

| # | 标准 | 证据 |
|---|---|---|
| 1 | 三个核心任务跑通 | Day 4 滤波、Day 5 LDO、Day 6 Buck：输出正确、纹波达标、参数有计算过程 |
| 2 | PR 合规 | 个人分支、过程 commit、PR 前 rebase、无冲突覆盖、.asc 与波形齐全 |
| 3 | 5 分钟口述 | 为什么这个电容、负载瞬态怎么看、Vin 12→24 V 改哪里 |

三条必须同时满足。只交 PR 不算。

## 七天计划

| 天 | 主题 | 做什么 | 交付 | 时间 |
|---|---|---|---|---|
| 1 | Git + LTspice 跑通 | day1/ 三个 .asc，改一个 R/C/L | 3 张波形截图 + 一句观察 | 1.5 h |
| 2 | R 和 C 的直觉 | 分压带载、RC 充电、去耦 | 计算 vs 仿真 τ 表 + 纹波对比 | 1.5 h |
| 3 | L 的直觉 | RL 阶跃、Buck 功率级、续流二极管 | 电流波形 + 二极管作用 | 1.5 h |
| 4 | RC/LC 滤波 | PWM → RC/LC，算 fc，看谐振 | 滤波前后纹波表 + fc 对比 | 1.5 h |
| 5 | LDO | 查手册、算反馈电阻、负载阶跃、dropout | Vout 对比 + dropout 截图 + 耗散 | 1.5 h |
| 6 | Buck | 12 V→5 V/1 A、500 kHz、负载阶跃 | 设计值 + 波形 | 2 h |
| 7 | PR + 口述 | rebase、PR、5 分钟讲、现场改参 | merged PR + 口述通过 | 1 h |

七天总览见 [PLAN.md](PLAN.md)；每天的任务、交付和验收见 day1/ ... day7/ 下的 README。

## Git 要求

- 分支：stu/<name>
- 文件夹：students/<name>/
- 每天 commit；PR 前 rebase；PR 合并到 main
- 不要改 dayX/、README.md、GIT.md、别人的文件夹
- 卡住开 Issue，写清目标、已尝试、期望/实际；Issue 不是要答案。规则见 [GIT.md](GIT.md)。
- 分支、文件夹、PR 合并的详细规则见 [GIT.md](GIT.md)。

## 仓库结构

    .
    ├─ README.md
    ├─ GIT.md               # 分支 / 文件夹 / PR 规则
    ├─ PLAN.md              # 七天索引
    ├─ day1/ ... day7/      # 每天的任务与电路
    │  ├─ README.md
    │  └─ *.asc             # 题目文件；只读
    ├─ students/            # 每人一个文件夹
    │  ├─ _template/
    │  └─ <name>/
    └─ .github/             # Issue / PR 模板

## 快速开始

    git clone <仓库地址>
    cd RM2026-Hardware-Sprint
    git checkout -b stu/<拼音或英文名>
    cp -r students/_template students/<name>

打开 day1/ 里的 .asc，按 Run。不要改 dayX/ 里的题目文件：复制到 students/<name>/dayX/ 再改。

每天至少一次 commit：

    git add students/<name>/day1
    git commit -m "day1: run rc demo, change C to 1u"
    git push -u origin stu/<name>

第 7 天提 PR 前：

    git fetch origin
    git rebase origin/main
    git push --force-with-lease

## 红线

- 伪造截图、波形、计算过程。
- 直接推 main；PR 前不 rebase；冲突时覆盖别人的文件。
- 伸手要完整答案，而不是按 Issue 模板提问。
- 违反实验室安全（带电插拔、短路上电、不用限流）。

违反前三条红线 = 本次不通过；安全红线 = 立即停止实操，单独处理。

## 验收

- 三条完成标准。
