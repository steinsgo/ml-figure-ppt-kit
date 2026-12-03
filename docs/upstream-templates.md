# 没有收录的上游模板：链接和逐页注意事项

核对日期是 2026-12-03。下面的页码都是**上游文件自己的页码**。这些结论是对许可条款的整理，不是法律意见；上游文件和许可以后可能会变，用之前请再核对一次。

## 通用规则

- 模板作者给的许可（MIT、Apache-2.0）只覆盖模板作者自己画的部分。照着某篇论文的图重画的页面，原论文的版权不会因此转给你。
- 把这类图画进论文时：
  - 能认出来的部分，图注写 “Adapted from [原论文]”；
  - 原论文是 CC BY 的，写全署名行；
  - 原论文没有开放许可的，要先取得原权利人许可，或者按自己的版式重画。
- 转发模板文件本身时，要附上模板的许可全文，并保留原作者的署名和水印（Apache-2.0 第 4(c) 条）。

## drawio-dl-template

- **链接**：https://github.com/kevinchien920819/drawio-dl-template ，核对时的提交是 `96826cd`。
- **许可**：MIT，Copyright (c) 2026 icebird。
- **用法**：
  1. 在 draw.io 里 File → Open Library from → Device，载入 `library/` 下的 `DL_Basic.xml`、`DL_Module.xml` 或 `models/*.xml`；
  2. 全选，在 Text 面板的 Advanced 里勾选 Convert Labels to SVG；
  3. File → Export as → SVG；
  4. 在 PowerPoint 里插入 SVG，再「转换为形状」。
- **单个形状**（方块、箭头、卷积块等）：可以直接用；转发时附 MIT 许可。
- **「完整模型」图**（Transformer、Swin、U-Net、DiT、LLaMA、Mamba、Mixtral 等）是照原论文画的，用时要引用原论文。
  - 这几篇是 CC BY 4.0，写全署名行即可：Swin（arXiv:2103.14030）、DiT（arXiv:2212.09748）、LLaMA（arXiv:2302.13971）、Mamba（arXiv:2312.00752）、Mixtral（arXiv:2401.04088）。
  - 其他论文按原论文的许可处理。

## ML Visuals（dair.ai）

- **链接**：https://github.com/dair-ai/ml-visuals 。幻灯片在 Google Slides 上：https://docs.google.com/presentation/d/11mR1nkIR9fbHegFkcFq8z9oDQ5sjv8E3JJp1LfLGKuk
- **许可**：仓库的 LICENSE 是 MIT（Copyright (c) 2020 dair.ai）。幻灯片本身在 Google Slides 上，README 和第一页备注里的使用条款允许免费使用和再分发，维护者在 issue #2 里称幻灯片也是 MIT。各页备注里写了这一页的作者，转发时要保留。
- **页码**：按 2026-12-03 导出的 62 页版本。Google Slides 是在线文档，以后页码可能会变。

**别直接用**：以下几页几乎逐框照搬论文原图，而原论文只有 arXiv 默认许可。
- 第 10–11 页：Transformer 的图 1；
- 第 53 页：GoogLeNet 的图 2(b)；
- 第 57 页下半部分：Veit 等 2016 年论文的图 1；
- 第 59 页：NASNet 的图 4。

**改编自具体论文**：用时写 Adapted from，并按原论文的许可处理。
- 第 33–36 页：DEN（arXiv:1708.01547）；
- 第 51 页：U-Net；
- 第 55 页：GoogLeNet；
- 第 56 页：Inception-v3（arXiv:1512.00567）；
- 第 57 页上半部分：ResNet；
- 第 58 页：DenseNet（arXiv:1608.06993）。

**课程页**：第 16–18、32、37–38、40、44–49 页，是按吴恩达 Deep Learning Specialization（DeepLearning.AI）的讲义画的。我们没有逐页和讲义比对过。用时注明 “inspired by Andrew Ng, Deep Learning Specialization (DeepLearning.AI)”。

**第 62 页**出自 CS231n，MIT 许可，Copyright (c) 2015 Andrej Karpathy。

## 深度学习与大模型 PPT 绘图模板（wxwsir/DeepLearningDrawingTemplate）

