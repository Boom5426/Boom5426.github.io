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
  <div class="hero-kicker">{% include icon.html name="code" %}<span>Research Vision</span><span class="hero-topics">Self-Evolving AI · Model Programming · Closed-Loop Discovery</span></div>
  <div class="hero-title">Self-Evolving AI</div>
  <div class="hero-subtitle">Through Model Programming and Closed-Loop Discovery</div>
  <p class="hero-copy">I study how AI can learn from acting in the world—and use the resulting evidence to improve its own models. The goal is not just to solve individual tasks, but to turn discoveries into transferable, lasting capabilities that lead to better decisions in subsequent rounds. I develop Model Programming methods for verified internal model updates, with multimodal virtual cells as the first scientific testbed and broader applications in engineering and software systems.</p>
  <div class="hero-affiliations">
    <span>{% include icon.html name="university" %}<a href="https://www.um.edu.mo/"><strong>University of Macau</strong></a> (advisor <a href="https://fic.um.edu.mo/zh-hant/people/bobzhang/">Bob Zhang</a>; co-advisor <a href="https://polytechnic.purdue.edu/profile/song1081">Qianqian Song</a>, Purdue University)</span>
    <span>{% include icon.html name="globe-asia" %}Visiting <a href="https://www.nus.edu.sg/"><strong>National University of Singapore</strong></a> (host <a href="https://www.comp.nus.edu.sg/cs/people/zhangy/">Yang Zhang</a>)</span>
  </div>
</div>

## {% include icon.html name="flask" class="h-icon" %}Research {#research}

<p class="research-intro"><strong>Can AI turn active discoveries about the external world into lasting improvements in its own capabilities—and use those improvements to make better decisions next time?</strong> Predicting an outcome, acquiring new evidence, and improving the underlying model are different achievements. My central hypothesis is that evidence-guided, independently verified changes to the model can create skills that persist and transfer, so that discovery and model improvement reinforce one another.</p>

<figure class="research-figure">
  <a href="{{ '/images/research_vision_2026.webp' | relative_url }}" title="View the research framework at full resolution">
    <img src="{{ '/images/research_vision_2026_1200.webp' | relative_url }}" srcset="{{ '/images/research_vision_2026_1200.webp' | relative_url }} 1200w, {{ '/images/research_vision_2026.webp' | relative_url }} 2400w" sizes="(min-width: 64em) 900px, 100vw" width="1200" height="443" loading="eager" decoding="async"
         alt="Self-Evolving AI research framework. MODEL predicts the outcome of candidate actions from the current state; DISCOVER, which acts on the world, selects interventions under goals and constraints by retrieval, ranking, optimization or design, executes the top candidates within budget and observes outcomes; EVOLVE, which acts on the model, turns evidence into a capability gap, has an editor write a model program that changes weights, modules or routing, and checks that new skills transfer and old skills are retained. The verified model M t+1 enters the next round. Applications: multimodal virtual cells as the first scientific testbed (MVCBench, PhenoProfiler, SpaIM; VCDesign, PertResolve, DrugDis) and capability tests from small networks to open-weight language models (WeightCode, WeightLoop).">
  </a>
  <figcaption><strong>Research framework: MODEL → DISCOVER → EVOLVE.</strong> Predict what candidate actions will do; select and execute goal-directed interventions under a budget; turn the observed evidence into verified model programs that must transfer and persist. DISCOVER changes the external system, EVOLVE changes the model itself. Multimodal virtual cells are the first scientific testbed; capability tests run from small networks to open-weight language models.</figcaption>
</figure>

<p class="research-aims-note">The loop above describes how the system operates. The three <strong>research aims</strong> below test the underlying scientific claims; they are connected questions, not three independent pipeline modules.</p>

<ol class="research-strands">
  <li class="strand stage-a">
    <div class="strand-label">{% include icon.html name="code" %}<span>AIM 1 · DURABLE MODEL CAPABILITIES</span></div>
    <div class="strand-body">
      <h3>Can model programs install new skills that transfer, compose, and persist?</h3>
      <p>I investigate executable changes to model weights, modules, or routing, so an updated model can use a new skill independently at inference time. Across new tasks and independently trained target models, I will test skill transfer, composition, and retention after repeated updates, against fine-tuning/adapters, copied parameter changes, and external memory under matched budgets.</p>
      <div class="research-work">
        <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a>
        <span>Weight-space programming · prior foundation</span>
      </div>
    </div>
  </li>
  <li class="strand stage-b">
    <div class="strand-label">{% include icon.html name="project-diagram" %}<span>AIM 2 · LEARNING TO IMPROVE</span><span class="research-focus">Current focus</span></div>
    <div class="strand-body">
      <h3>Can AI get better at improving models—not merely better at solving tasks?</h3>
      <p>I distinguish the <em>editor</em> that proposes model changes from the <em>target model</em> that performs tasks. Successful and failed edits, forgetting, and compute costs can guide the editor's learning. I will compare learned and fixed editors on unseen targets under identical evidence and budgets, including tests without retrieval of historical patches. Recursive self-improvement is a conditional next step, not an assumed result.</p>
      <div class="research-work">
        <a href="https://arxiv.org/abs/2611.07319">WeightLoop</a>
        <span>Related research on iterative model improvement</span>
      </div>
    </div>
  </li>
  <li class="strand stage-c">
    <div class="strand-label">{% include icon.html name="microscope" %}<span>AIM 3 · SCIENTIFIC DECISION VALUE</span></div>
    <div class="strand-body">
      <h3>Do verified model improvements lead to better real-world intervention decisions?</h3>
      <p>Multimodal virtual cells are the first testbed. Given cell context, desired phenotypes, and experimental constraints, I study genetic and drug interventions chosen through retrieval, prediction-based ranking, or direct goal-conditioned selection. With matched candidates and fixed budgets, I will use held-out and prospective outcomes to compare model programming with memory-only updates and fine-tuning—and test whether improved decisions replicate in new contexts.</p>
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
  <span class="research-next-label">What evidence would establish success?</span>
  <ul>
    <li><strong>Lasting capabilities:</strong> transferable skills on unseen tasks and models, with previous skills retained after further updates.</li>
    <li><strong>Better editing competence:</strong> learned editors produce more beneficial model changes than fixed editors under matched evidence and compute; improved task scores alone do not establish this claim.</li>
    <li><strong>Scientific value:</strong> updated models select interventions with higher independent, reproducible benefit at the same experimental cost, without outcome leakage.</li>
  </ul>
</div>

<p class="research-foundations"><strong>Research foundations.</strong> As a joint first author of <a href="https://github.com/Gen-Verse/WeightCode">WeightCode</a>, I helped develop and evaluate executable weight-space programs. My first/co-first-author <em>Nature Communications</em> studies <a href="https://www.nature.com/articles/s41467-026-80303-3">MVCBench</a>, <a href="https://www.nature.com/articles/s41467-025-67479-w">PhenoProfiler</a>, and <a href="https://www.nature.com/articles/s41467-025-63185-9">SpaIM</a> provide foundations in multimodal biological modeling. PertResolve, DrugDis, and VCDesign extend this work toward measurement reliability, context-sensitive evaluation, and goal-directed intervention design.</p>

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
