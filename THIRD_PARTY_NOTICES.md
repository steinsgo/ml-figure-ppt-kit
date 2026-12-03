# Third-party notices

Checked on 2026-12-03.

This file lists the third-party material in this repository. For each item it gives:

- where the material comes from and which version was used;
- its licence;
- the copyright notice it carries;
- what was changed.

Third-party material stays under its own licence. The repository's own licence (see [LICENSE.md](LICENSE.md)) does not apply to it. The full licence texts are in [LICENSES/](LICENSES/).

本文件逐项列出仓库里的第三方素材：来源、版本、许可、版权声明和改动。第三方素材按各自的许可提供，不受本仓库许可的约束。许可全文见 `LICENSES/`；PPT 第 50 页也附有 MIT 和 Apache-2.0 的许可文本。用进论文图时，把下面的署名行写进图注，参考文献里同时引用原论文；PPT 里每张论文图那一页的红框里也有同一行。

This is a summary of licence terms, not legal advice. Before you reuse anything, check the source again.

## How to credit

- **Paper figures (deck pages 12–49 and `figure-sources/`).** Put the credit line for that source into the figure caption and cite the original paper. Each line is in the deck's red box and in the tables below. The lines end in "modified". Drop it only if you reuse the material completely unchanged.
- **Tabler and Material Symbols icons.** No caption credit is customary. If you redistribute the icons themselves (for example, this deck), include the licence text. Page 50 of the deck carries the MIT notices and permission text; the full Apache-2.0 text is in that page's speaker notes.
- **Bioicons icons.** These are CC0, so no credit is needed.
- **Twemoji icons in `figure-sources/Icons`.** These are CC BY 4.0, so a figure that uses them needs the Twemoji credit line in §2.1. Fluent Emoji icons there are MIT and follow the Tabler rule.
- **PetarV-TikZ and NN-Models-drawio templates.** These are MIT. If a figure is recognisably based on one of them, use the credit line in §2.1.
- **Redrawn figures in general.** If you redraw a figure from someone else's paper, write "Adapted from [paper]" whatever the licence. Where the original is not openly licensed, publishers usually require permission for a figure that is substantially similar. Elsevier, for example, states that a simple colour change is never sufficient.

## 1. The deck `ml-figure-ppt-kit.pptx`

### 1.1 Tabler Icons — pages 3–4 (54 icons)

| | |
|---|---|
| Source | https://tabler.io/icons ; SVGs fetched through the Iconify API (`https://api.iconify.design/tabler/<name>.svg`) on 2026-12-02/03; upstream repository https://github.com/tabler/tabler-icons (checked at commit `61253b1`, 2026-12-01) |
| Licence | MIT — [LICENSES/MIT-tabler-icons.txt](LICENSES/MIT-tabler-icons.txt) |
| Copyright | Copyright (c) 2020-2026 Paweł Kuna |
| Changes | Coloured `#1B1F24`, converted from SVG to PowerPoint shapes, resized |
| Icons | matrix, grid-4x4, table, circle-plus, plus, x, divide, math-function, sum, square-root-2, arrow-right, arrow-back-up, arrows-join-2, repeat, arrow-merge, layers-intersect, stack-2, box, cube, network, hierarchy-2, sitemap, git-merge, route, brain, brain-circuit, cpu, server, database, filter, scale, gauge, ruler, eye, focus, target, search, text-size, file-text, abc, check, alert-triangle, info-circle, lock, key, bulb, flask, chart-line, chart-bar, trending-down, zoom-in, zoom-out, circle-number-1, circle-letter-a |

### 1.2 Google Material Symbols — page 5 (37 icons)

