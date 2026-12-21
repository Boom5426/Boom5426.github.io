{% comment %}Selected publications, shared by the English and Chinese pages. Pass lang="zh" for Chinese labels.{% endcomment %}
{% if include.lang == "zh" %}<p class="pub-legend"><sup>†</sup> 共同第一作者 &nbsp;·&nbsp; <sup>&#42;</sup> 通讯作者</p>{% else %}<p class="pub-legend"><sup>†</sup> Equal contribution &nbsp;·&nbsp; <sup>&#42;</sup> Corresponding author</p>{% endif %}

<h3 class="pub-group">{% if include.lang == "zh" %}已发表与即将发表{% else %}Published &amp; in press{% endif %}</h3>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge stage-c">AI for Biology · Multimodal Benchmark</div><a class="paper-figure-link" href="{{ '/images/MVCBench.png' | relative_url }}" target="_blank" rel="noopener" title="View full-size figure"><picture><source srcset="{{ '/images/MVCBench.webp' | relative_url }}" type="image/webp"><img src="{{ '/images/MVCBench.png' | relative_url }}" alt="MVCBench: benchmarking drug-molecular and gene representations for drug-induced virtual cell phenotypes" width="800" height="741" loading="lazy" decoding="async"></picture></a></div></div>
<div class='paper-box-text' markdown="1">

