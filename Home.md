# gradbars：表格内嵌图形指南

**适用版本：v0.0.4，源码日期 2026-10-06。** 本 Wiki 介绍这一版已经实现的接口。示例使用英文表头，可直接用于普通 LaTeX 文档；中文内容可选择 XeLaTeX 和 ctex 文档类。

gradbars 将数据条、比较图、区间、堆叠和迷你趋势线放进正文或表格单元格。既可以把独立图形放进已有 tabular，也可以用 gradtable 声明列、填写数据行。

## 从哪里开始

| 页面 | 用途 |
| --- | --- |
| [快速入门](https://github.com/Tape5try/gradbars/wiki/Quick-Start) | 安装宏包、编译第一张可视化表格 |
| [案例库](https://github.com/Tape5try/gradbars/wiki/Examples) | 图形选型、比较、CSV 和跨页表格 |
| [常见问题](https://github.com/Tape5try/gradbars/wiki/FAQ) | 列宽、缺失值、尺度、CSV 及编译排错 |
| [版本兼容说明](https://github.com/Tape5try/gradbars/wiki/Version-Compatibility) | v0.0.4 的可用接口、边界和升级原则 |

## 这一版能做什么

- 独立图形：普通条、棒棒糖、双层对比、哑铃、区间、子弹图、堆叠和折线趋势。
- 专属表格：九种列类型、宽度分配、对齐、规则线、多级表头、分组、最佳/次佳值标记。
- 跨页表格：long=true，重复表头并保持列宽、尺度和排名一致。
- CSV：加载数据集、按字段取值、建立共享范围样式或生成简短双列表格。
- Tagged PDF：开启文档标记后，独立图形和图例生成替代文本；可通过 alt 覆盖描述。

同一指标应共享尺度，缺失值不等于零。颜色与长度表达不同信息时，应在表头或说明中写清含义。

## 版本固定的参考资料

下面链接固定到 v0.0.4 对应提交，避免默认分支升级后改变本 Wiki 的参考内容。

- [v0.0.4 源码](https://github.com/Tape5try/gradbars/blob/1b04916ce78be010f485a5b97a9ea159c99743f4/gradbars.sty)
- [中文手册 PDF](https://github.com/Tape5try/gradbars/blob/1b04916ce78be010f485a5b97a9ea159c99743f4/gradbars-manual-v0.0.4.pdf)
- [英文手册 PDF](https://github.com/Tape5try/gradbars/blob/1b04916ce78be010f485a5b97a9ea159c99743f4/gradbars-manual-en-v0.0.4.pdf)
- [API 参考](https://github.com/Tape5try/gradbars/blob/1b04916ce78be010f485a5b97a9ea159c99743f4/docs/api.md)
- [CTAN 宏包页面](https://ctan.org/pkg/gradbars)：安装前核对页面上实际提供的版本。
- [报告问题](https://github.com/Tape5try/gradbars/issues)：附完整最小示例、编译引擎、宏包日期和错误日志。

Wiki 是在线指南；完整参数以该版本的源码和手册为准。开发路线图不代表功能已经可用。
