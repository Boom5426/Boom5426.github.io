{% assign zh = false %}{% if include.lang == "zh" %}{% assign zh = true %}{% endif %}
{% assign fig_lang = include.lang | default: "en" %}
{% assign fig_base = "/images/cv-research-" | append: fig_lang %}
<figure class="research-figure">
  <a class="framework-link" href="{{ fig_base | append: '-2400.webp' | relative_url }}" target="_blank" rel="noopener">
    <img width="1200" height="405" src="{{ fig_base | append: '-1200.webp' | relative_url }}"
         srcset="{{ fig_base | append: '-1200.webp' | relative_url }} 1200w, {{ fig_base | append: '-2400.webp' | relative_url }} 2400w"
         sizes="(min-width: 75em) 985px, (min-width: 64em) 76vw, 100vw"
         alt="{% if zh %}研究框架图。多模态虚拟细胞预测干预效果，在有限预算下选择实验，再用实验反馈更新模型权重，验证能力迁移与保留后进入下一轮。{% else %}Research framework. Multimodal virtual cells predict responses, guiding experiment selection under a budget. Feedback informs weight edits, with tests of transfer and retention before the next round.{% endif %}">
    <span>{% if zh %}放大查看{% else %}Enlarge{% endif %} ↗</span>
  </a>
</figure>

<div class="research-list" id="publications">
  <section class="study" id="mvcbench">
    <div class="study-name"><a href="https://www.nature.com/articles/s41467-026-80303-3">MVCBench</a><span>Nature Communications · 2026</span></div>
    <div>
      {% if zh %}
      <h3>换一个数据集，细胞响应预测还可靠吗？</h3>
      <p>我们用 108 万对转录组和形态学数据评测了 24 种编码器。以 ECFP4 为例，从同域测试转到跨数据集测试，关键基因响应的预测与实测相关性从 <strong>0.54 降至 0.08</strong>。</p>
      {% else %}
      <h3>How well do cell response predictions transfer across datasets?</h3>
      <p>We evaluated 24 encoders on 1.08 million paired gene expression and morphology profiles. For ECFP4, the correlation between predicted and measured gene responses fell <strong>from 0.54 to 0.08</strong> when we tested on another dataset.</p>
      {% endif %}
      <div class="study-links"><a href="https://qsong-github.github.io/MVCBench/">{% if zh %}项目{% else %}Project{% endif %} ↗</a> <span>{% if zh %}相关工作{% else %}Related{% endif %}</span> <a id="phenoprofiler" href="https://www.nature.com/articles/s41467-025-67479-w">PhenoProfiler</a> · <a id="spaim" href="https://www.nature.com/articles/s41467-025-63185-9">SpaIM</a> · <a href="https://doi.org/10.1093/bib/bbae500">HGGEP</a></div>
    </div>
  </section>
  <section class="study" id="vcdesign">
    <div class="study-name"><a href="https://boom5426.github.io/VCDesign-CED/">VCDesign</a><span>{% if zh %}在审{% else %}Under review{% endif %} · 2026</span></div>
    <div>
      {% if zh %}
      <h3>预算只够做 20 次实验，先选哪些干预？</h3>
      <p>我们用独立留出的实验结果检验模型的选择。在 K562 细胞数据中，模型优先推荐的 20 个候选里，<strong>7 个</strong>的效果排在前 5%，随机选择平均命中 1 个。</p>
      {% else %}
      <h3>With a budget of 20 experiments, which interventions should we try first?</h3>
      <p>We scored the choices against held-out measurements in K562 cells. <strong>Seven of the first 20</strong> recommendations ranked in the top 5% by measured effect, compared with one expected by chance.</p>
      {% endif %}
      <div class="study-links"><a href="https://github.com/Boom5426/VCDesign-CED">{% if zh %}代码{% else %}Code{% endif %} ↗</a> <span>{% if zh %}相关在审工作{% else %}Also under review{% endif %}</span> <a href="https://boom5426.github.io/PertResolve/">PertResolve</a> · <a href="https://boom5426.github.io/DrugDis/">DrugDis</a></div>
    </div>
  </section>
  <section class="study" id="weightcode">
    <div class="study-name"><a href="https://arxiv.org/abs/2611.25476">WeightCode</a><span>{% if zh %}arXiv 预印本{% else %}arXiv preprint{% endif %} · 2026</span></div>
    <div>
      {% if zh %}
      <h3>不重新训练，能让模型学会新技能吗？</h3>
      <p>我们让语言模型编写程序，直接修改网络权重。在 SCAN 组合泛化任务中，程序只改了 257 个权重，新组合指令的准确率就从 <strong>0% 提升到 99.8%</strong>，原有指令的准确率保持不变。</p>
      {% else %}
      <h3>Can a trained model learn a new skill without retraining?</h3>
      <p>A language model wrote a program that changed just 257 weights. On the SCAN benchmark, accuracy on new command combinations rose <strong>from 0% to 99.8%</strong> with no loss on previously learned commands.</p>
      {% endif %}
      <div class="study-links"><a href="https://github.com/Gen-Verse/WeightCode">{% if zh %}代码{% else %}Code{% endif %} ↗</a> <span>{% if zh %}合作延伸{% else %}Collaborations{% endif %}</span> <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a> {% if zh %}（二作）{% else %}(2nd author){% endif %} · <a href="https://github.com/limengran98/HypoLoop">HypoLoop</a> {% if zh %}（三作）{% else %}(3rd author){% endif %}</div>
    </div>
  </section>
