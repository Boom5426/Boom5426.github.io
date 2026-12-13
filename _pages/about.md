---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<h1 class="screen-reader-text">Bo Li 李波 — Self-Evolving AI through Model Programming and Closed-Loop Discovery</h1>
<span class='anchor' id='about-me'></span>
<div class="hero-block">
  <div class="hero-kicker">{% include icon.html name="code" %}<span>Research Vision</span><span class="hero-topics">Model Programming · Closed-Loop Discovery · AI for Biology</span></div>
  <div class="hero-title">Self-Evolving AI</div>
  <div class="hero-subtitle">Through Model Programming and Closed-Loop Discovery</div>
  <p class="hero-copy">I study how AI can turn experience on one problem into lasting capabilities for others. My research develops executable approaches to model programming, investigates whether AI can learn to improve models more effectively, and tests whether model updates lead to better scientific decisions. Multimodal virtual cells are a major application and testbed for this work.</p>
  <div class="hero-affiliations">
    <span>{% include icon.html name="university" %}<a href="https://www.um.edu.mo/"><strong>University of Macau</strong></a> (advisor <a href="https://fic.um.edu.mo/zh-hant/people/bobzhang/">Bob Zhang</a>; co-advisor <a href="https://polytechnic.purdue.edu/profile/song1081">Qianqian Song</a>)</span>
    <span>{% include icon.html name="globe-asia" %}Visiting <a href="https://www.nus.edu.sg/"><strong>National University of Singapore</strong></a> (host <a href="https://www.comp.nus.edu.sg/cs/people/zhangy/">Yang Zhang</a>)</span>
  </div>
</div>

## {% include icon.html name="flask" class="h-icon" %}Research {#research}

<p class="research-intro"><strong>Can AI turn experience into lasting abilities—and learn how to improve models more effectively over time?</strong> I pursue this question through model programming, learning from model edits, and closed-loop scientific discovery. A central requirement is independent evidence that new capabilities transfer, earlier skills persist, and subsequent decisions improve.</p>

<figure class="research-figure">
  <a href="{{ '/images/research_loop_v5.svg' | relative_url }}" title="Open the full-size research vision">
    <picture>
      <source media="(max-width: 42em)" srcset="{{ '/images/research_loop_v5_vertical.svg' | relative_url }}" width="760" height="1730" type="image/svg+xml">
      <img src="{{ '/images/research_loop_v5.svg' | relative_url }}" width="1440" height="650" loading="lazy" decoding="async"
           alt="MODEL, DISCOVER, EVOLVE framework. The current model represents, reasons, predicts and designs. Given goals and constraints, the system proposes or selects experiments and obtains new evidence. Model programming can change weights, modules or routing. Independent testing determines whether the update is retained and used in the next round. A separate dotted path denotes learning from editing outcomes. Multimodal virtual cells are an example application.">
    </picture>
  </a>
  <figcaption><strong>Research vision: MODEL → DISCOVER → EVOLVE.</strong> Goals and constraints shape experiment selection; new evidence informs model programming; only independently validated updates return to the next round. The dotted path concerns a separate question: can the program generator learn from editing outcomes to propose better edits?</figcaption>
</figure>

<ol class="research-strands">
  <li class="strand stage-a">
    <div class="strand-label">{% include icon.html name="code" %}<span>AIM 1 · MODEL PROGRAMMING</span></div>
    <div class="strand-body">
      <h3>Can an executable model program create a skill that transfers, composes, and persists?</h3>
      <p>I study programs that inspect a trained model and change its weights, modules, or computational routing. I will test whether a model can use the new skill independently, transfer it across models, combine it with existing skills, and retain earlier capabilities. Weight-space programming is one concrete starting point.</p>
      <div class="research-work">
        <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a>
        <span>Weight-space programming · prior work</span>
      </div>
    </div>
  </li>
  <li class="strand stage-b">
    <div class="strand-label">{% include icon.html name="project-diagram" %}<span>AIM 2 · LEARNING TO IMPROVE</span><span class="research-focus">Current focus</span></div>
    <div class="strand-body">
      <h3>Can AI learn to make more effective model edits, rather than merely solve tasks better?</h3>
      <p>I distinguish the abilities of the target model from those of the program generator. I will compare original and improved editors on the same unseen models under matched evidence, attempt limits, and compute. Recursive self-improvement is a further hypothesis, conditional on stronger editing ability and independent safety checks.</p>
      <div class="research-work">
        <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a>
        <span>Related collaborative preprint</span>
      </div>
    </div>
  </li>
  <li class="strand stage-c">
    <div class="strand-label">{% include icon.html name="microscope" %}<span>AIM 3 · CLOSED-LOOP DISCOVERY</span></div>
    <div class="strand-body">
      <h3>Do newly learned capabilities improve the outcomes of future scientific experiments?</h3>
      <p>Using multimodal virtual cells, I study how models can retrieve evidence, predict responses, or score interventions directly under fixed budgets. I will test whether verified model updates improve intervention choices across cellular contexts, using independent outcomes and prospective experiments.</p>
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
  <span class="research-next-label">What would count as success?</span>
  <ul>
    <li><strong>Transfer and retention:</strong> new skills work on unseen combinations and independently trained models without erasing prior abilities.</li>
    <li><strong>Better editing:</strong> a learned program generator improves new models more reliably than the fixed generator, under matched evidence and compute.</li>
    <li><strong>Scientific benefit:</strong> reprogrammed models select interventions with better independently measured outcomes under the same experimental budget.</li>
  </ul>
</div>

<p class="research-foundations"><strong>Research foundations.</strong> <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a> provides an initial demonstration of executable weight programs; <a href="https://www.nature.com/articles/s41467-026-80303-3">MVCBench</a>, <a href="https://www.nature.com/articles/s41467-025-67479-w">PhenoProfiler</a>, and <a href="https://www.nature.com/articles/s41467-025-63185-9">SpaIM</a> establish prior contributions to multimodal biological modeling. PertResolve, DrugDis, and VCDesign extend this foundation toward measurement-aware evaluation and intervention design.</p>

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
