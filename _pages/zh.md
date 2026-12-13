---
permalink: /zh/
lang: zh
title: "中文主页"
description: "李波，澳门大学计算机科学博士生、新加坡国立大学访问博士生，研究自我进化人工智能、模型编程与闭环科学发现，重要应用包括多模态虚拟细胞与干预设计。"
author_profile: true
---

<h1 class="screen-reader-text">李波 Bo Li — 通过模型编程与闭环发现实现自我进化人工智能</h1>
<span class='anchor' id='about-me'></span>
<div class="hero-block">
  <div class="hero-kicker">{% include icon.html name="code" %}<span>研究愿景</span><span class="hero-topics">模型编程 · 闭环科学发现 · AI for Biology</span></div>
  <div class="hero-title">自我进化人工智能</div>
  <div class="hero-subtitle">通过模型编程与闭环发现实现持续能力提升</div>
  <p class="hero-copy">我的研究关注 AI 如何将一次任务中的经验转化为能够长期保留、迁移和组合的模型能力。我探索可执行的模型编程方法，研究 AI 能否学会更有效地修改模型，并检验模型更新是否真正改善后续科学决策。多模态虚拟细胞是这一研究的重要应用与验证场景。</p>
  <div class="hero-affiliations">
    <span>{% include icon.html name="university" %}<a href="https://www.um.edu.mo/"><strong>澳门大学</strong></a>（导师 <a href="https://fic.um.edu.mo/zh-hant/people/bobzhang/">Bob Zhang</a>；联合导师 <a href="https://polytechnic.purdue.edu/profile/song1081">Qianqian Song</a>）</span>
    <span>{% include icon.html name="globe-asia" %}访问 <a href="https://www.nus.edu.sg/"><strong>新加坡国立大学</strong></a>（合作导师 <a href="https://www.comp.nus.edu.sg/cs/people/zhangy/">Yang Zhang</a>）</span>
  </div>
</div>

## {% include icon.html name="flask" class="h-icon" %}研究方向 {#research}

<p class="research-intro"><strong>AI 能否把一次任务中的经验转化为持久能力，并逐渐学会如何更有效地改进模型？</strong> 我的研究围绕模型编程、从模型编辑经验中学习，以及闭环科学发现展开。关键不只是单次任务性能，而是独立验证新能力能否迁移、已有能力能否保留，以及后续科学决策能否真正改善。</p>

<figure class="research-figure">
  <a href="{{ '/images/research_loop_v5.svg' | relative_url }}" title="查看完整研究框架图">
    <picture>
      <source media="(max-width: 42em)" srcset="{{ '/images/research_loop_v5_vertical.svg' | relative_url }}" width="760" height="1730" type="image/svg+xml">
      <img src="{{ '/images/research_loop_v5.svg' | relative_url }}" width="1440" height="650" loading="lazy" decoding="async"
           alt="MODEL、DISCOVER、EVOLVE 研究框架：当前模型具备表征、推理、预测与设计能力；根据目标和约束选择实验并产生新证据；模型编程修改权重、模块或计算路径；独立验证后的模型进入下一轮。虚线代表学习如何更有效地生成模型程序这一独立研究问题。多模态虚拟细胞是应用示例。">
    </picture>
  </a>
  <figcaption><strong>研究愿景：MODEL → DISCOVER → EVOLVE。</strong> 目标与约束决定下一步实验，新证据指导模型编程，只有通过独立验证的更新才能进入下一轮。图内虚线表示另一个独立问题：程序生成器能否从成功和失败的编辑中学习，变得更善于改进模型？</figcaption>
</figure>

<ol class="research-strands">
  <li class="strand stage-a">
    <div class="strand-label">{% include icon.html name="code" %}<span>目标一 · 模型编程</span></div>
    <div class="strand-body">
      <h3>可执行模型程序能否带来可迁移、可组合且可保留的新能力？</h3>
      <p>研究通过程序分析训练后模型，并修改权重、模块或计算路径。重点检验模型能否独立使用新技能、跨模型复用与组合技能，同时保留原有能力。权重空间编程是其中一条已经开展的具体路线。</p>
      <div class="research-work">
        <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a>
        <span>权重空间编程 · 已有研究</span>
      </div>
    </div>
  </li>
  <li class="strand stage-b">
    <div class="strand-label">{% include icon.html name="project-diagram" %}<span>目标二 · 学会改进模型</span><span class="research-focus">当前重点</span></div>
    <div class="strand-body">
      <h3>AI 能否变得更善于编辑模型，而不只是更善于解决任务？</h3>
      <p>明确区分目标模型的任务能力与程序生成器的编辑能力。在相同任务、数据、尝试次数与算力预算下，比较原始与经过学习的编辑器能否更可靠地改进新模型。递归自我改进是需要额外独立验证的后续假设。</p>
      <div class="research-work">
        <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a>
        <span>相关合作预印本</span>
      </div>
    </div>
  </li>
  <li class="strand stage-c">
    <div class="strand-label">{% include icon.html name="microscope" %}<span>目标三 · 闭环科学发现</span></div>
    <div class="strand-body">
      <h3>新获得的模型能力，能否改善下一轮真实科学实验的决策？</h3>
      <p>以多模态虚拟细胞为重点场景，在固定实验预算下比较检索相似实验、预测后排序和直接候选评分等策略。通过独立测量结果与前瞻性实验，检验经过验证的模型更新能否改善不同细胞情境下的干预选择。</p>
      <div class="research-work">
        <a href="https://boom5426.github.io/VCDesign-CED/">VCDesign</a>
        <a href="https://qsong-github.github.io/MVCBench/">MVCBench</a>
        <a href="https://phenoprofiler.org/">PhenoProfiler</a>
        <a href="https://boom5426.github.io/PertResolve/">PertResolve</a>
        <a href="https://boom5426.github.io/DrugDis/">DrugDis</a>
      </div>
    </div>
  </li>