| | |
|---|---|
| Source | https://fonts.google.com/icons ; SVGs fetched through the Iconify API (`https://api.iconify.design/material-symbols/<name>.svg`) on 2026-12-02/03; upstream repository https://github.com/google/material-design-icons (checked at commit `10ecc14`) |
| Licence | Apache License 2.0 — [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt). The upstream repository has no NOTICE file. |
| Copyright | The upstream LICENSE names no copyright holder; the icons are published by Google. |
| Changes (Apache-2.0 §4(b)) | These files were modified: coloured `#1B1F24`, converted from SVG to PowerPoint shapes, resized |
| Icons | grid-view-outline-rounded, add-circle-outline-rounded, calculate-outline-rounded, functions-rounded, function-rounded, arrow-forward-rounded, turn-right-rounded, merge-rounded, call-split-rounded, keyboard-return-rounded, layers-outline-rounded, deployed-code-outline, hub-outline, account-tree-outline-rounded, schema-outline-rounded, route-outline, neurology-outline, memory-outline-rounded, database-outline, filter-alt-outline, tune-rounded, scale-outline-rounded, speed-outline-rounded, visibility-outline-rounded, search-rounded, article-outline-rounded, check-rounded, warning-outline-rounded, check-circle-outline-rounded, lock-outline, key-vertical-outline-rounded, lightbulb-outline-rounded, science-outline, bar-chart-rounded, show-chart-rounded, trending-down-rounded, zoom-in-rounded |

### 1.3 Bioicons, "Machine Learning" category — page 6 (18 icons)

