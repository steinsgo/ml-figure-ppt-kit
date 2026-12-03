# 机器学习论文配图 PPT 素材库（ML Figure PPT Kit）

画论文框架图、机制图时用的 PowerPoint 素材，包括三部分：

- 可改色的图标；
- 由顶会论文图转换来的可编辑形状；
- 一份调查：顶会论文作者用什么工具画图。

图标页和论文图页都写明了来源和许可。用到论文图时，把那一页红框里的署名行写进图注，参考文献里同时引用原论文。

![封面](docs/preview/cover.png)

English summary: [see the end of this page](#english).

## 下载

- **只要 PPT**：下载 [`ml-figure-ppt-kit.pptx`](ml-figure-ppt-kit.pptx)，共 50 页，约 7.7 MB。最后一页附有 MIT 和 Apache-2.0 的许可文本，单独转发 PPT 时也带着。
- **还要原始图文件**（PDF、SVG、PNG、drawio、TikZ、PPTX）：在本页点 Code → Download ZIP，或者 `git clone`。这些文件在 [`figure-sources/`](figure-sources/) 文件夹里。

## 里面有什么

| 节 | 页码 | 内容 | 许可 |
|---|---|---|---|
| 0 封面与许可 | 1–2 | 用法、许可总览 | 本库自写，CC BY 4.0 |
| 1 图标 · Tabler | 3–4 | 54 个线条图标，已转成形状 | MIT |
| 2 图标 · Material Symbols | 5 | 37 个填充图标，已转成形状 | Apache-2.0 |
| 3 图标 · Bioicons 机器学习 | 6 | 18 个图标 | CC0 |
| 4 顶会作者怎么画 | 7–9 | 调查了 32 篇量化/机制类论文：作者用什么工具画图、各组的风格、哪些图能直接用 | 本库自写，CC BY 4.0 |
| 5 顶会图源 | 10–49 | 32 张论文图（19 张是可编辑形状加原图对照，13 张只有位图）、datablations 的可编辑 PPT 源文件、Engram 和 NNTikZ 的参考图 | 逐页标注：CC BY 4.0 / MIT / Apache-2.0 |
| 6 附录 | 50 | MIT 和 Apache-2.0 许可文本 | — |

**图标**

![图标页](docs/preview/icons.png)

**调查摘要**

![调查摘要](docs/preview/survey.png)

**许可页**

![许可页](docs/preview/licence-pages.png)

**论文图（节选）**

![论文图节选](docs/preview/paper-figures.png)

**源文件与参考图**

![源文件与参考图](docs/preview/sources-and-references.png)

预览图是用 LibreOffice 渲染的，字距和换行和 PowerPoint 里略有不同。

## 怎么用

1. 打开 PPT，在左侧缩略图里右键 →「全部折叠」，就能按节浏览。
2. 把需要的形状复制到自己的 PPT，改颜色、字体，再导出 PDF 插进论文。
3. 用到第 5 节的哪张图，就把那一页红框里的署名行写进图注，参考文献里同时引用原论文。哪怕只取一部分、改了颜色或重画，也要这样做。
4. Tabler、Material Symbols 和 Bioicons 的图标一般不用在图注里署名。如果转发图标本身，要附上许可全文（PPT 第 50 页，或 [`LICENSES/`](LICENSES/)）。
5. `figure-sources/Icons` 里的 Twemoji 图标是 CC BY 4.0，画进论文图时要写署名行；Fluent Emoji 是 MIT。署名行见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 第 2.1 节。

## 许可与署名

- **第三方素材**按各自的许可提供。[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 逐项写了来源、版本、许可、版权声明、改动和署名行。许可全文在 [`LICENSES/`](LICENSES/)。
- **本库自己写的内容**按 CC BY 4.0 提供，范围见 [`LICENSE.md`](LICENSE.md)。整个仓库没有统一套用一个许可。
- **照着论文图重画的子图**，不管改没改颜色，图注都要写 “Adapted from [原论文]”。
  - 原图是 CC BY 这类开放许可的，写清署名行就够了。
  - 原图版权在出版社，或者只有 arXiv 默认许可的，出版社一般要求先取得原权利人许可。例如 Elsevier 写明，只改颜色是不够的。
- **本库没有收录的素材**：NC（非商业）和 ND（禁止演绎）许可的素材、品牌标志，以及来源不明的第三方图片。

## `figure-sources/` 里有什么

按论文或仓库分文件夹，包括：

- 论文作者上传到 arXiv 的原始图文件（PDF），以及我们转换的 SVG；
- 从 ACL Anthology 论文页面裁出的图；
- 代码仓库里的 PNG、PDF、drawio、TikZ 源文件；
- Fluent Emoji 和 Twemoji 图标。

`*.vector.svg` 是去掉了位图的版本。逐个文件的来源和改动见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) 第 2 节。

## 没有收录、可以去上游下载的

| 素材 | 链接 | 许可 | 注意 |
|---|---|---|---|
| drawio-dl-template（draw.io 深度学习组件） | https://github.com/kevinchien920819/drawio-dl-template | MIT | 「完整模型」图是照原论文画的，用时引用原论文 |
| ML Visuals（dair.ai，Google Slides） | https://github.com/dair-ai/ml-visuals | 仓库是 MIT（Copyright (c) 2020 dair.ai）；幻灯片的使用条款写在 README 和首页备注里 | 有几页几乎照搬论文原图 |
| 深度学习与大模型 PPT 绘图模板 | https://github.com/wxwsir/DeepLearningDrawingTemplate | Apache-2.0 | 多数页照着论文图重画，要按原论文的许可处理；转发时保留原作者的署名和水印 |
| HandyFigure | https://github.com/xinntao/HandyFigure/releases/tag/PPT-source | MIT | Release 里有 23 个 PPT，我们只查了其中 4 个：都有第三方卡通，有的还有真人照片和仿绘的 NVIDIA 插图。其余的用前逐个检查 |
| Bioicons 全集 | https://bioicons.com | 每个图标单独授权 | 品牌标志不适合放进论文图；Noelia Ferruz 的 4 个图标和她论文（CC BY-NC-SA）的图 2(b) 相同，本库没有收录 |

每个模板逐页能不能用，见 [`docs/upstream-templates.md`](docs/upstream-templates.md)。

## 目录

```
ml-figure-ppt-kit.pptx       PPT 素材库（50 页）
figure-sources/              论文图和仓库源文件
LICENSES/                    各来源的许可全文
THIRD_PARTY_NOTICES.md       逐项列出来源、许可、版权声明、改动和署名行
LICENSE.md                   本仓库自有内容的许可（CC BY 4.0）和适用范围
docs/upstream-templates.md   没收录的上游模板：链接和逐页注意事项
docs/preview/                README 用的预览图
```

## 免责声明

这里的许可信息是对各来源许可条款的整理，核对日期是 2026-12-03，不是法律意见。上游的许可可能会变，用之前请到原来源再核对一次。

如果你是某项素材的权利人，想修改署名或者要求移除，请开 issue。

## English

ML Figure PPT Kit is a PowerPoint asset library for drawing framework and mechanism figures in machine-learning papers. It contains:

- recolourable icons from Tabler, Material Symbols and Bioicons;
- 32 figures whose licences allow reuse (CC BY 4.0 papers, MIT or Apache-2.0 code repositories, and dl-visuals): 19 converted to editable shapes and shown beside the original, 13 as scaled bitmaps;
- a short survey of the tools that authors of such figures use.

Every icon and figure page states its source and licence, and the last page carries the MIT and Apache-2.0 licence texts. When you reuse a paper figure, copy the credit line in that page's red box into your caption, and cite the paper.

Third-party material keeps its own licence. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [LICENSES/](LICENSES/). The repository's own content is CC BY 4.0; [LICENSE.md](LICENSE.md) gives the scope.

Material under non-commercial or no-derivatives licences, brand logos, and third-party images of unknown origin were left out. Licence information was checked on 2026-12-03 and is not legal advice.