- **链接**：https://github.com/wxwsir/DeepLearningDrawingTemplate ，核对时的提交是 `b1f4cc9`。
- **许可**：Apache-2.0。
- **文件**：
  - `大模型绘图模板.pptx`：49 页；
  - `机器学习深度学习绘图模板.pptx`：52 页；
  - `注意力机制.pptx`：14 页。
- **截图不在许可内**：每页把论文原图的截图（“Original image”）和重画版并排放。截图不在 Apache-2.0 的许可范围内，重画版能不能用，要看原论文的许可。
- **原作者水印**：页面背景上有原作者「托尔cv」的水印，转发时要保留。

下面按我们的核对结果分组。原图截图就在原文件里，可以自己对照。为了简洁，下面把三个文件简称为「大模型」「机器学习深度学习」「注意力机制」。

**可以用，写原论文的署名行**

- **原图是 CC BY 4.0**（12 页）：
  - 大模型：
    - 第 2 页：Riedler & Langer，arXiv:2410.21943；
    - 第 16 页：Yin 等，arXiv:2306.13549；
    - 第 17 页：Wang 等，arXiv:2308.11432；
    - 第 35 页：Swin，arXiv:2103.14030；
    - 第 41 页：BLIP，arXiv:2201.12086；
    - 第 48 页：Karimi & Poullis，arXiv:2503.04006。
  - 机器学习深度学习：
    - 第 15 页：Mamba，arXiv:2312.00752；
    - 第 24 页：Swin，arXiv:2103.14030；
    - 第 38 页：Attention U-Net，arXiv:1804.03999；
    - 第 42 页：xLSTM，arXiv:2405.04517；
    - 第 44 页：DALL·E 2，arXiv:2204.06125；
    - 第 49 页：Zhang 等，arXiv:2203.03952。
  - 注意：大模型第 2、16、48 页上有来源不明的小图标，第 17 页有 13 个 OpenAI 标志。用之前换成 Tabler 或 Material 的通用图标。
- **原图是 CC0**：
  - 大模型第 37 页：DETR；
  - 大模型第 43 页：MobileVLM V2。这一页上有来源不明的小图标。
- **原图是 ACL Anthology 的 CC BY 4.0**：
  - 大模型第 20 页：DeepSeekMoE，2024.acl-long.70；
  - 大模型第 31 页：BERT，N19-1423。
  - 大模型第 29 页可能对应 BERT 的图 3，但还没确认 ACL 正式版里有这张图。

**不要用进论文**

- **原图只有 arXiv 默认许可**（32 页）：
  - 大模型：第 4、5、6、9、14、39、42、47 页；
  - 机器学习深度学习：第 2、9、11、16、17、18、19、20、21、26、28、29、30、32、36、41、45、46、48 页；
  - 注意力机制：第 3、4、7、9、10 页。
  - 例外：机器学习深度学习第 16、17 页可能对应 DSCNet 仓库（MIT）里的图，还没比对。
- **原图是 ND（禁止演绎）许可**：大模型第 13、32 页；注意力机制第 11 页。
- **原图是 NC（非商业）许可**，不能放进商业出版社的论文：
  - 大模型第 18 页：Umar Jamil 的讲义，CC BY-NC 4.0；
  - 大模型第 19 页：Datawhale tiny-universe，CC BY-NC-SA 4.0；
  - 机器学习深度学习第 47 页：Vision Permutator，CC BY-NC-SA 4.0；
  - 注意力机制第 8 页：Luong 等，EMNLP 2015，CC BY-NC-SA 3.0。
- **原图版权在期刊出版社**：
  - 机器学习深度学习第 35 页：Elsevier；
  - 机器学习深度学习第 37 页：IEEE；
  - 注意力机制第 14 页：IEEE。
- **原图出自博客或 OpenAI 报告**，保留所有权利：
  - 大模型第 12 页：Lil'Log；
  - 大模型第 30 页：GPT-1；
  - 机器学习深度学习第 39 页：colah；
  - 注意力机制第 12、13 页：Raschka。
- **原图出自 AGPL-3.0 仓库**：大模型第 3 页，QAnything。

**拿不准，先别用，或者自己重画**

