# 学生目录

每人一个文件夹：students/<拼音或英文名>/。

第一次：

    cp -r students/_template students/<name>
    # 编辑 students/<name>/README.md

结构：

    students/<name>/
    ├─ README.md          # 姓名、退出点、完成自查
    ├─ day1/
    │  ├─ demo_r.asc      # 从 day1/ 复制后改的
    │  ├─ day1_r.png
    │  └─ notes.md
    ├─ day2/
    ...

- 分支 stu/<name>；只改自己的文件夹。
- 每天至少一次 commit。
- 截图只截波形窗口；文件名 dayX_主题.png。
- 计算过程写 notes.md，不要只放截图。
- 详细 Git 规则见 GIT.md。
