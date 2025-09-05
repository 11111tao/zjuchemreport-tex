# 使用指南

## 快速开始
- 模板位置：`templates/chemistry_report_template.tex`
- 示例位置：`examples/acid_base_titration.tex`
- 资源图片：`figures/logo.png`, `figures/char.png`

编译（推荐 XeLaTeX，需至少两次编译）：
```bash
xelatex your_report.tex
xelatex your_report.tex
```

## 路径说明
- 模板中的图片引用相对路径为：`../figures/char.png` 与 `../figures/logo.png`（因为模板在 `templates/` 下）
- 示例中的图片引用相对路径为：`../figures/...`（因为示例在 `examples/` 下）
- 若你把模板复制到项目根目录使用，请把路径改为：`figures/...`

## 常用位置与编辑点
- 封面题目：搜索 `[在此填写实验题目]` 替换
- 个人信息（带下划线且内容居中）：
  - “姓名、学号、实验日期、指导老师”位于封面下方表格中
- 各章节结构：
  - 目的、原理、试剂与仪器、步骤、数据与处理、现象、结果与讨论、小结、参考文献

## 表格规范（已默认三线表）
- 已引入 `booktabs`，使用 `\toprule` `\midrule` `\bottomrule`
- 已去除竖线与多余横线，符合学术三线表规范

## 编译依赖（常用）
- `ctex`（中文）
- `booktabs`（三线表）
- `mhchem`（化学方程式）
- `chemfig`（结构式）
- `siunitx`（国际单位制）
- `fancyhdr` `titlesec` `hyperref` 等

## 目录和参考文献（可选）
- 目录：取消注释 `\tableofcontents` 和紧随的 `\newpage`
- 参考文献：可手写 `enumerate`，或改用 BibTeX（需自建 `.bib` 与编译流程）