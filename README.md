# RM2026 硬件方向 Open Sprint

RM2026 战队硬件组的方向体验与筛选仓库。面向 5 名电控同学：7 天、每天 1–1.5 小时，从 LTspice 跑通开始，依次做 R / C / L 基础演示、RC/LC 滤波、LDO、Buck，最后交一个 PR 并做 5 分钟口述。

> 这不是笔试。完成即通过，不设名额；随时可退出，不扣分。

## 为什么不是考试

- 电控考核已经覆盖焊接和万用表，这里不重复考。
- 硬件方向真正看的是：能不能查手册、算参数、看波形、上电排故、把话讲清楚。
- 5 个人不淘汰：谁完成四条标准，谁进硬件方向；全完成就全要。

## 四条完成标准

| # | 标准 | 证据 |
|---|---|---|
| 1 | 三个核心任务跑通 | Day 4 滤波、Day 5 LDO、Day 6 Buck：输出正确、纹波达标、参数有计算过程 |
| 2 | PR 合规 | 个人分支、过程 commit、PR 前 rebase、无冲突覆盖、.asc 与波形齐全 |
| 3 | 5 分钟口述 | 为什么这个电容、负载瞬态怎么看、Vin 12→24 V 改哪里 |
| 4 | 一次实物测量 | 限流上电，测输出与开关节点，指出一个仿真覆盖不到的点 |

四条同时满足才算完成。只交 PR 不算。

## 七天计划

| 天 | 主题 | 打开/改什么 | 交付 | 时间 |
|---|---|---|---|---|
| 1 | Git + LTspice 跑通 | day1/ 三个 .asc，改一个 R/C/L | 3 张波形截图 + 一句观察 | 1.5 h |
| 2 | R 和 C 的直觉 | 分压带载、RC 充电、去耦 | 计算 vs 仿真 τ 表 + 纹波对比 | 1.5 h |
| 3 | L 的直觉 | RL 阶跃、Buck 功率级、续流二极管 | 电流波形 + 二极管作用 | 1.5 h |
| 4 | RC/LC 滤波 | PWM → RC/LC，算 fc，看谐振 | 滤波前后纹波表 + fc 对比 | 1.5 h |
| 5 | LDO | 查手册、算反馈电阻、负载阶跃、dropout | Vout 对比 + dropout 截图 + 耗散 | 1.5 h |
| 6 | Buck + 实物 | 12 V→5 V/1 A、500 kHz、负载阶跃、线下 checkpoint | 设计值 + 波形 + checkpoint 签字 | 2 h |
| 7 | PR + 口述 | rebase、PR、5 分钟讲、现场改参 | merged PR + 口述通过 | 1 h |

详细步骤见 [PLAN.md](PLAN.md)，每天的任务和电路规格见 day1/ ... day7/ 下的 README。

## 仓库结构

    .
    ├─ README.md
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

违反前三条 = 本次不通过；安全红线 = 立即停止实操，单独处理。

## 验收

- 第 6 天 checkpoint：day6/checkpoint.md。
- 评审：PLAN.md 末尾的“评审与观察”。
