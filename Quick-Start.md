# 快速入门

适用版本：**v0.0.4（2026-10-06）**。[返回首页](https://github.com/Tape5try/gradbars/wiki/Home) · [案例库](https://github.com/Tape5try/gradbars/wiki/Examples)

## 1. 安装与版本确认

从 [v0.0.4 标签](https://github.com/Tape5try/gradbars/tree/v0.0.4) 下载源码，把 gradbars.sty 放在主 .tex 文件旁；也可使用发行版安装的包，但先核对它的版本。

编译日志应显示宏包日期和版本。本文针对源码声明：

```latex
\ProvidesPackage{gradbars}[2026/10/06 v0.0.4 Inline data bars for LaTeX]
```

依赖包括 TikZ/PGF、expl3、xparse、collcell、array、booktabs、colortbl 和 longtable。宏包本身不要求中文字体，也不要求 shell escape。

## 2. 一张完整的可视化表格

保存为 demo.tex，使用 pdfLaTeX、XeLaTeX 或 LuaLaTeX 编译：

```latex
\documentclass{article}
\usepackage{gradbars}
\setlength{\parindent}{0pt}
\begin{document}
\begin{gradtable}[width=\linewidth,header align=c,
  label width=12mm,column sep=6pt]
  \gradcolumn{method}{Method}
  \gradcolumn[type=bar,weight=2,mark=both,
    options={max=100,precision=1}]{score}{Score}
  \gradcolumn[type=number,width=22mm,mark=best,
    options={better=lower,precision=1}]{time}{Time / ms}
  \gradrow{Method A,82.4,14.8}
  \gradrow{Method B,91.6,18.2}
  \gradrow{Method C,87.3,11.5}
  \gradrow{Pending,NA,NA}
\end{gradtable}
\end{document}
```

- gradcolumn 声明列，列标识必须唯一。
- gradrow 的字段按列顺序填写，不需要手写 `&` 或 `\\`。
- Score 越高越好；Time 通过 better=lower 选择越低越好。
- mark=best 将最佳值加粗；mark=both 还将次佳值加下划线。并列值会同时标记。
- NA 表示缺失。文本含逗号时，用花括号保护整个字段，例如 `\gradrow{{Compact, tuned},81.6,88}`。

## 3. 只在现有表格中加一个数据条

```latex
\begin{tabular}{@{}ll@{}}
  Method A & \gradbar[width=30mm,max=100]{72}\\
  Method B & \gradbar[width=30mm,max=100]{90}\\
  Pending  & \gradbar[width=30mm,max=100]{NA}\\
\end{tabular}
```

单图共享设置可用 `\gradbarssetup{width=30mm,max=100,precision=1}`。设置遵循 TeX 分组；单次调用的选项可以覆盖相应设置。

## 4. 配色与布局

v0.0.4 有七种 theme：blue、teal、solid、gray、lbyellow、viblue、cyblu。单色填充使用 color；后写的颜色参数覆盖前面的主题设置。

```latex
\gradbar[theme=teal]{72}
\gradbar[color=gold]{72}
```

gradtable 的 preset 可选 paper、report、mono；rules 可选 booktabs、rows、grid、none。例如 `\begin{gradtable}[preset=report,rules=rows]`。

本版尚无 Heat 列、内置 academic/compact/dashboard 表格样式或表格 theme 键，详见[版本兼容说明](https://github.com/Tape5try/gradbars/wiki/Version-Compatibility)。

下一步：[案例库](https://github.com/Tape5try/gradbars/wiki/Examples) · [常见问题](https://github.com/Tape5try/gradbars/wiki/FAQ)
