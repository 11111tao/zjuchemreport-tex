## ZJU Chemistry Report LaTeX Template
<p align="center">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/License-MIT-yellow.svg"></a>
  <a href="https://www.latex-project.org/"><img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-3776AB?logo=latex&logoColor=white"></a>
  <img alt="XeLaTeX" src="https://img.shields.io/badge/Engine-XeLaTeX-blue">
  <img alt="中文" src="https://img.shields.io/badge/语言-中文-red.svg">
  <a href="https://github.com/11111tao/zjuchemreport-tex"><img alt="Stars" src="https://img.shields.io/github/stars/11111tao/zjuchemreport-tex?style=social"></a>
</p>

专为浙江大学化学实验课程设计的简洁、美观、易上手的 LaTeX 实验报告模板。  
仓库: [github.com/11111tao/zjuchemreport-tex](https://github.com/11111tao/zjuchemreport-tex) · 许可证: MIT

### 特色
- **规范封面**: 顶部校名 `char`，下方放大 `logo`
- **易填信息**: 个人信息带下划线，内容居中
- **三线表格**: 全表格使用 `booktabs`
- **化学专用**: `mhchem`、`chemfig`、`siunitx`
- **中文优先**: 基于 `XeLaTeX` 编译

### 目录结构
```
.
├─ templates/
│ └─ chemistry_report_template.tex
├─ examples/
│ └─ acid_base_titration.tex
├─ figures/
│ ├─ logo.png
│ └─ char.png
├─ docs/
│ ├─ usage.md
│ └─ customization.md
├─ screenshots/ 
├─ CHANGELOG.md
├─ LICENSE
├─ .gitignore
└─ README.md
```




### 快速开始
- 复制模板并编译
1. **下载模板压缩包**  
   点击 [Releases 页面](https://github.com/11111tao/zjuchemreport-tex/releases) 或右上角绿色 `Code` 按钮，选择 `Download ZIP`，下载后解压。

2. **打开文件夹**  
   用资源管理器（如“此电脑”）进入解压后的文件夹。

3. **复制模板**  
   进入 `templates/` 文件夹，将 `chemistry_report_template.tex` 复制到你喜欢的位置（建议新建一个自己的文件夹）。

4. **填写内容**  
   用 TeX 编辑器（如 VS code、TeXworks、TeXstudio、Overleaf 等）打开 `.tex` 文件，按照注释提示填写实验题目、姓名、学号等。

5. **编译生成 PDF**  
   - 推荐用 XeLaTeX 编译（在编辑器里选择 XeLaTeX，点击“编译”按钮即可）。
   - 通常需要编译两次，PDF 就会在同一文件夹下生成。

6. **插入图片**  
   - 图片文件在 `figures/` 文件夹（如 `logo.png`、`char.png`）。
   - 不要移动图片或 `.tex` 文件位置，否则图片路径会失效。

>

如需详细步骤和截图，请参考 [`docs/usage.md`](docs/usage.md)。


### 路径说明
- 模板与示例在子目录，图片用相对路径：
  - 模板 `templates/*.tex` → `../figures/logo.png`
  - 示例 `examples/*.tex` → `../figures/logo.png`
- 若将 `.tex` 放在仓库根目录，改为：`figures/logo.png`

### 依赖
- TeX Live 2023+（或同等）
- 编译器：XeLaTeX（推荐）

### 预览
- 可在 `screenshots/` 中查看效果图（封面、正文、表格等）

更多用法与自定义请见 `docs/usage.md` 与 `docs/customization.md`。欢迎提交 Issue/PR 到 `11111tao/zjuchemreport-tex`。