</ol>

<div class="research-next" id="vision">
  <span class="research-next-label">如何判断研究真正成功？</span>
  <ul>
    <li><strong>迁移与保持：</strong> 新能力能用于未见过的组合任务及独立训练的模型，且不破坏已有技能。</li>
    <li><strong>编辑能力提升：</strong> 在证据和计算预算匹配时，学习后的程序生成器比固定生成器更可靠地改进新模型。</li>
    <li><strong>科学决策收益：</strong> 在相同实验预算下，更新后的模型选择的干预能带来更好的独立实测结果。</li>
  </ul>
</div>

<p class="research-foundations"><strong>既有研究基础。</strong><a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a> 提供可执行权重程序的初步技术证据；<a href="https://www.nature.com/articles/s41467-026-80303-3">MVCBench</a>、<a href="https://www.nature.com/articles/s41467-025-67479-w">PhenoProfiler</a> 和 <a href="https://www.nature.com/articles/s41467-025-63185-9">SpaIM</a> 构成多模态生物学建模的已发表研究基础；PertResolve、DrugDis 和 VCDesign 进一步探索测量可靠性、效应评估与目标导向干预设计。</p>

## {% include icon.html name="bullhorn" class="h-icon" %}近期动态 {#news}

{% include news.html lang="zh" %}

## {% include icon.html name="file-alt" class="h-icon" %}代表性论文 {#publications}

{% include publications.md lang="zh" %}

## {% include icon.html name="code" class="h-icon" %}软件与资源 {#software}

{% include software.md lang="zh" %}

## {% include icon.html name="graduation-cap" class="h-icon" %}教育经历 {#education}
- *2026.06 – 2027.06*：**新加坡国立大学**

  *- 访问博士生，合作导师：[Prof. Yang Zhang](https://www.comp.nus.edu.sg/cs/people/zhangy/)*

- *2024.08 – 至今（预计 2027.06 毕业）*：**澳门大学**

  *- 计算机科学博士（人工智能系），全额奖学金。导师：[Prof. Bob Zhang](https://fic.um.edu.mo/zh-hant/people/bobzhang/)；联合导师：[Prof. Qianqian Song](https://polytechnic.purdue.edu/profile/song1081)（普渡大学）*

- *2021.09 – 2024.07*：**北京工业大学**

  *- 电子信息硕士。导师：[Prof. Yong Zhang](https://znxy.bjut.edu.cn/info/1599/1256.htm)、[Prof. Baocai Yin](https://www.bjut.edu.cn/info/1059/1568.htm)*

- *2017.09 – 2021.07*：**北京信息科技大学**

  *- 机器人工程学士。导师：[Prof. Hongbo Huang](https://jsjxy.bistu.edu.cn/docs/2025-02/8d1313acd5814afd9f5d15f4b7b9403a.pdf)*

## {% include icon.html name="award" class="h-icon" %}荣誉奖励 {#honors}
- *2024*：澳门大学博士全额奖学金
- *2024.07*：北京工业大学 Top 100 毕业生（前 100 / 6331）
- *2024.07 & 2021.07*：北京市优秀毕业生
- *2023.10*：小米奖学金
- *2022.10*：国家奖学金（教育部）
- *2022、2023*：北京工业大学学业一等奖学金
- *2021*：北京信息科技大学科技创新奖学金一等奖

## {% include icon.html name="lightbulb" class="h-icon" %}专利 {#patents}
两项已授权中国发明专利的共同发明人，内容涉及细胞定位：[**CN115457547B**](https://patents.google.com/patent/CN115457547B/en)（2026）、[**CN115810046B**](https://patents.google.com/patent/CN115810046B/en)（2026）。

## {% include icon.html name="hands-helping" class="h-icon" %}学术服务 {#service}

**期刊审稿人**：*Science Advances*、**IEEE TPAMI**、IEEE TIP、IEEE TNNLS、Medical Image Analysis、Bioinformatics、Briefings in Bioinformatics、Pattern Recognition、BMC Biology、Engineering Applications of Artificial Intelligence、Expert Systems with Applications。

**合作单位**：普渡大学、康奈尔大学、佛罗里达大学、新加坡国立大学、中山大学、四川大学、北京工业大学、澳门理工大学。

<div class="logo-row">
  <img src="{{ '/images/Bistu-logo.png' | relative_url }}" alt="北京信息科技大学" width="121" height="120" loading="lazy" decoding="async">
  <img src="{{ '/images/Bjut-logo.png' | relative_url }}" alt="北京工业大学" width="132" height="120" loading="lazy" decoding="async">
  <img src="{{ '/images/UM_logo.png' | relative_url }}" alt="澳门大学" width="120" height="120" loading="lazy" decoding="async">
  <img src="{{ '/images/huaxi-logo.png' | relative_url }}" alt="四川大学华西医院" width="572" height="120" loading="lazy" decoding="async">
  <img src="{{ '/images/NUS_logo.jpg' | relative_url }}" alt="新加坡国立大学" width="241" height="120" loading="lazy" decoding="async">
</div>

<footer class="site-footer">
  <p>&copy; 2026 李波 Bo Li. 保留所有权利。</p>
  <p>
    模板改编自
    <a href="https://github.com/RayeRen/acad-homepage.github.io"
       target="_blank" rel="noopener">Yi Ren</a>。
  </p>
</footer>
