---
permalink: /zh/
lang: zh
title: "中文主页"
description: "李波，澳门大学计算机科学博士生、新加坡国立大学访问博士生，研究模型编程、自我进化 AI 系统与 AI for Biology，重点关注多模态虚拟细胞、扰动建模和实验干预设计。"
author_profile: true
---

<h1 class="screen-reader-text">李波 Bo Li — 模型编程、自我进化 AI 与 AI for Biology</h1>
<span class='anchor' id='about-me'></span>
<div class="hero-block">
  <div class="hero-kicker">{% include icon.html name="code" %}<span>研究方向</span><span class="hero-topics">模型编程 · 自我进化 AI · AI for Biology</span></div>
  <div class="hero-title">模型编程与自我进化 AI</div>
  <p class="hero-copy">我的研究关注如何通过可执行程序扩展训练后模型的能力，以及如何让 AI 系统从经验、反馈和验证中持续改进。同时，我也发展面向生命科学的 AI 方法，重点包括多模态虚拟细胞、扰动建模和实验干预设计。长期目标是将可编程模型与基于实验事实的科学发现连接起来。</p>
  <div class="hero-affiliations">
    <span>{% include icon.html name="university" %}<a href="https://www.um.edu.mo/"><strong>澳门大学</strong></a>（导师 <a href="https://fic.um.edu.mo/zh-hant/people/bobzhang/">Bob Zhang</a>；联合导师 <a href="https://polytechnic.purdue.edu/profile/song1081">Qianqian Song</a>）</span>
    <span>{% include icon.html name="globe-asia" %}访问 <a href="https://www.nus.edu.sg/"><strong>新加坡国立大学</strong></a>（合作导师 <a href="https://www.comp.nus.edu.sg/cs/people/zhangy/">Yang Zhang</a>）</span>
  </div>
</div>

## {% include icon.html name="flask" class="h-icon" %}研究方向 {#research}

<p class="research-intro">我的研究围绕三个相互关联、但处于不同层次的方向展开：模型编程方法、自我进化 AI 系统，以及面向生命科学的 AI。它们共同关注一个问题：如何让模型获得有用的能力，并使这些能力能够跨任务可靠发挥作用，而不只是提高单次任务或基准测试的分数？</p>

<figure class="research-figure">
  <a href="{{ '/images/research_vision.svg' | relative_url }}" title="查看研究框架图">
    <img src="{{ '/images/research_vision.svg' | relative_url }}"
         alt="研究框架图展示三个互补方向：模型编程通过可执行程序扩展训练后模型；自我进化 AI 研究如何从经验和反馈中提出并独立验证模型更新；AI for Biology 发展多模态虚拟细胞、扰动建模和干预设计。虚线反馈表示长期研究目标。"
         width="1440" height="680" loading="lazy" decoding="async">
  </a>
  <figcaption><strong>三个互补的研究方向。</strong>模型编程研究如何扩展模型；自我进化 AI 研究如何发现、验证并积累模型更新；AI for Biology 则提供由生物测量和实验结果约束的科学问题。虚线反馈代表长期融合目标，并不意味着完整的自主闭环已经得到实验验证。</figcaption>
</figure>

<ol class="research-strands">
  <li class="strand stage-a">
    <div class="strand-label">{% include icon.html name="code" %}<span>01 · 模型编程（MODEL PROGRAMMING）</span><span class="research-focus">核心方法</span></div>
    <div class="strand-body">
      <h3>如何通过可执行程序扩展训练后模型的能力？</h3>
      <p>我研究以程序化方式修改和扩展模型，重点关注能力变化能否被明确表达、组合、复用和验证。权重空间编程是这一更广泛方向中的一条具体路线，而不是模型编程的全部定义。</p>
      <div class="research-work">
        <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a>
        <span>权重空间编程</span>
      </div>
    </div>
  </li>
  <li class="strand stage-b">
    <div class="strand-label">{% include icon.html name="project-diagram" %}<span>02 · 自我进化 AI（SELF-EVOLVING AI）</span></div>
    <div class="strand-body">
      <h3>AI 系统如何将经验和反馈转化为可靠、可复用的能力？</h3>
      <p>我关注如何让系统根据任务经验提出模型更新，通过独立评估判断更新是否有效，并只保留能够改善后续任务、同时不损害已有能力的变化。核心挑战是区分真正的长期改进、短期性能提升与能力退化。</p>
      <div class="research-work">
        <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a>
        <span>相关合作预印本</span>
      </div>
    </div>
  </li>
  <li class="strand stage-c">
    <div class="strand-label">{% include icon.html name="microscope" %}<span>03 · AI FOR BIOLOGY</span></div>
    <div class="strand-body">
      <h3>AI 如何连接生物测量、扰动建模与实验决策？</h3>
      <p>我发展面向多模态虚拟细胞、基因与药物扰动建模、测量感知评估，以及有限实验预算下干预设计的计算方法。</p>
      <div class="research-work">
        <a href="https://qsong-github.github.io/MVCBench/">MVCBench</a>
        <a href="https://phenoprofiler.org/">PhenoProfiler</a>
        <a href="https://boom5426.github.io/VCDesign-CED/">VCDesign</a>
        <a href="https://boom5426.github.io/PertResolve/">PertResolve</a>
        <a href="https://boom5426.github.io/DrugDis/">DrugDis</a>
        <a href="https://github.com/QSong-github/SpaIM">SpaIM</a>
        <a href="https://arxiv.org/abs/2605.07335">CellScientist</a>
      </div>
    </div>
  </li>
</ol>

<div class="research-next" id="vision">
  <span class="research-next-label">长期研究愿景</span>
  <p>长期目标是将三个方向连接到以证据驱动的科学工作流中：实验产生新证据；候选模型更新以程序形式表达并经过独立评估；可靠的更新被保留为可复用的模型能力；最终检验这些能力能否改善后续科学预测与实验决策。</p>
  <p><strong>研究边界：</strong>目前三个方向分别回答方法、系统和应用层面的问题。将它们完整整合为可靠的实验驱动自我进化闭环，仍是需要进一步验证的研究目标。</p>
</div>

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
