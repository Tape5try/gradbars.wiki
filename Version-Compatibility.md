# 版本兼容说明

本 Wiki 首批页面适用 **v0.0.4，源码修订日期 2026-10-06**。参考提交固定为 [1b04916](https://github.com/Tape5try/gradbars/tree/1b04916ce78be010f485a5b97a9ea159c99743f4)，不以默认分支的最新开发代码作为本页依据。

[首页](https://github.com/Tape5try/gradbars/wiki/Home) · [快速入门](https://github.com/Tape5try/gradbars/wiki/Quick-Start) · [案例库](https://github.com/Tape5try/gradbars/wiki/Examples)

## v0.0.4 接口范围

| 领域 | 已支持 |
| --- | --- |
| 独立图形 | gradbar、gradstack、gradcompare、graddumbbell、gradrange、gradbullet、gradintervals、gradspark |
| 表格 | gradtable、gradcolumn、gradrow、多级表头、分组、排名、跨页、命名样式和列定义 |
| 表格列类型 | text、number、bar、bullet、interval、compare、dumbbell、stack、spark |
| CSV | gradbarsloadcsv、gradbarscsvcell、gradbarcsv、gradbarscsvstyle、gradbarscsvtable |
| 配色 | 七种 theme、九种原有单色、成组 palette、命名类别颜色和纹理 |
| 替代文本 | alt、accessibility、开启 tagging 后的自动描述，以及测量阶段去重 |

## 后续接口不属于本 Wiki 的适用版本

v0.0.4 不提供：

- gradtable 的 data、source、sort、filter、limit 原生 CSV 处理接口。
- scale=column、include zero、scale padding、scale nice 或共享尺度组。
- Heat 列、发散 Heat 中心值。
- 柱形或 win-loss 趋势图；此版 gradspark 绘制折线。
- gradsummary、aggregate 等自动统计汇总接口。
- 后来新增的 violet/orange/forest 主题及 academic/compact/dashboard 内置表格样式。

v0.0.4 可以通过 gradtablestyle 自定义表格样式，但没有上述后来预置的样式名称。

## 固定范围与数据输入

固定图形范围使用 min<=0、max>0。输入是十进制字面量或展开为十进制数的宏；科学计数可以作为输出格式，但不是本版的输入语法。空输入和 NA 表示缺失。

CSV 范围样式包含零；计算上限为零时使用 1，因而全负数列也保持正的上限。图形越界默认警告并截断，标签仍保留原值。

## 升级原则

安装后核对日志中的版本与加载路径，再使用相应版本的手册。更新宏包时保留一份可以编译的旧示例，用来比较输出与数据含义。

新的开发计划不等于已经发布或安装的能力。版本号各段是独立整数，可以有 v0.0.10、v0.0.11；不要按小数理解版本号。

本 Wiki 的参考链接固定到提交。未来新增版本指南时，应分别标明适用版本并交叉链接，避免覆盖旧版本的参数语义。
