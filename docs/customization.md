# 自定义指南

## 封面布局
- 顶部 `char` 与其下方更大的 `logo`：
  - 文件：`templates/chemistry_report_template.tex`
  - 控制尺寸：
    - `\includegraphics[height=4cm]{../figures/char.png}`
    - `\includegraphics[height=5.6cm]{../figures/logo.png}`
  - 调整间距：上下的 `\vspace*{...}` 与 `\vspace{...}`

## 个人信息（下划线中间填写）
- 已实现“内容在下划线中间”，示例：
```latex
\begin{tabular}{r l}
  {\large 姓名：} & \makebox[6cm]{\underline{\makebox[5.5cm][c]{张三}}} \\[0.8cm]
  {\large 学号：} & \makebox[6cm]{\underline{\makebox[5.5cm][c]{3210001234}}} \\[0.8cm]
  {\large 实验日期：} & \makebox[6cm]{\underline{\makebox[5.5cm][c]{2025年3月15日}}} \\[0.8cm]
  {\large 指导老师：} & \makebox[6cm]{\underline{\makebox[5.5cm][c]{李老师}}} \\[0.8cm]
\end{tabular}
```
- 下划线长度与内容宽度：
  - 外层框 `\makebox[6cm]` 控制总宽度
  - 内层 `\makebox[5.5cm][c]{...}` 控制文字宽度与居中
  - 想要更长/更短的线，调整这两个长度

## 配色与标题
- 浙大蓝定义：
```latex
\definecolor{zjublue}{RGB}{0,48,135}
\definecolor{lightgray}{RGB}{240,240,240}
```
- 标题样式（`titlesec`）：
```latex
\titleformat{\section}{\color{zjublue}\Large\bfseries}{\thesection}{1em}{}
```
- 修改为黑色标题：去掉 `\color{zjublue}` 或换为 `\color{black}`

## 页眉页脚（fancyhdr）
- 页眉左侧文字、右侧日期、页脚页码，均可在 `\pagestyle{fancy}` 下调整
- 修改页眉线颜色/粗细：调整 `\headrulewidth` 或自定义命令

## 页边距（geometry）
- 统一在：
```latex
\geometry{
  top=2.5cm,
  bottom=2.5cm,
  left=2.5cm,
  right=2.5cm
}
```
- 根据学院或任课老师要求进行微调

## 三线表（booktabs）
- 模板与示例均已使用三线表
- 规范写法示例：
```latex
\begin{tabular}{c c c}
  \toprule
  列1 & 列2 & 列3 \\
  \midrule
  a & b & c \\
  \bottomrule
\end{tabular}
```
- 不建议使用竖线与多余横线

## 化学公式与单位
- 化学方程式：`mhchem`，示例 `\ce{CH3COOH + NaOH -> CH3COONa + H2O}`
- 结构式：`chemfig`
- 单位：`siunitx`，示例 `\SI{25.00}{mL}`

## 字体与中文（ctex）
- 已内置中文支持，XeLaTeX 编译
- 若需指定字体，可用：
```latex
\setCJKmainfont{Source Han Sans SC} % 示例
```

## 路径问题（常见）
- 模板位于 `templates/`，示例位于 `examples/`，图片在 `figures/`
- 模板/示例中引用图片时，请使用相对上级目录的路径：`../figures/...`
- 若你把 `.tex` 移到项目根目录，请把路径改回 `figures/...`