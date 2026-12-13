---
permalink: /zh/
lang: zh
title: "中文主页"
description: "李波，澳门大学计算机科学博士生、新加坡国立大学访问博士生。研究通过模型编程与闭环科学发现实现自我进化人工智能，以多模态虚拟细胞与干预设计为首个科学验证场景。"
author_profile: true
---

<h1 class="screen-reader-text">李波 Bo Li — 通过模型编程与闭环科学发现实现自我进化人工智能</h1>
<span class='anchor' id='about-me'></span>
<div class="hero-block">
  <div class="hero-kicker">{% include icon.html name="code" %}<span>研究愿景</span><span class="hero-topics">自我进化 AI · 模型编程 · 闭环科学发现</span></div>
  <div class="hero-title">自我进化人工智能</div>
  <div class="hero-subtitle">通过模型编程与闭环科学发现实现持续能力提升</div>
  <p class="hero-copy">我研究 AI 如何通过与外部世界交互获得证据，并利用这些证据改进自身模型。目标不只是解决单次任务，而是将发现转化为可迁移、可长期保留的模型能力，使后续决策持续改善。我重点探索通过模型编程实现可验证的模型内部更新，并以多模态虚拟细胞作为首个科学验证场景，兼顾工程设计与软件系统等更广泛的应用。</p>
  <div class="hero-affiliations">
    <span>{% include icon.html name="university" %}<a href="https://www.um.edu.mo/"><strong>澳门大学</strong></a>（导师 <a href="https://fic.um.edu.mo/zh-hant/people/bobzhang/">Bob Zhang</a>；联合导师 <a href="https://polytechnic.purdue.edu/profile/song1081">Qianqian Song</a>，普渡大学）</span>
    <span>{% include icon.html name="globe-asia" %}访问 <a href="https://www.nus.edu.sg/"><strong>新加坡国立大学</strong></a>（合作导师 <a href="https://www.comp.nus.edu.sg/cs/people/zhangy/">Yang Zhang</a>）</span>
  </div>
</div>

## {% include icon.html name="flask" class="h-icon" %}研究方向 {#research}

<p class="research-intro"><strong>AI 能否将对外部世界的主动发现，转化为自身持久的能力提升，并在下一轮做出更好的决策？</strong> 预测结果、获取新证据与提升模型内部能力是三件不同的事。我的核心假设是：真实反馈可以暴露能力缺口，而经过针对性修改和独立验证的模型更新，能够形成可保留、可迁移的能力，从而让科学发现与模型改进相互促进。</p>

<figure class="research-figure">
  <a href="{{ '/images/research_vision_2026.webp' | relative_url }}" title="查看完整研究框架图">
    <img src="{{ '/images/research_vision_2026_1200.webp' | relative_url }}" srcset="{{ '/images/research_vision_2026_1200.webp' | relative_url }} 1200w, {{ '/images/research_vision_2026.webp' | relative_url }} 2400w" sizes="(min-width: 64em) 900px, 100vw" width="1200" height="443" loading="eager" decoding="async"
         alt="自我进化 AI 研究框架：MODEL 根据当前状态预测候选动作的结果；DISCOVER 作用于外部世界，在目标和约束下通过检索、排序、优化或设计选择干预，在预算内执行并观测结果；EVOLVE 作用于模型本身，从证据中识别能力缺口，由编辑器编写修改权重、模块或路由的模型程序，并检验新能力能否迁移、原有能力是否保留；经过验证的模型 M t+1 进入下一轮。应用：多模态虚拟细胞是第一个科学测试场景（MVCBench、PhenoProfiler、SpaIM；VCDesign、PertResolve、DrugDis），能力测试从小网络扩展到开源大模型（WeightCode、WeightLoop）。">
  </a>
  <figcaption><strong>研究框架：MODEL → DISCOVER → EVOLVE。</strong> 预测候选动作的效果；在预算约束下选择并执行目标导向的干预；把观测到的证据转化为经过验证、可迁移且可保留的模型程序。DISCOVER 改变的是外部系统，EVOLVE 改变的是模型自身。多模态虚拟细胞是第一个科学测试场景，能力测试从小网络扩展到开源大模型。</figcaption>
