# Day 1：Git + LTspice 跑通

时间：1.5 h（Git 30 min + LTspice 1 h）
目标：分支能推；LTspice 能打开、Run、改值。不要求懂原理。

## 电路文件

- demo_r.asc：24 V DC，R1=100 kΩ，R2=10 kΩ，.op；改 R2→4.7 kΩ
- demo_rc.asc：PULSE(0 5 0 1n 1n 5m 10m)，R=10 kΩ，C=100 nF，.tran 0 50m；改 C→1 µF
- demo_rl.asc：PULSE(0 5 0 1n 1n 1m 2m)，R=100 Ω，L=1 mH，.tran 0 200u；改 L→470 µH

## 开课前 30 分钟：Git

    git clone <仓库地址>
    cd RM2026-Hardware-Sprint
    git config user.name "你的名字"
    git config user.email "你的邮箱"
    git checkout -b stu/<拼音或英文名>
    cp -r students/_template students/<name>
    # 编辑 students/<name>/README.md
    git add students/<name>/README.md
    git commit -m "day0: create my folder"
    git push -u origin stu/<name>

只改 students/<name>/；分支和文件夹的规则见 GIT.md。

## 步骤

1. 从 ADI 官网下载 LTspice（Windows），默认安装；不需要账号。
2. 打开本目录的 demo_r.asc，点 Run；Add Trace V(out)；截图。
3. 打开 demo_rc.asc，Run；看 V(out)；把 C1 改成 1 µF；再 Run；截图。
4. 打开 demo_rl.asc，Run；看 I(L1)；把 L1 改成 470 µH；再 Run；截图。
5. 把三个 .asc 复制到 students/<name>/day1/，连同截图和 notes.md 一起 commit。

## 交付

- day1_r.png、day1_rc.png、day1_rl.png
- 一句话：哪个波形变了，怎么变。

## 自检

- [ ] 三个文件都能 Run，没有报错
- [ ] 会 Add Trace
- [ ] 会改元件值并重新 Run
- [ ] 截图只截波形窗口，不是整屏

## 常见坑

- 没放 .tran/.op：波形窗口是空的。
- 节点名不是 out：Add Trace 找不到；看电路里的标签。
- 改了值没按 Run：波形没变。
- 把 .raw 提交了：.gitignore 已忽略，不用管。

## 对应标准

完成标准 1 的入口；今天不要求解释。
