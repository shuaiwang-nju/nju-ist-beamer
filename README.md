# 南京大学智能科学与技术学院 Beamer 模板

这是一个基于 Beamer 的 LaTeX 演示文稿模板，专为南京大学智能科学与技术学院设计。

## 文件结构

```
nju_ist_beamer_template/
├── main.tex              # 主 LaTeX 文件
├── figs/                 # 图片文件夹
│   ├── nju_logo.png      # 南京大学校徽
│   ├── nju_is_logo.png   # 智能科学与技术学院 logo（右上角）
│   └── nju_is_logo_black.png  # 智能科学与技术学院 logo（标题页）
├── bibs/                 # 参考文献文件夹
│   └── references.bib    # 示例参考文献文件
└── README.md            # 本文件
```

## 使用方法

### 1. 编译文档

使用 XeLaTeX 编译（因为使用了中文字体）：

```bash
xelatex main.tex
```

如果使用了参考文献，需要完整编译流程：

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

### 2. 修改文档信息

在 `main.tex` 中找到以下部分并修改：

```latex
\title[演示标题]{演示标题}
\subtitle{副标题}
\author{Shuai Wang}
\institute{南京大学智能科学与技术学院}
\date{\today}
```

### 3. 添加内容

- 在 `\begin{document}` 和 `\end{document}` 之间添加你的内容
- 使用 `\section{}` 创建章节
- 使用 `\begin{frame}...\end{frame}` 创建幻灯片

### 4. 使用参考文献

1. 在 `main.tex` 中取消注释：
   ```latex
   \addbibresource{bibs/references.bib}
   ```

2. 在 `bibs/references.bib` 中添加参考文献条目

3. 在文档中使用 `\cite{key}` 或 `\footcite{key}` 引用

4. 在文档末尾取消注释参考文献页面：
   ```latex
   \begin{frame}[allowframebreaks]
   \frametitle{参考文献}
   \footnotesize
       \printbibliography
   \end{frame}
   ```

## 模板特性

- **主题**: Madrid 主题 + Beaver 颜色主题
- **颜色方案**: 红色标题栏，浅色块背景
- **字体**: 
  - 中文：FandolHei（正文），FandolKai（无衬线）
  - 英文：Noto Sans CJK SC
  - 等宽：JetBrains Mono
- **Logo**: 
  - 标题页显示南京大学校徽和学院 logo
  - 每页右上角显示学院 logo
- **页脚**: 显示作者、标题和页码
- **自动目录**: 每个 section 前自动显示目录

## 常用命令

### Frame 标题和副标题

```latex
\begin{frame}
\frametitle{主标题}
\framesubtitle{副标题（可选）}
内容
\end{frame}
```

### 块环境

```latex
\begin{block}{标题}
内容
\end{block}

\begin{alertblock}{注意}
重要信息
\end{alertblock}

\begin{exampleblock}{示例}
示例内容
\end{exampleblock}
```

### 列布局

```latex
\begin{columns}
\begin{column}{0.5\textwidth}
左列内容
\end{column}
\begin{column}{0.5\textwidth}
右列内容
\end{column}
\end{columns}
```

### 数学公式

```latex
行内公式：$E = mc^2$

行间公式：
\[
\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}
\]
```

## 注意事项

1. **编译引擎**: 中文必须使用 XeLaTeX，不能使用 pdfLaTeX
2. **字体**: 确保系统安装了所需字体（FandolHei, FandolKai, JetBrains Mono, Noto Sans CJK SC）
3. **图片格式**: 支持 PNG, JPG, PDF 等常见格式
4. **参考文献**: 使用 BibTeX 后端，需要运行完整的编译流程

## 作者信息

- **作者**: Shuai Wang
- **邮箱**: shuaiwang@nju.edu.cn
- **单位**: 南京大学智能科学与技术学院


