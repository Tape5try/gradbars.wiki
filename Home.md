# gradbars：表格内嵌图形指南

**适用版本：v1.1.0 · 2026-10-25 · pdfLaTeX / XeLaTeX / LuaLaTeX**

gradbars 将数值、比较、组成、趋势和分布放进正文或表格单元格。既可在现有 `tabular` 中加入图形，也可用 `gradtable` 声明列、填写数据或绑定 CSV。当前版本已在 [GitHub Release](https://github.com/Tape5try/gradbars/releases/tag/v1.1.0) 发布；CTAN 发布另行进行。

![九种内嵌图形](https://raw.githubusercontent.com/Tape5try/gradbars/main/docs/images/readme-graphics.png)

## 从哪里开始

| 页面 | 内容 |
| --- | --- |
| [快速入门](Quick-Start) | 完整模块安装、第一张表格、普通表格只写数字 |
| [案例库](Examples) | 图形选型、趋势、领域报告及效果图 |
| [表格与 CSV](Tables-and-CSV) | 数据绑定、筛选排序、汇总、共享范围及 tabularray |
| [分布与图例](Distributions-and-Legends) | 箱线图统计定义、配色、共享连续图例与 missing 开关 |
| [扩展接口](Extensions) | 第三方库模板、版本要求和后端契约 |
| [常见问题](FAQ) | 安装路径、缺失、图形大小、图例与编译排错 |
| [版本兼容说明](Version-Compatibility) | 工具链、可选库、升级与无障碍边界 |

## v1.1.0 的能力

- 图形：数据条、棒棒糖、双层比较、哑铃、区间、子弹图、正负堆叠，以及折线、柱形和 win-loss 趋势。
- 数据表：Heat 色阶、箱线图、多级表头、分组、最佳/次佳标记、统计汇总和跨页表格。
- 数据处理：科学计数输入、CSV 绑定、筛选、稳定排序、自动列范围和命名共享尺度。
- 外观：主题、八种 Heat 配色、色觉友好配色、打印模式和共享图例。
- 扩展：按需加载库、第三方模板、标量后端接口及可选 Tagged PDF 表格结构。

同一指标应共享范围；缺失值不等于零；数值格式不改变计算依据。

## 手册与参考

- [中文手册](https://github.com/Tape5try/gradbars/releases/download/v1.1.0/gradbars-manual-v1.1.0.pdf) · [英文手册](https://github.com/Tape5try/gradbars/releases/download/v1.1.0/gradbars-manual-en-v1.1.0.pdf) · [源码说明](https://github.com/Tape5try/gradbars/releases/download/v1.1.0/gradbars-source-v1.1.0.pdf)
- [v1.1.0 源码](https://github.com/Tape5try/gradbars/tree/v1.1.0) · [API 参考](https://github.com/Tape5try/gradbars/blob/v1.1.0/docs/api.md) · [稳定接口契约](https://github.com/Tape5try/gradbars/blob/v1.1.0/docs/stability.md)
- [报告问题](https://github.com/Tape5try/gradbars/issues)：附最小文档、引擎、实际宏包版本和日志。

Wiki 示例以 v1.1.0 为准；旧版说明可从 Wiki 历史查看。效果图使用演示数据。
