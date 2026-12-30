{% if include.lang == "zh" %}| 项目 | 简介 | Stars |{% else %}| Project | What it is | Stars |{% endif %}
| :--- | :--- | :--- |
| [Nature-Paper-Skills](https://github.com/Boom5426/Nature-Paper-Skills) | {% if include.lang == "zh" %}科研论文写作、修改和审查的 Agent 技能{% else %}Agent skills for scientific writing, revision and review{% endif %} | {% include github-stars.html repo="Boom5426/Nature-Paper-Skills" %} |
| [Awesome Virtual Cell](https://github.com/Boom5426/Awesome-Virtual-Cell) | {% if include.lang == "zh" %}1,000+ 篇论文、20 个主题及交互式研究地图{% else %}Interactive map of 1,000+ papers across 20 themes{% endif %} | {% include github-stars.html repo="Boom5426/Awesome-Virtual-Cell" %} |
| [DrugClaw](https://github.com/QSong-github/DrugClaw) | {% if include.lang == "zh" %}面向药物研发的检索智能体，涵盖 15 类任务和 57 项技能{% else %}Drug research assistant with 57 skills across 15 task categories{% endif %} | {% include github-stars.html repo="QSong-github/DrugClaw" %} |
| [WeightCode](https://github.com/Gen-Verse/WeightCode) | {% if include.lang == "zh" %}通过可执行程序写入、复用和组合模型能力{% else %}Executable programs for adding and reusing model capabilities{% endif %} | {% include github-stars.html repo="Gen-Verse/WeightCode" %} |
| [Awesome WSP](https://github.com/Boom5426/Awesome-Weight-Space-Programming) | {% if include.lang == "zh" %}权重空间编程及相关可编程模型研究图谱{% else %}Research landscape for weight-space programming and related programmable models{% endif %} | {% include github-stars.html repo="Boom5426/Awesome-Weight-Space-Programming" %} |
{: .software-table}

<p class="stats-note">{% if include.lang == "zh" %}Star 数截至 {{ site.data.github_stars.updated_at | date: "%Y-%m-%d" }}；点击项目可查看最新数据。{% else %}Stars as of {{ site.data.github_stars.updated_at | date: "%b %-d, %Y" }}; open each project for current counts.{% endif %}</p>