| | |
|---|---|
| Source | https://bioicons.com ; https://github.com/duerrsimon/bioicons (checked at commit `30f1dd7`), `static/icons/cc-0/Machine_Learning/<author>/<name>.svg` |
| Licence | Each icon is dedicated to the public domain under CC0 1.0 ([LICENSES/CC0-1.0.txt](LICENSES/CC0-1.0.txt)). No credit is required. The author names below are given as a courtesy. |
| Authors | Simon Dürr: ai, algorithm, autoencoder, automation, classification, datamining, genetic-algorithm, model-layers, neural-network-1, onehotencoding, pipeline, relu, sigmoid, variational-autoencoder. The pipeline icon is based on the public-domain Openclipart drawing "Buchner funnel and flask" by MeV (https://openclipart.org/detail/28348/buchner-funnel-and-flask-by-mev). GDJ (Openclipart): ai-bulb, ai-cognition, ai-head. fang-fangyang: intelligence. |
| Changes | 14 icons converted to PowerPoint shapes. autoencoder, intelligence, onehotencoding and pipeline are kept as SVG pictures. All are resized. The intelligence icon is a diagram exported from draw.io (app.diagrams.net); its shape is draw.io's built-in stencil `mxgraph.signs.healthcare.brain`. draw.io states that it makes no copyright claim on diagrams created with it. The empty margin and the word "Intelligence" of that export were cropped away. |
| Not included | The category's 9 trademark logos (TensorFlow, Keras, Python, Colab, Julia, Jupyter, PyTorch, R, Rust) and 4 icons by Noelia Ferruz. Bioicons lists the Ferruz icons as CC BY 4.0. They match the panels of Fig. 2(b) in arXiv:2201.07338, which is licensed CC BY-NC-SA 4.0, and we could not find a record of a separate CC BY grant, so we left them out. |

### 1.4 Paper figures, source files and reference images — pages 12–49

What the pages contain:

- **Editable pages.** The figure was converted from PDF to SVG and then to PowerPoint shapes; fonts and text positions were adjusted. A scaled bitmap of the original is shown beside it for comparison. Where the page says so, embedded bitmaps were removed.
- **Bitmap-only pages.** These show the original image, scaled.
- **Page 45** is page 1 of datablations' `cartoon.pptx`, including its 7 formula images. Colours and fonts are written as fixed values, and a credit label was added.
- **Pages 46–49** show reference images: Engram's `arch.png` and previews of the NNTikZ SVGs.
- **Page 50** reproduces the copyright notices of the MIT sources below and the MIT permission notice. Its speaker notes hold the full Apache-2.0 text.

| Deck pages | Source and version | Licence | Copyright notice to keep |
|---|---|---|---|
| 12–13 | G. Xiao et al., *SmoothQuant*, ICML 2023 — [arXiv:2211.10438v7](https://arxiv.org/abs/2211.10438v7) | CC BY 4.0 | © 2023 the author(s) |
| 14 | E. Frantar et al., *GPTQ*, ICLR 2023 — [arXiv:2210.17323v2](https://arxiv.org/abs/2210.17323v2) | CC BY 4.0 | — |
| 15 | T. Dettmers et al., *LLM.int8()*, NeurIPS 2022 — [arXiv:2208.07339v2](https://arxiv.org/abs/2208.07339v2) | CC BY 4.0 | — |
| 16 | T. Dettmers et al., *QLoRA*, NeurIPS 2023 — [arXiv:2305.14314v1](https://arxiv.org/abs/2305.14314v1) | CC BY 4.0 | — |
| 17 | J. Lin et al., *AWQ*, MLSys 2024 — https://github.com/mit-han-lab/llm-awq `figures/overview.png` @ `d6e797a` | MIT — [LICENSES/MIT-llm-awq.txt](LICENSES/MIT-llm-awq.txt) | Copyright (c) 2023 MIT HAN Lab |
| 18 | Y. Ma et al., *AffineQuant*, ICLR 2024 — https://github.com/bytedance/AffineQuant `fig/overview.png` @ `0f3ba93` | Apache-2.0 — [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt) | (the upstream LICENSE names no copyright holder) |
| 19–20 | Z. Liu et al., *LLM-QAT*, Findings of ACL 2024, pp. 467–484 — https://doi.org/10.18653/v1/2024.findings-acl.26 | CC BY 4.0 | © 2024 Association for Computational Linguistics |
| 21 | D. Du et al., *BitDistiller*, ACL 2024, pp. 102–116 — https://doi.org/10.18653/v1/2024.acl-long.7 | CC BY 4.0 | © 2024 Association for Computational Linguistics |
| 22 | R. Liu et al., *IntactKV*, Findings of ACL 2024, pp. 7716–7741 — https://doi.org/10.18653/v1/2024.findings-acl.460 | CC BY 4.0 | © 2024 Association for Computational Linguistics |
| 23 | A. Tseng et al., *QuIP#*, ICML 2024 — [arXiv:2402.04396v2](https://arxiv.org/abs/2402.04396v2) | CC BY 4.0 | © 2024 the author(s) |
| 24–25 | A. Tseng et al., *QTIP*, NeurIPS 2024 — [arXiv:2406.11235v4](https://arxiv.org/abs/2406.11235v4) | CC BY 4.0 | — |
| 26 | W. Huang et al., *BiLLM*, ICML 2024 — https://github.com/Aaronhuang-778/BiLLM `imgs/main_2.pdf` @ `dc137eb` | MIT — [LICENSES/MIT-BiLLM.txt](LICENSES/MIT-BiLLM.txt) | Copyright (c) 2024 Wei Huang |
| 27–28 | E. Frantar, D. Alistarh, *SparseGPT*, ICML 2023 — [arXiv:2301.00774v3](https://arxiv.org/abs/2301.00774v3) | CC BY 4.0 | — |
| 29, 40 | G. Xiao et al., *Efficient Streaming Language Models with Attention Sinks*, ICLR 2024 — [arXiv:2309.17453v4](https://arxiv.org/abs/2309.17453v4) | CC BY 4.0 | — |
| 30–31 | D. Dai et al., *Knowledge Neurons in Pretrained Transformers*, ACL 2022, pp. 8493–8502 — https://doi.org/10.18653/v1/2022.acl-long.581 | CC BY 4.0 | © 2022 Association for Computational Linguistics |
| 32 | A. Zhang et al., *MagR*, NeurIPS 2024 — [arXiv:2406.00800v2](https://arxiv.org/abs/2406.00800v2) | CC BY 4.0 | — |
| 33–34 | Y. Bondarenko, M. Nagel, T. Blankevoort, *Quantizable Transformers*, NeurIPS 2023 — [arXiv:2306.12929v2](https://arxiv.org/abs/2306.12929v2) | CC BY 4.0 | — |
| 35–39 | D. V. Godoy, *Deep Learning Visuals* — https://github.com/dvgodoy/dl-visuals @ `95f792b` (files listed in §2) | CC BY 4.0 | Daniel Voigt Godoy |
| 41 | J. Liu et al., *QLLM*, ICLR 2024 — [arXiv:2310.08041v3](https://arxiv.org/abs/2310.08041v3) | CC BY 4.0 | — |
| 42–43 | V. Malinovskii et al., *PV-Tuning*, NeurIPS 2024 — [arXiv:2405.14852v2](https://arxiv.org/abs/2405.14852v2) | CC BY 4.0 | — |
| 44–45 | N. Muennighoff et al., *Scaling Data-Constrained Language Models*, NeurIPS 2023 — https://github.com/huggingface/datablations `plotstables/cartoon.pptx` @ `1370131` | Apache-2.0 — [LICENSES/Apache-2.0.txt](LICENSES/Apache-2.0.txt) | (the upstream LICENSE names no copyright holder) |
| 46 | X. Cheng et al., *Conditional Memory via Scalable Lookup*, ACL 2026 — https://doi.org/10.18653/v1/2026.acl-long.226, [arXiv:2601.07372v2](https://arxiv.org/abs/2601.07372v2) (CC BY 4.0); image `figures/arch.png` from https://github.com/deepseek-ai/Engram @ `fb7f84a` | Apache-2.0 — [LICENSES/Apache-2.0-Engram.txt](LICENSES/Apache-2.0-Engram.txt) | Copyright (c) 2023 DeepSeek |
| 47–49 | F. Love, *NNTikZ* — https://github.com/fraserlove/nntikz @ `3dc29cf` | MIT — [LICENSES/MIT-nntikz.txt](LICENSES/MIT-nntikz.txt) | Copyright (c) 2024 Fraser Love |

The arXiv versions given (vN) were the newest on 2026-12-03, and each is licensed CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ ([LICENSES/CC-BY-4.0.txt](LICENSES/CC-BY-4.0.txt)).

Credit lines, copied exactly from the deck:

- SmoothQuant: `Adapted from G. Xiao et al., "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models," arXiv:2211.10438v7 (ICML 2023), https://arxiv.org/abs/2211.10438v7, © 2023 the author(s), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- GPTQ: `Adapted from E. Frantar et al., "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers," arXiv:2210.17323v2 (ICLR 2023), https://arxiv.org/abs/2210.17323v2, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- LLM.int8(): `Adapted from T. Dettmers et al., "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale," arXiv:2208.07339v2 (NeurIPS 2022), https://arxiv.org/abs/2208.07339v2, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- QLoRA: `Adapted from T. Dettmers et al., "QLoRA: Efficient Finetuning of Quantized LLMs," arXiv:2305.14314v1 (NeurIPS 2023), https://arxiv.org/abs/2305.14314v1, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- AWQ: `Adapted from J. Lin et al., "AWQ: Activation-aware Weight Quantization for On-Device LLM Compression and Acceleration," MLSys 2024; image source: https://github.com/mit-han-lab/llm-awq (figures/overview.png), Copyright (c) 2023 MIT HAN Lab, MIT License; modified.`
- AffineQuant: `Adapted from Y. Ma et al., "AffineQuant: Affine Transformation Quantization for Large Language Models," ICLR 2024; image from https://github.com/bytedance/AffineQuant (fig/overview.png), licensed under the Apache License 2.0; modified.`
- LLM-QAT: `Adapted from Z. Liu et al., "LLM-QAT: Data-Free Quantization Aware Training for Large Language Models," Findings of ACL 2024, pp. 467-484, https://doi.org/10.18653/v1/2024.findings-acl.26, © 2024 Association for Computational Linguistics, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- BitDistiller: `Adapted from D. Du et al., "BitDistiller: Unleashing the Potential of Sub-4-Bit LLMs via Self-Distillation," Proceedings of ACL 2024 (Long Papers), pp. 102-116, https://doi.org/10.18653/v1/2024.acl-long.7, © 2024 Association for Computational Linguistics, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- IntactKV: `Adapted from R. Liu et al., "IntactKV: Improving Large Language Model Quantization by Keeping Pivot Tokens Intact," Findings of ACL 2024, pp. 7716-7741, https://doi.org/10.18653/v1/2024.findings-acl.460, © 2024 Association for Computational Linguistics, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- QuIP#: `Adapted from A. Tseng et al., "QuIP#: Even Better LLM Quantization with Hadamard Incoherence and Lattice Codebooks," arXiv:2402.04396v2 (ICML 2024), https://arxiv.org/abs/2402.04396v2, © 2024 the author(s), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified (embedded third-party images removed).`
- QTIP: `Adapted from A. Tseng et al., "QTIP: Quantization with Trellises and Incoherence Processing," arXiv:2406.11235v4 (NeurIPS 2024), https://arxiv.org/abs/2406.11235v4, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- BiLLM: `Adapted from W. Huang et al., "BiLLM: Pushing the Limit of Post-Training Quantization for LLMs," ICML 2024; source file imgs/main_2.pdf from https://github.com/Aaronhuang-778/BiLLM, Copyright (c) 2024 Wei Huang, MIT License; modified.`
- SparseGPT: `Adapted from E. Frantar and D. Alistarh, "SparseGPT: Massive Language Models Can Be Accurately Pruned in One-Shot," arXiv:2301.00774v3 (ICML 2023), https://arxiv.org/abs/2301.00774v3, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- StreamingLLM: `Adapted from G. Xiao et al., "Efficient Streaming Language Models with Attention Sinks," arXiv:2309.17453v4 (ICLR 2024), https://arxiv.org/abs/2309.17453v4, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- Knowledge Neurons: `Adapted from D. Dai et al., "Knowledge Neurons in Pretrained Transformers," Proceedings of ACL 2022 (Long Papers), pp. 8493-8502, https://doi.org/10.18653/v1/2022.acl-long.581, © 2022 Association for Computational Linguistics, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- MagR: `Adapted from A. Zhang et al., "MagR: Weight Magnitude Reduction for Enhancing Post-Training Quantization," arXiv:2406.00800v2 (NeurIPS 2024), https://arxiv.org/abs/2406.00800v2, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- Quantizable Transformers: `Adapted from Y. Bondarenko, M. Nagel, and T. Blankevoort, "Quantizable Transformers: Removing Outliers by Helping Attention Heads Do Nothing," arXiv:2306.12929v2 (NeurIPS 2023), https://arxiv.org/abs/2306.12929v2, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- dl-visuals: `Image adapted from Daniel Voigt Godoy, Deep Learning Visuals (https://github.com/dvgodoy/dl-visuals), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.` For the two Transformer images (`aiayn_multihead`, `full_transformer`), also cite A. Vaswani et al., "Attention Is All You Need," NeurIPS 2017.
- QLLM: `Adapted from J. Liu et al., "QLLM: Accurate and Efficient Low-Bitwidth Quantization for Large Language Models," arXiv:2310.08041v3 (ICLR 2024), https://arxiv.org/abs/2310.08041v3, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- PV-Tuning: `Adapted from V. Malinovskii et al., "PV-Tuning: Beyond Straight-Through Estimation for Extreme LLM Compression," arXiv:2405.14852v2 (NeurIPS 2024), https://arxiv.org/abs/2405.14852v2, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); modified.`
- datablations: `Adapted from N. Muennighoff et al., "Scaling Data-Constrained Language Models," NeurIPS 2023; source files from https://github.com/huggingface/datablations, licensed under the Apache License 2.0; modified.`
- Engram: `Adapted from X. Cheng et al., "Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models," ACL 2026, https://doi.org/10.18653/v1/2026.acl-long.226 (arXiv:2601.07372), licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); draw.io source from https://github.com/deepseek-ai/Engram, Copyright (c) 2023 DeepSeek, Apache License 2.0; modified.`
- NNTikZ: `Adapted from F. Love, NNTikZ: TikZ Diagrams for Deep Learning and Neural Networks (2024), https://github.com/fraserlove/nntikz, Copyright (c) 2024 Fraser Love, MIT License; based on the Transformer diagram of A. Vaswani et al., "Attention Is All You Need," NeurIPS 2017; modified.`

Two notes on these sources:

- The datablations repository is licensed under Apache-2.0, but its README's wording about the figure files is ambiguous. Check it again before you reuse them.
- NNTikZ and dl-visuals redraw the Transformer diagram of Vaswani et al. (arXiv:1706.03762, which has only arXiv's default licence). Their authors chose to release their redrawings under open licences, so the residual risk is low. Still, cite Vaswani et al. as well.

### 1.5 The repository author's own material

The following were made for this repository and are licensed under CC BY 4.0 (see [LICENSE.md](LICENSE.md)):

- the cover and licence pages (pages 1–2);
- the survey summary (pages 7–9);
- the section 5 introduction and licence table (pages 10–11);
- the explanatory notes on each page;
- the page frames and the arrangement of the pages.

The survey names papers, tools and research groups as facts. It contains no third-party images.

## 2. `figure-sources/`

"Unmodified" means byte-identical to the upstream file at the commit given. This was checked with git blob hashes on 2026-12-03.

| Folder / files | Source | Licence and copyright | Changes |
|---|---|---|---|
| `AffineQuant/overview.png` | https://github.com/bytedance/AffineQuant `fig/overview.png` @ `0f3ba93` | Apache-2.0 | unmodified |
| `AWQ/overview.png` | https://github.com/mit-han-lab/llm-awq `figures/overview.png` @ `d6e797a` | MIT, Copyright (c) 2023 MIT HAN Lab | unmodified |
| `BiLLM/main_2.pdf`, `main_2.svg`, `main_2.vector.svg` | https://github.com/Aaronhuang-778/BiLLM `imgs/main_2.pdf` @ `dc137eb` | MIT, Copyright (c) 2024 Wei Huang | `.pdf` unmodified. `.svg` converted from the PDF. `.vector.svg` has the embedded bitmaps removed. |
| `BitDistiller/page3_fig2_overview*.{pdf,svg}` | ACL 2024, https://aclanthology.org/2024.acl-long.7/ , page 3 | CC BY 4.0, © 2024 Association for Computational Linguistics | Page 3 extracted from the paper PDF. `_fig` files are cropped to Fig. 2; the rest of the page stays in the file outside the visible area. `.svg` files are converted from the PDFs. `.vector.svg` has bitmaps removed. |
| `datablations/cartoon.pptx`, `epochs.drawio`, `strategies.drawio` | https://github.com/huggingface/datablations `plotstables/` and `plotstables/old_plots/epochs.drawio` @ `1370131` | Apache-2.0 | unmodified |
| `dl-visuals/Attention_aiayn_multihead.png`, `Attention_multihead_chunking.png`, `LayerNorm_layer_vs_batch_norm.png`, `Transformers_full_transformer.png`, `Transformers_norm_first.png` | https://github.com/dvgodoy/dl-visuals @ `95f792b`: `Attention/aiayn_multihead.png`, `Attention/multihead_chunking.png`, `LayerNorm/layer_vs_batch_norm.png`, `Transformers/full_transformer.png`, `Transformers/norm_first.png` | CC BY 4.0, Daniel Voigt Godoy | unmodified (renamed) |
| `Engram/arch.png`, `Engram/Engram.drawio` | https://github.com/deepseek-ai/Engram `figures/arch.png`, `drawio/Engram.drawio` @ `fb7f84a` | Apache-2.0, Copyright (c) 2023 DeepSeek | unmodified |
| `GPTQ/gptq-new-2.pdf`, `.svg` | arXiv source of [arXiv:2210.17323v2](https://arxiv.org/abs/2210.17323v2) | CC BY 4.0 | `.svg` converted from the PDF |
| `Icons/fluent_fire_color.svg`, `fluent_fire_flat.svg`, `fluent_robot_flat.svg`, `fluent_snowflake_color.svg`, `fluent_snowflake_flat.svg` | https://github.com/microsoft/fluentui-emoji `assets/<Name>/<Color or Flat>/` @ `1ffb34c` | MIT, Copyright (c) Microsoft Corporation — [LICENSES/MIT-fluentui-emoji.txt](LICENSES/MIT-fluentui-emoji.txt) | unmodified (renamed) |
| `Icons/twemoji_1f525_fire.svg`, `twemoji_2744_snowflake.svg` | https://github.com/jdecked/twemoji `assets/svg/1f525.svg`, `assets/svg/2744.svg` @ `b6b55fe` | Graphics: CC BY 4.0. © 2014–2021 Twitter, Inc. and other contributors; © 2022–present Jason Sofonia & Justine De Caires | unmodified (renamed) |
| `IntactKV/page4_fig3_method_fig.vector.svg` | Findings of ACL 2024, https://aclanthology.org/2024.findings-acl.460/ , page 4 | CC BY 4.0, © 2024 Association for Computational Linguistics | Page 4 cropped to Fig. 3(a) and converted to SVG. All bitmaps removed, including a flame icon of unknown origin. |
| `KnowledgeNeurons/page1_fig1*.{pdf,svg}`, `page2_fig2*.{pdf,svg}` | ACL 2022, https://aclanthology.org/2022.acl-long.581/ , pages 1–2 | CC BY 4.0, © 2022 Association for Computational Linguistics | As for BitDistiller |
| `LLM-QAT/page2_fig2_overview*.{pdf,svg}`, `page3_fig3_quantized_transformer*.{pdf,svg}` | Findings of ACL 2024, https://aclanthology.org/2024.findings-acl.26/ , pages 2–3 | CC BY 4.0, © 2024 Association for Computational Linguistics | As for BitDistiller |
| `LLM.int8/method2_horizontal.pdf`, `.svg` | arXiv source of [arXiv:2208.07339v2](https://arxiv.org/abs/2208.07339v2) | CC BY 4.0 | `.svg` converted |
| `MagR/magr.png` | arXiv source of [arXiv:2406.00800v2](https://arxiv.org/abs/2406.00800v2) | CC BY 4.0 | copied as is from the source package |
| `NN-Models-drawio/nn_components.xml`, `llama-decoder-block.drawio`, `grouped-query-attention.drawio` | https://github.com/HuanPP/NN-Models-drawio-library `nn_components.xml`, `exports/drawio/` @ `17ba3ee` | MIT, Copyright (c) 2026 HuanPP — [LICENSES/MIT-NN-Models-drawio-library.txt](LICENSES/MIT-NN-Models-drawio-library.txt) | unmodified. If you use a template named after a model as a whole, also cite that model's paper. |
| `NNTikZ/*.tex`, `*.pdf`, `*.svg` | https://github.com/fraserlove/nntikz `tikz/`, `pdf/` @ `3dc29cf` | MIT, Copyright (c) 2024 Fraser Love | `.tex` and `.pdf` unmodified; `.svg` converted from the PDFs |
| `PetarV-TikZ/self-attention.tex`, `gat_layer.tex`, `multilayer_perceptron.tex` | https://github.com/PetarV-/TikZ @ `86aee04` | MIT, Copyright (c) 2016 Petar Veličković — [LICENSES/MIT-PetarV-TikZ.txt](LICENSES/MIT-PetarV-TikZ.txt) | unmodified. The upstream per-figure READMEs say: `self-attention.tex`, the original version of the figure is by Andreea Deac; `gat_layer.tex`, the GAT layer of Veličković et al. (ICLR 2018); `multilayer_perceptron.tex`, which cites a Cambridge Coding Academy notebook. |
| `PV-Tuning/*.pdf`, `*.svg` | arXiv source of [arXiv:2405.14852v2](https://arxiv.org/abs/2405.14852v2) | CC BY 4.0 | `.svg` converted |
| `QLLM/act_min_max_dist.pdf`, `.svg` | arXiv source of [arXiv:2310.08041v3](https://arxiv.org/abs/2310.08041v3) | CC BY 4.0 | `.svg` converted |
| `QLoRA/qlora.pdf`, `.svg` | arXiv source of [arXiv:2305.14314v1](https://arxiv.org/abs/2305.14314v1) | CC BY 4.0 | `.svg` converted (the PDF wraps a bitmap) |
| `QTIP/qtip.pdf`, `bitshift_trellis.pdf`, `.svg` | arXiv source of [arXiv:2406.11235v4](https://arxiv.org/abs/2406.11235v4) | CC BY 4.0 | `.svg` converted |
| `QuantizableTransformers/03_hypothesis.png`, `04_gated_attention.png` | arXiv source of [arXiv:2306.12929v2](https://arxiv.org/abs/2306.12929v2) | CC BY 4.0 | copied as is from the source package |
| `QuIP-sharp/overview.vector.svg` | arXiv source of [arXiv:2402.04396v2](https://arxiv.org/abs/2402.04396v2) | CC BY 4.0, © 2024 the author(s) | Converted from the PDF. All embedded bitmaps removed, because they appear to be third-party images. |
| `SmoothQuant/intuition.pdf`, `transform.pdf`, `.svg` | arXiv source of [arXiv:2211.10438v7](https://arxiv.org/abs/2211.10438v7) | CC BY 4.0, © 2023 the author(s) | `.svg` converted |
| `SparseGPT/sparse-gpt_merged.pdf`, `different-row-hessians.pdf`, `.svg` | arXiv source of [arXiv:2301.00774v3](https://arxiv.org/abs/2301.00774v3) | CC BY 4.0 | `.svg` converted |
| `StreamingLLM/attention_weights.pdf`, `.svg`, `scheme.vector.svg` | arXiv source of [arXiv:2309.17453v4](https://arxiv.org/abs/2309.17453v4) | CC BY 4.0 | `.svg` converted. In `scheme.vector.svg`, the ✓/✗ bitmaps were removed. |

"arXiv source" means the files the authors uploaded with the paper. The CC BY 4.0 licence of the arXiv submission covers them. The figure files were taken from the newest version available on 2026-12-02/03 (the version linked). Use the credit line of the same source from §1.4.

### 2.1 Credit lines for material that is only in `figure-sources/`

- Twemoji (`Icons/twemoji_*.svg`): `Emoji graphics from Twemoji (https://github.com/jdecked/twemoji), © 2014–2021 Twitter, Inc. and other contributors, © 2022–present Jason Sofonia & Justine De Caires, licensed under CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).` Add "; modified" if you change the icon.
- Fluent Emoji (`Icons/fluent_*.svg`): `Icons from Microsoft Fluent Emoji (https://github.com/microsoft/fluentui-emoji), Copyright (c) Microsoft Corporation, MIT License.`
- PetarV-TikZ: `Adapted from TikZ source by Petar Veličković (https://github.com/PetarV-/TikZ), Copyright (c) 2016 Petar Veličković, MIT License; modified.` For `self-attention.tex`, also credit Andreea Deac as the author of the original version of the figure.
- NN-Models-drawio-library: `Adapted from NN-Models-drawio-library (https://github.com/HuanPP/NN-Models-drawio-library), Copyright (c) 2026 HuanPP, MIT License; modified.` If you use a template named after a model, also cite that model's paper.

## 3. Not included

These were left out on purpose, after the licence check of 2026-12-03:

- Brand logos and trademarked graphics. For example, the TensorFlow, Keras, Python, Colab, Julia, Jupyter, PyTorch, R and Rust logos from Bioicons.
- Material under non-commercial (NC) or no-derivatives (ND) licences, and the four Ferruz icons described in §1.3.
- Third-party images found inside source files:
  - photos in QuIP#'s overview figure;
  - a flame icon in IntactKV's figure;
  - ✓/✗ clip art in StreamingLLM's figure;
  - cartoon characters, face photos, test images and a reproduction of an NVIDIA illustration in the HandyFigure PowerPoint files;
  - robot cartoons and OpenAI logos in OPA-DPO's `draw_fig.pptx`.
- Figures whose copyright belongs to a publisher: GFPGAN and Real-ESRGAN (IEEE). OPA-DPO (CVPR 2025) was also left out, because the copyright status of its published version could not be confirmed.
- Whole template collections that are better taken from their upstream. See [docs/upstream-templates.md](docs/upstream-templates.md).
