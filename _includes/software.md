{% comment %}Selected projects and open-science resources. Pass lang="zh" for Chinese labels.{% endcomment %}
{% if include.lang == "zh" %}代表性研究软件与开放科学资源。{% else %}Selected research software and open-science resources.{% endif %}

{% if include.lang == "zh" %}| 项目 | 简介 | Stars |{% else %}| Project | What it is | Stars |{% endif %}
| :--- | :--- | :--- |
| [WeightCode](https://github.com/Gen-Verse/WeightCode) | {% if include.lang == "zh" %}权重空间编程研究：通过可执行程序安装、复用和组合模型能力{% else %}Weight-space programming: executable programs for installing, reusing and composing model capabilities{% endif %} | {% include github-stars.html repo="Gen-Verse/WeightCode" %} |
| [MVCBench](https://github.com/QSong-github/MVCBench) | {% if include.lang == "zh" %}药物诱导虚拟细胞表型的多模态评估基准{% else %}Multimodal benchmark for drug-induced virtual-cell phenotypes{% endif %} | {% include github-stars.html repo="QSong-github/MVCBench" %} |
| [PhenoProfiler](https://github.com/QSong-github/PhenoProfiler) | {% if include.lang == "zh" %}从高内涵显微图像学习细胞表型特征{% else %}Cellular phenotypic learning from high-content microscopy{% endif %} | {% include github-stars.html repo="QSong-github/PhenoProfiler" %} |
| [VCDesign](https://github.com/Boom5426/VCDesign) | {% if include.lang == "zh" %}面向虚拟细胞的有限预算干预设计与决策评估{% else %}Finite-budget intervention design and decision-aligned evaluation{% endif %} | {% include github-stars.html repo="Boom5426/VCDesign" %} |
| [Nature-Paper-Skills](https://github.com/Boom5426/Nature-Paper-Skills) | {% if include.lang == "zh" %}科研论文写作、修改和审查的 Agent 技能{% else %}Agent skills for scientific writing, revision and review{% endif %} | {% include github-stars.html repo="Boom5426/Nature-Paper-Skills" %} |
| [DrugClaw](https://github.com/QSong-github/DrugClaw) | {% if include.lang == "zh" %}面向药物研究的智能体检索增强生成{% else %}Agentic RAG for drug research{% endif %} | {% include github-stars.html repo="QSong-github/DrugClaw" %} |
| [Awesome Virtual Cell](https://github.com/Boom5426/Awesome-Virtual-Cell) | {% if include.lang == "zh" %}虚拟细胞论文、资源和交互研究地图{% else %}Virtual-cell literature, resources and interactive research map{% endif %} | {% include github-stars.html repo="Boom5426/Awesome-Virtual-Cell" %} |
| [Awesome Weight-Space Programming](https://github.com/Boom5426/Awesome-Weight-Space-Programming) | {% if include.lang == "zh" %}权重空间编程及相关可编程模型研究图谱{% else %}Research landscape for weight-space programming and related programmable models{% endif %} | {% include github-stars.html repo="Boom5426/Awesome-Weight-Space-Programming" %} |
{: .software-table}

<p class="stats-note">{% if include.lang == "zh" %}Star 数截至 {{ site.data.github_stars.updated_at | date: "%Y-%m-%d" }}；点击项目可查看最新数据。{% else %}Stars as of {{ site.data.github_stars.updated_at | date: "%b %-d, %Y" }}; open each project for current counts.{% endif %}</p>