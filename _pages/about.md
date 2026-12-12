---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<h1 class="screen-reader-text">Bo Li 李波 — Model Programming, Self-Evolving AI, and AI for Biology</h1>
<span class='anchor' id='about-me'></span>
<div class="hero-block">
  <div class="hero-kicker">{% include icon.html name="code" %}<span>Research Areas</span><span class="hero-topics">Model Programming · Self-Evolving AI · AI for Biology</span></div>
  <div class="hero-title">Model Programming &amp; Self-Evolving AI</div>
  <p class="hero-copy">I study how executable programs can extend the capabilities of trained models, and how AI systems can learn from experience, feedback, and verification to improve reliably over time. I also develop AI methods for biology, focusing on multimodal virtual cells, perturbation modeling, and experimental intervention design. My long-term goal is to connect programmable models with evidence-driven scientific discovery.</p>
  <div class="hero-affiliations">
    <span>{% include icon.html name="university" %}<a href="https://www.um.edu.mo/"><strong>University of Macau</strong></a> (advisor <a href="https://fic.um.edu.mo/zh-hant/people/bobzhang/">Bob Zhang</a>; co-advisor <a href="https://polytechnic.purdue.edu/profile/song1081">Qianqian Song</a>)</span>
    <span>{% include icon.html name="globe-asia" %}Visiting <a href="https://www.nus.edu.sg/"><strong>National University of Singapore</strong></a> (host <a href="https://www.comp.nus.edu.sg/cs/people/zhangy/">Yang Zhang</a>)</span>
  </div>
</div>

## {% include icon.html name="flask" class="h-icon" %}Research {#research}

<p class="research-intro">My research spans three complementary directions at different levels: methods for programming models, systems that improve through feedback, and AI methods for biological discovery. They are connected by a common question: how can models acquire useful capabilities and make those capabilities reliable beyond a single task or benchmark?</p>

<figure class="research-figure">
  <a href="{{ '/images/research_vision.svg' | relative_url }}" title="Open the research framework">
    <img src="{{ '/images/research_vision.svg' | relative_url }}"
         alt="Research framework connecting three complementary directions: Model Programming develops executable ways to extend trained models; Self-Evolving AI studies how experience and feedback can produce independently verified updates; AI for Biology develops multimodal virtual cells, perturbation models and intervention design. A dashed feedback path marks experimental integration as a long-term research goal."
         width="1440" height="680" loading="lazy" decoding="async">
  </a>
  <figcaption><strong>Three complementary research directions.</strong> Model Programming addresses how a model can be extended; Self-Evolving AI addresses how updates can be discovered, tested and accumulated; AI for Biology provides scientific problems grounded in biological measurements and experiments. The dashed feedback path represents a long-term integration goal, not a claim that a complete autonomous loop has already been demonstrated.</figcaption>
</figure>

<ol class="research-strands">
  <li class="strand stage-a">
    <div class="strand-label">{% include icon.html name="code" %}<span>01 · MODEL PROGRAMMING</span><span class="research-focus">Core method</span></div>
    <div class="strand-body">
      <h3>How can executable programs extend the capabilities of trained models?</h3>
      <p>I study programmatic ways to modify and extend models, with an emphasis on making capability changes explicit, composable, reusable and testable. Weight-space programming is one concrete approach within this broader direction, not its definition.</p>
      <div class="research-work">
        <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a>
        <span>Weight-space programming</span>
      </div>
    </div>
  </li>
  <li class="strand stage-b">
    <div class="strand-label">{% include icon.html name="project-diagram" %}<span>02 · SELF-EVOLVING AI</span></div>
    <div class="strand-body">
      <h3>How can AI systems turn experience and feedback into reliable, reusable capabilities?</h3>
      <p>I investigate systems that propose model updates from experience, evaluate them independently, and retain only changes that improve future tasks without sacrificing previously acquired capabilities. A central challenge is distinguishing genuine long-term improvement from short-lived gains or regressions.</p>
      <div class="research-work">
        <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a>
        <span>Related collaborative preprint</span>
      </div>
    </div>
  </li>
  <li class="strand stage-c">
    <div class="strand-label">{% include icon.html name="microscope" %}<span>03 · AI FOR BIOLOGY</span></div>
    <div class="strand-body">
      <h3>How can AI models connect biological measurements, perturbations and experimental decisions?</h3>
      <p>I develop computational methods for multimodal virtual cells, genetic and drug perturbation modeling, measurement-aware evaluation, and finite-budget intervention design.</p>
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
  <span class="research-next-label">Long-term research vision</span>
  <p>My long-term goal is to connect these directions in evidence-driven scientific workflows: experimental outcomes provide new evidence; candidate model updates are expressed as programs and independently evaluated; validated changes are retained as reusable capabilities; and those capabilities are tested by whether they improve subsequent scientific predictions and experimental decisions.</p>
  <p><strong>Scope:</strong> the three directions currently address distinct methodological, system-level and application questions. Their full integration into a reliable experimental self-evolution loop remains a research goal.</p>
