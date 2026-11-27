# Alpöge–Claude 关于黎曼猜想的论证 · 中文完整翻译

> *The Alpöge–Claude Argument for the Riemann Hypothesis* — 完整中文翻译
> 原作者：Jimmie Adriazola（Arizona State University），2026-11-26
> 英文原文与 LaTeX 源码仓库：[jimjamzola/RH-Alpoge-Reconstruction](https://github.com/jimjamzola/RH-Alpoge-Reconstruction)

本仓库是一篇 117 页数学论文的**完整中文翻译**，三种可读版本 + 可编译的 LaTeX 源码。

## 在线阅读

启用 GitHub Pages 后：<https://liyiliuxingyu.github.io/Alpoge-Claude-RH-zh/>（目录页开始）。

## 内容

| 文件 | 说明 |
|---|---|
| `docs/index.html` | 在线/离线 HTML 版（公式已预渲染为 SVG，完全离线，手机阅读友好） |
| `latex/main.pdf` | LaTeX 编译成品：A4，117 页，封面 + 目录 + 页眉页码 |
| `latex/main.tex` | LaTeX 源码（单文件，无外部依赖，仅需字体） |
| `translation.md` | Markdown 版（保留 $$ 数学源码，便于二次排版） |
| `original/*.pdf` | 英文原文（便于对照） |

## 规模与保真度

- 原文 117 页 → 译文 HTML 15 页正文 + 目录，中文约 **7.4 万汉字**，**约 6800 个公式片段**；PDF 版 117 页。
- 章节、定理/命题/引理/推论/假设编号、公式编号（含自定义标签 (D)、(★) 等）与原文一一对应。
- 数学公式与原文**逐字符一致**（脚本全量比对，0 处不符）。
- 参考文献 29 条，按**首次引用顺序**重新编号（条目内容与原 PDF 相同，顺序不同）。
- Lean 4 源码超链接保留（HTML 版可点击，PDF 版为蓝色链接）。

## 编译 LaTeX

```bash
cd latex
xelatex main.tex   # 连跑 3 次（目录/书签稳定）
```

依赖：`ctex` 宏包 + 中文字体。导言区三条 `\setCJKmainfont / \setCJKsansfont / \setCJKmonofont`
默认指向 Noto Serif/Sans/Mono CJK SC；换机器时改成该机可用字体即可（如 SimSun、Source Han Serif SC、FandolSong）。

## 翻译方式与校验

1. 从原文公开的 LaTeX 源码出发，用脚本把 `\ref`/`\cite`/`\href`/定理环境/公式编号一次性落成文本；
2. 分段并行翻译（每段只写自己的文件），统一术语表（行列式、格拉姆行列式、带号超出量、扩散、好形式、开胞腔、塞尔默…）；
3. 机器校验：数学片段序列、标题编号结构、引用序列、加粗符、证明结束符、标记逐项比对；
4. 编译校验：LaTeX 0 错误、0 缺字；HTML 公式预渲染 0 失败。

## 免责声明

- 本文是**译文**，不是新结果：原文本身是一份条件性工作稿，其结论依赖文中的「假设 S」等算术假设，作者明言把其余 Lean 论证转化为算术假设成立的工作仍在进行。
- 译文力求忠实，但**不构成对原文数学内容的独立验证**；学术引用、讨论请以原文为准。
- 译文由 AI 辅助完成，可能有理解偏差；欢迎提 Issue 指正。

## 许可与致谢

- 原文及其 LaTeX 源码以 [CC BY 4.0](LICENSE) 发布（见原文仓库 LICENSE）；本译文为其衍生作品，同样以 **CC BY 4.0** 发布，并保留原作者署名。
- 感谢 Jimmie Adriazola 公开论文与源码；感谢 Levent Alpöge、Claude、Luke Sernau 及 Anthropic 的合作者所做的工作。
- 英文原文引用格式见 `NOTICE.md`。

## 仓库结构

```
.
├── docs/                 # HTML 版（GitHub Pages 源）
│   ├── index.html        # 目录页
│   └── p01–p15.html      # 正文 15 页
├── latex/
│   ├── main.tex
│   └── main.pdf
├── original/
│   └── The-Alpoge-Claude-Argument.pdf
├── translation.md
├── NOTICE.md
└── LICENSE
```