- **照 Transformer 原图（arXiv 默认许可）重画**：大模型第 34 页；机器学习深度学习第 23、27 页；注意力机制第 2 页。
- **依据官方仓库的许可（MIT 或 Apache）放出的图**：仓库许可是否覆盖 README 里的图片，说不准。
  - 大模型：第 21 页（DeepSeek-V2）、第 36 页（ViT）、第 40 页（CLIP）；
  - 机器学习深度学习：第 22 页（SENet）、第 25 页（ViT）、第 43 页（DenseTeacher）；
  - 注意力机制：第 5 页（SENet）、第 6 页（ECA）。
- **出处不明**：大模型第 8、10、11、23、25、26、27、45、46、49 页；机器学习深度学习第 31 页。
- **通用示意图**：机器学习深度学习第 1、3–8、10、12–14、33、34、40、50、51 页。大多是教科书式的图，但其中几页在原文件里配有原图截图，不是原创。

**页面上有品牌标志**：大模型第 3、4、8、9、10、14、17、25、26、45 页。标志包括 OpenAI、Meta、DeepSeek、通义千问、LangChain、GitHub 等。转发或用进论文之前，换成文字或通用图标。

**照官方文档的图重画**：大模型第 24 页照 MCP（Model Context Protocol）官方文档的架构图画。那份文档原来在 modelcontextprotocol/docs 仓库里，许可是 MIT，Copyright (c) 2024–2025 Anthropic, PBC and contributors；用时附 MIT 全文和这行版权声明。MCP 主仓库后来把文档改成了 CC BY 4.0，以你取用时的版本为准。

**机器学习深度学习第 52 页**是配色板，可以用。

**分节页和标题页**：大模型第 1、7、15、22、28、33、38、44 页和注意力机制第 1 页，只有节名或标题，没有可取用的图。

## HandyFigure

- **链接**：https://github.com/xinntao/HandyFigure 。PPT 源文件在 Release「PPT-source」里，一共 23 个 PPTX。
- **许可**：MIT，Copyright (c) 2020-2022 Xintao Wang。
- **我们只核对了其中 4 个**：`template.pptx`、`basic_neurons.pptx`、`GFPGAN_overview.pptx`、`RealESRGAN_network.pptx`。
  - 这 4 个 PPT 里都有皮卡丘（宝可梦角色）。
  - `GFPGAN_overview.pptx` 里有真人人脸照片。
  - `RealESRGAN_network.pptx` 里有 Mandrill 测试图和一张风景照。
  - `basic_neurons.pptx` 的神经网络图是对 NVIDIA 插图的仿绘，原文件里自己注明了。
  - GFPGAN 和 Real-ESRGAN 的框图已经在 IEEE 的会议上发表，版权在 IEEE。
- **其余 19 个没有核对**：多是作者已发表论文（IEEE、Springer 等出版社）的配图和效果图。用之前逐个检查里面的照片、测试图，以及框图的版权归属。
- **用法**：只取通用的箭头、方块、神经元圆圈，用之前删掉上面这些第三方内容。

## OPA-DPO

- **链接**：https://github.com/zhyang2226/OPA-DPO （`assests/README/draw_fig.pptx`）。
- **许可**：MIT，Copyright (c) Microsoft Corporation。
- **注意**：
  - 文件里有机器人卡通、OpenAI 标志和图片占位图标，都没有来源。
  - 论文（CVPR 2025）正式版的版权归属还没查清。
  - 本库没有收录。

## Bioicons 全集

- **链接**：https://bioicons.com 。每个图标单独授权。
- **品牌标志**：TensorFlow、Keras、Python、Colab 的标志没有权利人给出的许可；Julia 标志是 CC BY-NC-SA 4.0；R 标志是 CC BY-SA 4.0；Rust 标志是 CC BY 4.0；Jupyter 和 PyTorch 标志是 BSD。它们都是商标，不适合放进论文图。
- **Ferruz 的图标**：Noelia Ferruz 的 4 个图标（Attention-mechanism、Convolutional-network、Hidden-Markov-Model、Recurrent-Neural-Network）在 Bioicons 上标的是 CC BY 4.0。它们和她论文（arXiv:2201.07338，CC BY-NC-SA 4.0）的图 2(b) 相同，我们查不到单独的 CC BY 授权记录。在确认之前，按 BY-NC-SA 处理。