</div>

## {% include icon.html name="bullhorn" class="h-icon" %}News {#news}

{% include news.html %}

## {% include icon.html name="file-alt" class="h-icon" %}Selected Publications {#publications}

{% include publications.md %}

## {% include icon.html name="code" class="h-icon" %}Software & Resources {#software}

{% include software.md %}

## {% include icon.html name="graduation-cap" class="h-icon" %}Education {#education}
- *2026.06 – 2027.06*: **National University of Singapore**

  *- Visiting Ph.D. Student. Host: [Prof. Yang Zhang](https://www.comp.nus.edu.sg/cs/people/zhangy/)*

- *2024.08 – Present (expected 2027.06)*: **University of Macau**

  *- Ph.D. in Computer Science, Department of Artificial Intelligence, Full Scholarship. Advisor: [Prof. Bob Zhang](https://fic.um.edu.mo/zh-hant/people/bobzhang/); Co-advisor: [Prof. Qianqian Song](https://polytechnic.purdue.edu/profile/song1081), Purdue University*

- *2021.09 – 2024.07*: **Beijing University of Technology**

  *- M.Eng. in Electronic Information. Advisors: [Prof. Yong Zhang](https://znxy.bjut.edu.cn/info/1599/1256.htm), [Prof. Baocai Yin](https://www.bjut.edu.cn/info/1059/1568.htm)*

- *2017.09 – 2021.07*: **Beijing Information Science & Technology University**

  *- B.Eng. in Robotics Engineering. Advisor: [Prof. Hongbo Huang](https://jsjxy.bistu.edu.cn/docs/2025-02/8d1313acd5814afd9f5d15f4b7b9403a.pdf)*

## {% include icon.html name="award" class="h-icon" %}Selected Honors & Awards {#honors}
- *2024*: Ph.D. Full Scholarship, University of Macau
- *2024.07*: Top 100 Graduates, Beijing University of Technology (top 100 of 6,331)
- *2024.07 & 2021.07*: Beijing Outstanding Graduate
- *2023.10*: Xiaomi Scholarship
- *2022.10*: National Scholarship, Ministry of Education of China
- *2022, 2023*: First-Class Academic Scholarship, Beijing University of Technology
- *2021*: First Prize, Science & Technology Innovation Scholarship, Beijing Information Science & Technology University

## {% include icon.html name="lightbulb" class="h-icon" %}Patents {#patents}
Co-inventor of two granted Chinese invention patents on cell localization: [**CN115457547B**](https://patents.google.com/patent/CN115457547B/en) (2026) and [**CN115810046B**](https://patents.google.com/patent/CN115810046B/en) (2026).

## {% include icon.html name="hands-helping" class="h-icon" %}Academic Service {#service}

**Journal reviewer**: *Science Advances*, **IEEE TPAMI**, IEEE TIP, IEEE TNNLS, Medical Image Analysis, Bioinformatics, Briefings in Bioinformatics, Pattern Recognition, BMC Biology, Engineering Applications of Artificial Intelligence, and Expert Systems with Applications.

**Collaborations**: Purdue University, Cornell University, University of Florida, National University of Singapore, Sun Yat-sen University, Sichuan University, Beijing University of Technology, and Macao Polytechnic University.

<div class="logo-row">
  <img src="{{ '/images/Bistu-logo.png' | relative_url }}" alt="Beijing Information Science &amp; Technology University" width="121" height="120" loading="lazy" decoding="async">
  <img src="{{ '/images/Bjut-logo.png' | relative_url }}" alt="Beijing University of Technology" width="132" height="120" loading="lazy" decoding="async">
  <img src="{{ '/images/UM_logo.png' | relative_url }}" alt="University of Macau" width="120" height="120" loading="lazy" decoding="async">
  <img src="{{ '/images/huaxi-logo.png' | relative_url }}" alt="West China Hospital, Sichuan University" width="572" height="120" loading="lazy" decoding="async">
  <img src="{{ '/images/NUS_logo.jpg' | relative_url }}" alt="National University of Singapore" width="241" height="120" loading="lazy" decoding="async">
</div>

<footer class="site-footer">
  <p>&copy; 2026 Bo Li. All rights reserved.</p>
  <p>
    Template adapted from
    <a href="https://github.com/RayeRen/acad-homepage.github.io"
       target="_blank" rel="noopener">Yi Ren</a>.
  </p>
</footer>