[MVCBench: a multimodal benchmark for drug-induced virtual cell phenotypes](https://www.nature.com/articles/s41467-026-80303-3)

**Bo Li**<sup>†</sup>, Qing Wang<sup>†</sup>, Shihang Wang<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Yuzhong Peng, Pinxian Zeng, Chengliang Liu, Ziyang Tang, Xiaojun Yao, Chuxia Deng, Qianqian Song<sup>&#42;</sup>

<span class="venue venue-published">Nature Communications</span> (2026) &nbsp;·&nbsp; [Project](https://qsong-github.github.io/MVCBench/) &nbsp;·&nbsp; [Paper](https://www.nature.com/articles/s41467-026-80303-3) &nbsp;·&nbsp; [Code](https://github.com/QSong-github/MVCBench) &nbsp;·&nbsp; [Data](https://huggingface.co/datasets/Boom5426/MVCBench) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="mvcbench">BibTeX</button>

{% if include.lang == "zh" %}**简介**：检验基于图像和基于表达的模型，能否在新化合物、新细胞系和新数据集上预测药物对细胞的作用。{% else %}**TL;DR**: Tests whether image- and expression-based models predict drug effects on new compounds, cell lines and datasets.{% endif %}

</div></div>

<div class='paper-box' id='phenoprofiler'><div class='paper-box-image'><div><div class="badge stage-c">AI for Biology · Image-based Profiling</div><a class="paper-figure-link" href="{{ '/images/PhenoProfiler.png' | relative_url }}" target="_blank" rel="noopener" title="View full-size figure"><picture><source srcset="{{ '/images/PhenoProfiler.webp' | relative_url }}" type="image/webp"><img src="{{ '/images/PhenoProfiler.png' | relative_url }}" alt="PhenoProfiler: end-to-end phenotypic profiling of high-content cell images" width="800" height="372" loading="lazy" decoding="async"></picture></a></div></div>
<div class='paper-box-text' markdown="1">

[PhenoProfiler: Advancing phenotypic learning for image-based drug discovery](https://www.nature.com/articles/s41467-025-67479-w)

**Bo Li**, Bob Zhang<sup>&#42;</sup>, Chengyang Zhang, Minghao Zhou, Weiliang Huang, Shihang Wang, Qing Wang, Mengran Li, Yong Zhang, Qianqian Song<sup>&#42;</sup>

<span class="venue venue-published">Nature Communications</span> **17**, 793 (2026) &nbsp;·&nbsp; [Paper](https://www.nature.com/articles/s41467-025-67479-w) &nbsp;·&nbsp; [Webserver](https://phenoprofiler.org/) &nbsp;·&nbsp; [Code](https://github.com/QSong-github/PhenoProfiler) &nbsp;·&nbsp; [arXiv](https://arxiv.org/abs/2502.19568) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="phenoprofiler">BibTeX</button>

{% if include.lang == "zh" %}**简介**：直接从完整显微图像学习药物响应特征，无需多步骤图像分析流程。{% else %}**TL;DR**: Learns drug-response signatures directly from whole microscopy images, without multi-step analysis pipelines.{% endif %}

</div></div>

<div class='paper-box' id='spaim'><div class='paper-box-image'><div><div class="badge stage-c">AI for Biology · Spatial Omics</div><a class="paper-figure-link" href="{{ '/images/SpaIM.png' | relative_url }}" target="_blank" rel="noopener" title="View full-size figure"><picture><source srcset="{{ '/images/SpaIM.webp' | relative_url }}" type="image/webp"><img src="{{ '/images/SpaIM.png' | relative_url }}" alt="SpaIM: style-transfer imputation for single-cell spatial transcriptomics" width="800" height="680" loading="lazy" decoding="async"></picture></a></div></div>
<div class='paper-box-text' markdown="1">

[SpaIM: Single-cell spatial transcriptomics imputation via style transfer](https://www.nature.com/articles/s41467-025-63185-9)

**Bo Li**<sup>†</sup>, Ziyang Tang<sup>†</sup>, Aishwarya Budhkar, Xiang Liu, Tonglin Zhang, Baijian Yang<sup>&#42;</sup>, Jing Su<sup>&#42;</sup>, Qianqian Song<sup>&#42;</sup>

<span class="venue venue-published">Nature Communications</span> **16**, 7861 (2025) &nbsp;·&nbsp; [Paper](https://www.nature.com/articles/s41467-025-63185-9) &nbsp;·&nbsp; [Code](https://github.com/QSong-github/SpaIM) &nbsp;·&nbsp; [Data](https://zenodo.org/records/14741028) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="spaim">BibTeX</button>

{% if include.lang == "zh" %}**简介**：借助单细胞参考数据，补全空间转录组中未测量的基因。{% else %}**TL;DR**: Fills in unmeasured genes in spatial transcriptomics by transferring information from single-cell reference data.{% endif %}

</div></div>

<h3 class="pub-group">{% if include.lang == "zh" %}当前稿件与预印本{% else %}Current manuscripts &amp; preprints{% endif %}</h3>

<div class='paper-box' id='weightcode'><div class='paper-box-image'><div><div class="badge stage-a">Model Programming · Weight-Space Programming</div><a class="paper-figure-link" href="https://github.com/Gen-Verse/WeightCode/blob/main/assets/fig1.png" target="_blank" rel="noopener" title="WeightCode overview figure"><img src="https://raw.githubusercontent.com/Gen-Verse/WeightCode/main/assets/fig1.png" alt="WeightCode: executable weight-space programs install new capabilities into trained networks, rerun on other networks and support successive updates" loading="lazy" decoding="async" width="1241" height="676"></a></div></div>
<div class='paper-box-text' markdown="1">

[WeightCode: Installing new capabilities into neural networks via weight-space programming](https://arxiv.org/abs/2611.25476)

**Bo Li**<sup>†</sup>, Taoyong Cui<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Mengran Li, Chengyang Zhang, Yang Zhang, Pheng Ann Heng, Wanli Ouyang, Zhenfei Yin<sup>&#42;</sup>, Yingcheng Wu<sup>&#42;</sup>, Ling Yang<sup>&#42;</sup>

<span class="venue venue-preprint">arXiv</span> 2611.25476 (2026) &nbsp;·&nbsp; [Paper](https://arxiv.org/abs/2611.25476) &nbsp;·&nbsp; [Code](https://github.com/Gen-Verse/WeightCode) &nbsp;·&nbsp; [Data](https://huggingface.co/datasets/Boom5426/WeightCode) &nbsp;·&nbsp; [{% if include.lang == "zh" %}中文解读{% else %}Chinese overview{% endif %}](https://mp.weixin.qq.com/s/cfS8qTvAdV7k3qzXSdCqFA) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="weightcode">BibTeX</button>

{% if include.lang == "zh" %}**简介**：语言模型编写代码，直接编辑已训练网络以加入新技能，无需梯度训练（组合泛化基准由 0% 提升至 99.8%）；同一段代码可迁移到独立训练的其他网络，保留 83–110% 的增益。{% else %}**TL;DR**: A language model writes code that edits a trained network to add a skill without gradient training (0→99.8% on a compositional benchmark); the code transfers to independently trained networks, keeping 83–110% of the gain.{% endif %}

</div></div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge stage-c">AI for Biology · Intervention Design</div><a class="paper-figure-link" href="https://boom5426.github.io/VCDesign-CED/assets/vcdesign_overview.png" target="_blank" rel="noopener" title="View full-size figure"><img src="{{ '/images/publications/vcdesign.webp' | relative_url }}" alt="VCDesign: finite-budget intervention design for virtual cells" loading="lazy" decoding="async" width="800" height="498"></a></div></div>
<div class='paper-box-text' markdown="1">

[VCDesign: Finite-budget intervention design for virtual cells](https://boom5426.github.io/VCDesign-CED/)

**Bo Li**<sup>†</sup>, Lin Wang<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Mengran Li, Zhenchao Tang, Chengyang Zhang, Minghao Sun, Chengliang Liu, Zhiyuan Liu, Yang Zhang<sup>&#42;</sup>

<span class="venue venue-manuscript">Manuscript</span> 2026 &nbsp;·&nbsp; [Project](https://boom5426.github.io/VCDesign-CED/) &nbsp;·&nbsp; [Manuscript](https://github.com/Boom5426/VCDesign-CED/blob/main/paper/VCDesign.pdf) &nbsp;·&nbsp; [Code](https://github.com/Boom5426/VCDesign-CED) &nbsp;·&nbsp; [Data](https://huggingface.co/datasets/Boom5426/VCDesign) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="vcdesign">BibTeX</button>

{% if include.lang == "zh" %}**简介**：在固定预算下选择要测试的干预，使细胞向目标状态转变；用独立测得的实验结果评估这些选择，包括从未测量过的候选。{% else %}**TL;DR**: Chooses which interventions to test, under a fixed budget, to move cells toward a target state; choices are scored against independently measured outcomes, including for never-measured candidates.{% endif %}

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge stage-c">AI for Biology · Measurement Resolution</div><a class="paper-figure-link" href="https://boom5426.github.io/PertResolve/assets/fig1_overview.png" target="_blank" rel="noopener" title="View full-size figure"><img src="{{ '/images/publications/pertresolve.webp' | relative_url }}" alt="PertResolve: measurement resolution for fine-grained perturbation prediction" loading="lazy" decoding="async" width="800" height="710"></a></div></div>
<div class='paper-box-text' markdown="1">

[Measurement resolution constrains fine-grained perturbation prediction](https://boom5426.github.io/PertResolve/)

**Bo Li**<sup>†</sup>, Chengyang Zhang<sup>†</sup>, Mengran Li<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Lin Wang, Zhenchao Tang, Jun Liu, Chengliang Liu, Chen Wei, Yuhao Yi<sup>&#42;</sup>, Jiancheng Lv, Yang Zhang<sup>&#42;</sup>

<span class="venue venue-manuscript">Manuscript</span> 2026 &nbsp;·&nbsp; [Project](https://boom5426.github.io/PertResolve/) &nbsp;·&nbsp; [Manuscript](https://github.com/Boom5426/PertResolve/blob/main/manuscript/PertResolve_manuscript.pdf) &nbsp;·&nbsp; [Code](https://github.com/Boom5426/PertResolve) &nbsp;·&nbsp; [Data](https://huggingface.co/datasets/Boom5426/PertResolve_Bench) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="pertresolve">BibTeX</button>

{% if include.lang == "zh" %}**简介**：表明许多细粒度的扰动差异低于实验能够可重复测量的水平，从而区分模型误差与测量局限。{% else %}**TL;DR**: Shows that many fine-grained perturbation differences are below what experiments can reproducibly measure, separating model errors from measurement limits.{% endif %}

</div></div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge stage-c">AI for Biology · Drug-response Evaluation</div><a class="paper-figure-link" href="https://boom5426.github.io/DrugDis/assets/fig1_overview.png" target="_blank" rel="noopener" title="View full-size figure"><img src="{{ '/images/publications/drugdis.webp' | relative_url }}" alt="DrugDis: disentangling general and context-specific effects in drug-response prediction" loading="lazy" decoding="async" width="800" height="516"></a></div></div>
<div class='paper-box-text' markdown="1">

[DrugDis: Disentangling general and context-specific effects in drug-response prediction](https://boom5426.github.io/DrugDis/)

**Bo Li**<sup>†</sup>, Chengliang Liu<sup>†</sup>, Yuzhong Peng<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Qing Wang, Pinxian Zeng, Mengran Li, Shenghui Huang, Chuxia Deng<sup>&#42;</sup>, Yang Zhang<sup>&#42;</sup>

<span class="venue venue-manuscript">Under review</span> 2026 &nbsp;·&nbsp; [Project](https://boom5426.github.io/DrugDis/) &nbsp;·&nbsp; [Manuscript](https://github.com/Boom5426/DrugDis/blob/main/manuscript/DrugDis_manuscript.pdf) &nbsp;·&nbsp; [Supplement](https://github.com/Boom5426/DrugDis/blob/main/manuscript/DrugDis_SI.pdf) &nbsp;·&nbsp; [Code](https://github.com/Boom5426/DrugDis) &nbsp;·&nbsp; [Data](https://huggingface.co/datasets/Boom5426/DrugDis) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="drugdis">BibTeX</button>

{% if include.lang == "zh" %}**简介**：整体准确率很高的药物响应预测，仍可能无法预测药物效应如何随细胞系变化。{% else %}**TL;DR**: High overall drug-response accuracy can hide poor prediction of how a drug's effect depends on the cell line.{% endif %}

</div></div>

<div class="pub-additional">{% if include.lang == "zh" %}<strong>其他合作工作：</strong> <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a>（合作作者，arXiv 预印本）；<a href="https://arxiv.org/abs/2605.07335">CellScientist</a>（共同第一作者，arXiv 预印本）；<a href="https://github.com/Boom5426/PopRetrieve">PopRetrieve</a>（共同通讯作者，稿件）；以及 <a href="https://www.biorxiv.org/content/10.64898/2026.09.22.753654v2">MorphoSuff</a>（共同第一作者，bioRxiv 预印本）。{% else %}<strong>Other collaborative work:</strong> <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a> (co-author, arXiv preprint); <a href="https://arxiv.org/abs/2605.07335">CellScientist</a> (co-first author, arXiv preprint); <a href="https://github.com/Boom5426/PopRetrieve">PopRetrieve</a> (co-corresponding author, manuscript); and <a href="https://www.biorxiv.org/content/10.64898/2026.09.22.753654v2">MorphoSuff</a> (co-first author, bioRxiv preprint).{% endif %}</div>

<div class="pub-record">{% if include.lang == "zh" %}完整论文列表见 {% else %}Full publication record on {% endif %}<a href="https://scholar.google.com/citations?hl=en&user=y1myk_IAAAAJ&view_op=list_works&sortby=pubdate"><strong>Google Scholar ↗</strong></a></div>

<script type="application/json" id="bibtex-data">{{ site.data.bibtex | jsonify }}</script>