</div>

<p class="next-step">{% if zh %}在 WeightLoop 和 HypoLoop 中，我参与设计了利用实验反馈更新权重的方法和决策评估指标。现有结果来自公开实测数据的离线回放。下一步，我计划开发开源模型编辑器，将方法扩展到更大的科学基础模型，并通过前瞻性湿实验检验模型的推荐。{% else %}In WeightLoop and HypoLoop, I helped design how models update their weights from feedback and how we evaluate their decisions. So far, we have replayed existing measurements offline. I plan to build open-source editors for larger scientific models and test their recommendations in prospective lab experiments.{% endif %}</p>

<details class="reference-list" markdown="1">
<summary>{% if zh %}展开论文列表与 BibTeX（含 PR、EAAI）{% else %}Publication list &amp; BibTeX (including PR and EAAI){% endif %}</summary>

{% if zh %}<p class="pub-legend"><sup>†</sup> 共同第一作者 · <sup>&#42;</sup> 通讯作者</p>{% else %}<p class="pub-legend"><sup>†</sup> Equal contribution · <sup>&#42;</sup> Corresponding author</p>{% endif %}

<div class="paper-box-text citation" markdown="1">

[MVCBench: a multimodal benchmark for drug-induced virtual cell phenotypes](https://www.nature.com/articles/s41467-026-80303-3)

**Bo Li**<sup>†</sup>, Qing Wang<sup>†</sup>, Shihang Wang<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Yuzhong Peng, Pinxian Zeng, Chengliang Liu, Ziyang Tang, Xiaojun Yao, Chuxia Deng, Qianqian Song<sup>&#42;</sup>

<span class="venue venue-published">Nature Communications</span> (2026) &nbsp;·&nbsp; [{% if zh %}项目{% else %}Project{% endif %}](https://qsong-github.github.io/MVCBench/) &nbsp;·&nbsp; [{% if zh %}论文{% else %}Paper{% endif %}](https://www.nature.com/articles/s41467-026-80303-3) &nbsp;·&nbsp; [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/QSong-github/MVCBench) &nbsp;·&nbsp; [{% if zh %}数据{% else %}Data{% endif %}](https://huggingface.co/datasets/Boom5426/MVCBench) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="mvcbench">BibTeX</button>

</div>

<div class="paper-box-text citation" markdown="1">

[PhenoProfiler: Advancing phenotypic learning for image-based drug discovery](https://www.nature.com/articles/s41467-025-67479-w)

**Bo Li**, Bob Zhang<sup>&#42;</sup>, Chengyang Zhang, Minghao Zhou, Weiliang Huang, Shihang Wang, Qing Wang, Mengran Li, Yong Zhang, Qianqian Song<sup>&#42;</sup>

<span class="venue venue-published">Nature Communications</span> **17**, 793 (2026) &nbsp;·&nbsp; [{% if zh %}论文{% else %}Paper{% endif %}](https://www.nature.com/articles/s41467-025-67479-w) &nbsp;·&nbsp; [{% if zh %}在线工具{% else %}Webserver{% endif %}](https://phenoprofiler.org/) &nbsp;·&nbsp; [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/QSong-github/PhenoProfiler) &nbsp;·&nbsp; [arXiv](https://arxiv.org/abs/2502.19568) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="phenoprofiler">BibTeX</button>

</div>

<div class="paper-box-text citation" markdown="1">

[SpaIM: Single-cell spatial transcriptomics imputation via style transfer](https://www.nature.com/articles/s41467-025-63185-9)

**Bo Li**<sup>†</sup>, Ziyang Tang<sup>†</sup>, Aishwarya Budhkar, Xiang Liu, Tonglin Zhang, Baijian Yang<sup>&#42;</sup>, Jing Su<sup>&#42;</sup>, Qianqian Song<sup>&#42;</sup>

<span class="venue venue-published">Nature Communications</span> **16**, 7861 (2025) &nbsp;·&nbsp; [{% if zh %}论文{% else %}Paper{% endif %}](https://www.nature.com/articles/s41467-025-63185-9) &nbsp;·&nbsp; [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/QSong-github/SpaIM) &nbsp;·&nbsp; [{% if zh %}数据{% else %}Data{% endif %}](https://zenodo.org/records/14741028) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="spaim">BibTeX</button>

</div>

<div class="paper-box-text citation" markdown="1">

[HGGEP: Gene expression prediction from histology images via hypergraph neural networks](https://doi.org/10.1093/bib/bbae500)

**Bo Li**, Yong Zhang<sup>&#42;</sup>, Qing Wang, Chengyang Zhang, Mengran Li, Guangyu Wang, Qianqian Song<sup>&#42;</sup>

<span class="venue venue-published">Briefings in Bioinformatics</span> 25(6), bbae500 (2024) · <button type="button" class="bibtex-btn" data-key="hggep">BibTeX</button>

</div>

<div class="paper-box-text citation" markdown="1">

[VCDesign: Finite-budget intervention design for virtual cells](https://boom5426.github.io/VCDesign-CED/)

**Bo Li**<sup>†</sup>, Lin Wang<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Mengran Li, Zhenchao Tang, Chengyang Zhang, Minghao Sun, Chengliang Liu, Zhiyuan Liu, Yang Zhang<sup>&#42;</sup>

<span class="venue venue-manuscript">{% if zh %}在审{% else %}Under review{% endif %}</span> 2026 &nbsp;·&nbsp; [{% if zh %}项目{% else %}Project{% endif %}](https://boom5426.github.io/VCDesign-CED/) &nbsp;·&nbsp; [{% if zh %}文稿{% else %}Manuscript{% endif %}](https://github.com/Boom5426/VCDesign-CED/blob/main/paper/VCDesign.pdf) &nbsp;·&nbsp; [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/Boom5426/VCDesign-CED) &nbsp;·&nbsp; [{% if zh %}数据{% else %}Data{% endif %}](https://huggingface.co/datasets/Boom5426/VCDesign) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="vcdesign">BibTeX</button>

</div>

<div class="paper-box-text citation" markdown="1">

[Measurement resolution constrains fine-grained perturbation prediction](https://boom5426.github.io/PertResolve/)

**Bo Li**<sup>†</sup>, Chengyang Zhang<sup>†</sup>, Mengran Li<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Lin Wang, Zhenchao Tang, Jun Liu, Chengliang Liu, Chen Wei, Yuhao Yi<sup>&#42;</sup>, Jiancheng Lv, Yang Zhang<sup>&#42;</sup>

<span class="venue venue-manuscript">{% if zh %}在审{% else %}Under review{% endif %}</span> 2026 &nbsp;·&nbsp; [{% if zh %}项目{% else %}Project{% endif %}](https://boom5426.github.io/PertResolve/) &nbsp;·&nbsp; [{% if zh %}文稿{% else %}Manuscript{% endif %}](https://github.com/Boom5426/PertResolve/blob/main/manuscript/PertResolve_manuscript.pdf) &nbsp;·&nbsp; [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/Boom5426/PertResolve) &nbsp;·&nbsp; [{% if zh %}数据{% else %}Data{% endif %}](https://huggingface.co/datasets/Boom5426/PertResolve_Bench) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="pertresolve">BibTeX</button>

</div>

<div class="paper-box-text citation" markdown="1">

[DrugDis: Disentangling general and context-specific effects in drug-response prediction](https://boom5426.github.io/DrugDis/)

**Bo Li**<sup>†</sup>, Chengliang Liu<sup>†</sup>, Yuzhong Peng<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Qing Wang, Pinxian Zeng, Mengran Li, Shenghui Huang, Chuxia Deng<sup>&#42;</sup>, Yang Zhang<sup>&#42;</sup>

<span class="venue venue-manuscript">{% if zh %}在审{% else %}Under review{% endif %}</span> 2026 &nbsp;·&nbsp; [{% if zh %}项目{% else %}Project{% endif %}](https://boom5426.github.io/DrugDis/) &nbsp;·&nbsp; [{% if zh %}文稿{% else %}Manuscript{% endif %}](https://github.com/Boom5426/DrugDis/blob/main/manuscript/DrugDis_manuscript.pdf) &nbsp;·&nbsp; [{% if zh %}补充材料{% else %}Supplement{% endif %}](https://github.com/Boom5426/DrugDis/blob/main/manuscript/DrugDis_SI.pdf) &nbsp;·&nbsp; [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/Boom5426/DrugDis) &nbsp;·&nbsp; [{% if zh %}数据{% else %}Data{% endif %}](https://huggingface.co/datasets/Boom5426/DrugDis) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="drugdis">BibTeX</button>

</div>

<div class="paper-box-text citation" markdown="1">

[WeightCode: Installing new capabilities into neural networks via weight-space programming](https://arxiv.org/abs/2611.25476)

**Bo Li**<sup>†</sup>, Taoyong Cui<sup>†</sup>, Bob Zhang<sup>&#42;</sup>, Mengran Li, Chengyang Zhang, Yang Zhang, Pheng Ann Heng, Wanli Ouyang, Zhenfei Yin<sup>&#42;</sup>, Yingcheng Wu<sup>&#42;</sup>, Ling Yang<sup>&#42;</sup>

<span class="venue venue-preprint">arXiv</span> 2611.25476 (2026) &nbsp;·&nbsp; [{% if zh %}论文{% else %}Paper{% endif %}](https://arxiv.org/abs/2611.25476) &nbsp;·&nbsp; [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/Gen-Verse/WeightCode) &nbsp;·&nbsp; [{% if zh %}数据{% else %}Data{% endif %}](https://huggingface.co/datasets/Boom5426/WeightCode) &nbsp;·&nbsp; [{% if include.lang == "zh" %}中文解读{% else %}Chinese overview{% endif %}](https://mp.weixin.qq.com/s/cfS8qTvAdV7k3qzXSdCqFA) &nbsp;·&nbsp; <button type="button" class="bibtex-btn" data-key="weightcode">BibTeX</button>

</div>

<h3 class="earlier-pubs">{% if zh %}早期工作 · 细胞定位{% else %}Earlier work on cell localization{% endif %}</h3>

<div class="paper-box-text citation" id="mhfan" markdown="1">

[Multi-scale hypergraph-based feature alignment network for cell localization (MHFAN)](https://doi.org/10.1016/j.patcog.2024.110260)

**Bo Li**, Yong Zhang, Chengyang Zhang, Xinglin Piao, Yongli Hu, Baocai Yin

<span class="venue venue-published">Pattern Recognition</span> 149, 110260 (2024) · [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/Boom5426/MHFAN) · <button type="button" class="bibtex-btn" data-key="mhfan">BibTeX</button>

</div>

<div class="paper-box-text citation" id="edtm" markdown="1">

[Exponential distance transform maps for cell localization (EDTM)](https://doi.org/10.1016/j.engappai.2024.107948)

**Bo Li**, Jie Chen, Hang Yi, Min Feng, Yongquan Yang, Qikui Zhu, Hong Bu

<span class="venue venue-published">Engineering Applications of Artificial Intelligence</span> 132, 107948 (2024) · [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/Boom5426/MHFAN) · <button type="button" class="bibtex-btn" data-key="edtm">BibTeX</button>

</div>

<div class="paper-box-text citation" id="liteunet" markdown="1">

[Lite-UNet: A lightweight and efficient network for cell localization](https://doi.org/10.1016/j.engappai.2023.107634)

**Bo Li**, Yong Zhang, Yunhan Ren, Chengyang Zhang, Baocai Yin

<span class="venue venue-published">Engineering Applications of Artificial Intelligence</span> 129, 107634 (2024) · [{% if zh %}代码{% else %}Code{% endif %}](https://github.com/Boom5426/Lite-UNet) · <button type="button" class="bibtex-btn" data-key="liteunet">BibTeX</button>

</div>

<div class="pub-additional">{% if zh %}其他合作工作包括 <a href="https://github.com/Boom5426/PopRetrieve">PopRetrieve</a>（共同通讯，在审）、<a href="https://www.biorxiv.org/content/10.64898/2026.09.22.753654v2">MorphoSuff</a> 和 <a href="https://arxiv.org/abs/2605.07335">CellScientist</a>（共同一作，预印本）。{% else %}Other collaborations include <a href="https://github.com/Boom5426/PopRetrieve">PopRetrieve</a> (co-corresponding author, under review), <a href="https://www.biorxiv.org/content/10.64898/2026.09.22.753654v2">MorphoSuff</a> and <a href="https://arxiv.org/abs/2605.07335">CellScientist</a> (co-first author, preprints).{% endif %}</div>

</details>

<div class="pub-record"><a href="{{ site.author.googlescholar }}">{% if zh %}在 Google Scholar 查看完整论文列表{% else %}All publications on Google Scholar{% endif %} ↗</a></div>

<script type="application/json" id="bibtex-data">{{ site.data.bibtex | jsonify }}</script>