</figure>

<p class="research-aims-note">上图展示的是系统的<strong>运行闭环</strong>；下面三个研究目标回答的是相互关联的科学问题，并不与三个运行模块机械对应。</p>

<ol class="research-strands">
  <li class="strand stage-a">
    <div class="strand-label">{% include icon.html name="code" %}<span>目标一 · 持久的模型能力</span></div>
    <div class="strand-body">
      <h3>模型程序能否安装可迁移、可组合且可持续保留的新技能？</h3>
      <p>研究通过可执行程序修改训练后模型的权重、模块或计算路由，使模型在推理时能够独立使用新能力。将在未见任务、独立训练的目标模型及连续多次更新中评估迁移、组合与遗忘，并与参数增量复制、微调、适配器以及外部记忆等方法，在信息与计算预算匹配的条件下比较。</p>
      <div class="research-work">
        <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a>
        <span>权重空间编程 · 已有研究基础</span>
      </div>
    </div>
  </li>
  <li class="strand stage-b">
    <div class="strand-label">{% include icon.html name="project-diagram" %}<span>目标二 · 学会改进模型</span><span class="research-focus">当前重点</span></div>
    <div class="strand-body">
      <h3>AI 能否越来越擅长改进模型，而不仅是更擅长完成任务？</h3>
      <p>明确区分提出修改的编辑器与真正执行任务的目标模型。利用成功和失败的编辑记录、能力收益、遗忘损失及计算成本，学习更有效的模型修改策略。在相同证据、尝试次数和预算下比较固定与学习后的编辑器，并通过禁止检索历史补丁的测试区分真正的编辑能力与答案复用。递归自我改进是有条件、需要独立验证的后续研究。</p>
      <div class="research-work">
        <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a>
        <span>迭代模型改进相关研究</span>
      </div>
    </div>
  </li>
  <li class="strand stage-c">
    <div class="strand-label">{% include icon.html name="microscope" %}<span>目标三 · 科学决策价值</span></div>
    <div class="strand-body">
      <h3>经过验证的模型能力提升，能否改善真实干预决策？</h3>
      <p>以多模态虚拟细胞为首个验证场景，给定细胞状态、目标表型及实验约束，研究基因与药物干预的选择。比较检索、预测后排序与直接目标条件选择等路线，固定候选集与实验预算，在结果揭示前锁定推荐，并利用独立实测和后续实验比较模型编程、记忆更新与常规微调的决策收益及跨场景可复现性。</p>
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
  <span class="research-next-label">什么证据才能证明研究成功？</span>
  <ul>
    <li><strong>持久能力：</strong> 新技能可迁移至未见任务及独立模型，在多轮修改后仍能保持此前能力。</li>
    <li><strong>模型编辑能力提升：</strong> 在证据和计算预算匹配时，学习后的编辑器比固定编辑器更可靠地改进新模型；单次任务分数提升并不足以证明这一点。</li>
    <li><strong>真实科学收益：</strong> 相同实验成本下，更新后的模型选择的干预具有更高、可独立复现的实测价值，且不存在结果泄露。</li>
  </ul>
</div>

<p class="research-foundations"><strong>既有研究基础。</strong>我作为 <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a> 的共同第一作者，参与了可执行权重空间程序的开发与评估。以第一或共同第一作者身份完成的 <em>Nature Communications</em> 研究 <a href="https://www.nature.com/articles/s41467-026-80303-3">MVCBench</a>、<a href="https://www.nature.com/articles/s41467-025-67479-w">PhenoProfiler</a> 与 <a href="https://www.nature.com/articles/s41467-025-63185-9">SpaIM</a> 奠定多模态生物学建模基础；PertResolve、DrugDis 与 VCDesign 则进一步涉及测量可靠性、情境依赖效应评价与目标导向干预设计。</p>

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
