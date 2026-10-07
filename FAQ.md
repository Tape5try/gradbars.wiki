# 常见问题

适用版本：**v0.0.4（2026-10-06）**。[首页](https://github.com/Tape5try/gradbars/wiki/Home) · [版本兼容说明](https://github.com/Tape5try/gradbars/wiki/Version-Compatibility)

## 为什么提示 Unknown key？

先核对编译日志中的宏包版本及实际加载路径。主 .tex 文件旁的旧 gradbars.sty 可能覆盖发行版中的新包。

本版没有 data、sort、filter、type=heat、spark type、aggregate、scale group 等后续版本接口。不要把开发分支的示例直接用于 v0.0.4。

## 为什么同列条形不可直接比较？

数值可比要求 min、max、width 相同。只统一颜色不等于统一量程。v0.0.4 的 gradtable 列用 options 显式设置范围；CSV 可用 gradbarscsvstyle 为一整列生成共享范围。

固定图形范围要求 min 不大于零、max 为正。百分比格式要求 min=0；value format=percent 表示相对于 max 的比例，unit 只附加单位文字。

## 缺失值能写成零吗？

不能。零是有效观测，会影响范围和排名；NA 表示没有观测。gradrow 应为每列提供一个字段，用 NA 保留缺失数字的位置。

CSV 的空数字字段也表示缺失，默认映射 NA、N/A、null。文本取值不自动把这些字符替换成缺失符号。

## 标签太长或表格超宽怎么办？

为文本列、图区和数字标签分别预留空间。可设置表格 width、列 width/weight，以及 graphic width、label width、text width。数字精度和单位也会增加标签宽度。

设置总宽度时，固定列和标签先占空间，再分配剩余空间；weight 只影响可伸缩部分。总宽度小于最低所需宽度会报错，应该增大宽度、减少间距或简化标签。

不要把超宽表格一律缩到很小字体；先确认需要展示哪些指标。

## CSV 为什么报错？

- 表头必须非空且唯一，字段名精确匹配并区分大小写。
- 数据行字段数必须与表头一致。
- 字段含逗号时用双引号包裹；字段中的引号用两个双引号表示。
- 只支持逗号分隔、单行字段，不支持字段内换行。
- 数字用十进制字面量，不把单位、千位分隔或公式写入数字字段。
- 行号从 1 开始，不包含表头。

确认编译工作目录能找到 CSV。普通 LaTeX 文档应先在主文件旁使用一个小数据文件验证路径。

## 为什么 long=true 不能放进浮动体？

跨页模式使用 longtable，需要在单栏正文中运行。浮动体和 minipage 无法跨页，双栏模式也不适合这一接口。普通非跨页 gradtable 可以放入浮动体。

## 最佳值为什么不等于最长的条？

条长表示数值，指标优劣由 better 指定。耗时等指标可用 better=lower。mark=both 的次佳是第二个不同的有效数值；并列最佳都会加粗，缺失不参与排名。

## 自动替代文本为什么没有出现在普通 PDF 中？

文档必须先启用 PDF tagging，发行版还要提供所需的 TikZ 标记接口。accessibility=auto 是默认值；artifact 将图形作为装饰；off 交由外层控制。宏包不会自行开启文档标记。

提供替代文本不等于整份文档符合 PDF/UA。图形位于已有 TikZ 图内时，给外层图形写描述。

## 报告问题需要什么？

在 [Issues](https://github.com/Tape5try/gradbars/issues) 提供：版本与日期、编译引擎及发行版、完整最小 .tex 示例、必要的示例 CSV、错误日志。使用模拟数据替代不宜公开的内容。
