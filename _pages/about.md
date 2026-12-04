---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hi! 👋🏻 I'm Yuxuan (Leo) Lu, a Ph.D. student at Northeastern University, advised by [Prof. Dakuo Wang](https://www.dakuowang.com/). 

My current research focus is on <b> developing and leveraging Large Language Model Agents (LLM Agents) for simulating human behaviors </b>, including using LLM Agents in usability testing<a class="cite" href="#luUXAgentLLMAgentBased2025a"> [1] </a>, A/B testing<a class="cite" href="#lu2026agentab"> [2] </a>, training LLM Agents towards accurate simulation of human behaviors<a class="cite" href="#lu2025llmagent"> [3] </a>, dataset for evaluating LLM Agents' ability to simulate human behaviors<a class="cite" href="#wang2025opera"> [4] </a>, and more.

Before starting my Ph.D. program, I got my B.E. in Computer Science and Technology and <b> Graduated with honor </b> at Beijing University of Technology. In the past, I've worked as Machine Learning Researcher at a joint program between **LinkedIn** and **Microsoft Research Asia**.

<figure class="about-photos">
  <img src="/images/holding_shark_web.jpg" alt="Yuxuan holding a plush shark at Sayram Lake" />
  <img src="/images/holding_camera_web.jpg" alt="Yuxuan holding a camera at Sayram Lake" />
  <figcaption>Picture of me, taken in The Sayram Lake (赛里木湖)</figcaption>
</figure>

News
=====

<div class="news">
{% assign sorted_news = site.news | sort: 'date' | reverse %}
{% for item in sorted_news limit: 6 %}
  {% include news-item.html %}
{% endfor %}
<a class="news__more" href="/news/">All news →</a>
</div>

Education
=====
I'm currently pursuing my Ph.D. in Computer Science at Khoury College of Computer Sciences, Northeastern University, advised by [Prof. Dakuo Wang](https://www.dakuowang.com/).

I got my B.E. in Computer Science and Technology and <b> Graduated with honor </b> at Beijing University of Technology. Before that, I've finished my junior and senior high at Beijing National Day School （北京市十一学校）.

Selected Publications
======
See [all publications and preprints](/publications/){% if site.author.googlescholar %}, or my [Google Scholar profile]({{site.author.googlescholar}}){% endif %}.

<div class="publications publications--selected">

{% bibliography --query @*[key=lu2026firefly||key=lu2025llmagent||key=wang2025opera||key=zhang2026shopr||key=lu2026agentab||key=luUXAgentLLMAgentBased2025a] %}

</div>

Research Experience
=====
My current research fields includes human-ai collaboration and interaction, especially in the area of Large Language Models (LLMs).

I worked as an applied scientist intern at Amazon in two internships: on LLM web agents for customer simulation (Sep 2024 – Dec 2025), then on training tool-calling agents (Jan 2026 – Jul 2026).

Before that, I've worked as Machine Learning Researcher at a joint program between LinkedIn and Microsoft Research Asia where I do study about LinkedIn's social network data. I've also worked as an intern research assistant at [THUNLP](https://nlp.csai.tsinghua.edu.cn/) lab, supervised by Prof. [Zhiyuan Liu(刘知远)](http://nlp.csai.tsinghua.edu.cn/~lzy/). My research area there includes Knowledge Embedding.

Open source communities
=====
I've participated in many open-source communities. I'm the maintainer of the VSCode extension [LaTeX-Utilities](https://github.com/tecosaur/LaTeX-Utilities), and I'm the founder and maintainer of the [EduOJ](https://github.com/eduoj) project. Furthermore, I've contributed to many open-source projects, like [GitLab](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/20603), [UniversalOJ](https://github.com/UniversalOJ/UOJ-System), [OI-Wiki](https://github.com/OI-wiki/OI-wiki/), [nix](https://github.com/nix-rust/nix/) and others.

I've participated as mentor and community leader in the Open Source Promotion Plan 2021. All my 3 students successfully finished their projects. I've participated as a student in the OSPP 2020 in the UniversalOJ community, and successfully finished my project.

Learn more about my open-source experience at [here](/open_source).
