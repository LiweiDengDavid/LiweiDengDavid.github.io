---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html


---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign gsCacheVersion = site.time | date: "%s" %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json?v=" | append: gsCacheVersion %}

<span class='anchor' id='about-me'></span>

Hi, I am **Liwei Deng** (邓力玮), a first-year Ph.D. student at the [Australian Artificial Intelligence Institute (AAII)](https://www.uts.edu.au/research/centres/australian-artificial-intelligence-institute), [University of Technology Sydney (UTS)](https://www.uts.edu.au/), supervised by Prof. [Guodong Long](https://guodonglong.github.io/). 

Previously, I received my B.Eng. degree (with **Honors**) from the [College of Electronics and Information Engineering](https://ceie.szu.edu.cn/), [Shenzhen University (SZU)](https://www.szu.edu.cn/) in 2025. 

My research interests include **Recommender Systems** and **Time Series Forecasting**. <a href="{{ site.author.googlescholar }}"><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=google-scholar&label=Cited%20by&labelColor=f6f6f6&color=9cf&style=flat&logoColor=blue" alt="Cited by" style="vertical-align: middle;"></a>

# 🔥 News

<div class="news-scroll" role="region" aria-label="Latest news" tabindex="0">
  <div class="cv-row"><div class="cv-date">2026.12.16</div><div class="cv-body">Our paper “Content Depth Matters in Short-Video Recommendation: Rethinking the Attention Economy” has been accepted by <strong>ICLR 2027</strong>! See you in California 🌴!</div></div>
  <div class="cv-row"><div class="cv-date">2026.08.28</div><div class="cv-body">RuiJun Boss 🐨 and I got together 👫💕.</div></div>
  <div class="cv-row"><div class="cv-date">2026.04.22</div><div class="cv-body">My Google Scholar citations have reached <strong>100</strong>! Thanks to all the researchers for their interest in our work.</div></div>
  <div class="cv-row"><div class="cv-date">2026.04.08</div><div class="cv-body">I was excited to join AAII at the UTS as a Ph.D. student! Looking forward to an exciting research journey!</div></div>
  <div class="cv-row"><div class="cv-date">2026.01.15</div><div class="cv-body">I was granted my student <strong>visa</strong> and will commence my PhD studies at the UTS in April 2026.</div></div>
  <div class="cv-row"><div class="cv-date">2025.07.01</div><div class="cv-body">I graduated from Shenzhen University with an <strong>Honors Degree</strong> and received the <strong>Outstanding Graduate Award</strong>.</div></div>
  <div class="cv-row"><div class="cv-date">2025.02.22</div><div class="cv-body">I received my <strong>first citation</strong> on Google Scholar.</div></div>
  <div class="cv-row"><div class="cv-date">2021.09.01</div><div class="cv-body">I began my undergraduate studies at Shenzhen University (SZU).</div></div>
</div>

# 📝 Publications 

<p class="pub-note">* Equal contribution &nbsp;·&nbsp; <sup>&dagger;</sup> Corresponding author</p>

## Recommender System

<div class="paper-box"><div class="paper-box-image"><div><div class="badge">ICLR 2027</div><img src="./images/papers/SCOPE-Bench-cover.jpg" alt="SCOPE-Bench" width="600" height="600"></div></div>
<div class="paper-box-text">
<div class="pub-title">Content Depth Matters in Short-Video Recommendation: Rethinking the Attention Economy</div>
<div class="pub-authors"><span class="pub-me">Liwei Deng</span>, Jing Jiang, Zhiwei Li<sup>&dagger;</sup>, Yang Wang, Guodong Long</div>
<div class="pub-venue"><span class="pub-venue__name">ICLR 2027</span><span class="pub-tag pub-tag--top">CCF-A</span><span class="pub-tag pub-tag--top">Top AI Conference</span></div>
<div class="pub-links"><a href="https://liweidengdavid.github.io/SCOPE-Bench/">Project</a><a href="https://arxiv.org/abs/2608.13990">PDF</a><a href="https://github.com/LiweiDengDavid/SCOPE-Bench">Code</a></div>
</div>
</div>

<div class="pub-subhead">Under Review</div>
<ul class="pub-list">
<li>
<div class="pub-title">RecTaste-Bench: Do Short-Video Recommenders Have Good Taste?</div>
<div class="pub-authors"><span class="pub-me">Liwei Deng</span>, Jing Jiang, Zhiwei Li<sup>&dagger;</sup>, Allison Clarke, Qinghua Lu, Guodong Long</div>
</li>
</ul>

## Intelligent Transportation

<div class="paper-box"><div class="paper-box-image"><div><div class="badge">TII 2026</div><img src="./images/papers/STD2Vformer.png" alt="STD2Vformer" width="600" height="600"></div></div>
<div class="paper-box-text">
<div class="pub-title">STD2Vformer: A Free-Form Spatiotemporal Forecasting Model</div>
<div class="pub-authors"><span class="pub-me">Liwei Deng</span>, Hao Wang<sup>&dagger;</sup>, et al.</div>
<div class="pub-venue"><span class="pub-venue__name">IEEE TII 2026</span><span class="pub-tag pub-tag--top">CAS Q1 TOP</span></div>
<div class="pub-links"><a href="https://github.com/LiweiDengDavid/STD2Vformer">Project</a><a href="https://ieeexplore.ieee.org/document/11417930">PDF</a></div>
</div>
</div>

<div class="paper-box"><div class="paper-box-image"><div><div class="badge">TNNLS 2025</div><img src="./images/papers/D2Vformer.png" alt="D2Vformer" width="600" height="600"></div></div>
<div class="paper-box-text">
<div class="pub-title">D2Vformer: A Flexible Time Series Prediction Model Based on Time Position Embedding</div>
<div class="pub-authors">Xiaobao Song, Hao Wang<sup>&dagger;</sup>, <span class="pub-me">Liwei Deng</span>, et al.</div>
<div class="pub-venue"><span class="pub-venue__name">IEEE TNNLS 2025</span><span class="pub-tag pub-tag--top">CAS Q1 TOP</span><span class="pub-tag">CCF-B</span></div>
<div class="pub-links"><a href="https://github.com/TeamofHaoWang/D2Vformer">Project</a><a href="https://ieeexplore.ieee.org/document/11277393">PDF</a><a href="https://mp.weixin.qq.com/s/6v5dryjE4lk4nlFWeMz-JA">中文解读</a></div>
</div>
</div>

<div class="paper-box"><div class="paper-box-image"><div><div class="badge">RA-L 2025 &amp; ICRA 2026</div><img src="./images/papers/SAC-GRU.png" alt="SAC-GRU" width="600" height="600"></div></div>
<div class="paper-box-text">
<div class="pub-title">Unveiling Uncertainty-Aware Autonomous Cooperative Learning Based Planning Strategy</div>
<div class="pub-authors">Shiyao Zhang, <span class="pub-me">Liwei Deng</span>, Shuyu Zhang<sup>&dagger;</sup>, Weijie Yuan<sup>&dagger;</sup>, Hong Zhang</div>
<div class="pub-venue"><span class="pub-venue__name">IEEE RA-L 2025 &amp; ICRA 2026</span><span class="pub-tag pub-tag--top">Top Robotics Conference</span><span class="pub-tag">CCF-B</span></div>
<div class="pub-links"><a href="https://ieeexplore.ieee.org/document/11204522">PDF</a></div>
</div>
</div>

<div class="paper-box"><div class="paper-box-image"><div><div class="badge">AI Review 2024</div><img src="./images/papers/Time Series Survey.png" alt="Time series forecasting survey" width="600" height="600"></div></div>
<div class="paper-box-text">
<div class="pub-title">Deep Learning-based Time Series Forecasting</div>
<div class="pub-authors">Xiaobao Song, <span class="pub-me">Liwei Deng</span>, Hao Wang<sup>&dagger;</sup>, et al.</div>
<div class="pub-venue"><span class="pub-venue__name">Artificial Intelligence Review 2024</span><span class="pub-tag pub-tag--top">CAS Q1 TOP</span></div>
<div class="pub-links"><a href="https://github.com/TCCofWANG/Deep-Learning-based-Time-Series-Forecasting">Project</a><a href="https://doi.org/10.1007/s10462-024-10989-8">PDF</a><a class="pub-cite" href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=KFB6PKcAAAAJ&amp;citation_for_view=KFB6PKcAAAAJ:u-x6o8ySG0sC"><img class="show_paper_citations" data-paper-id="KFB6PKcAAAAJ:u-x6o8ySG0sC" alt="Google Scholar citations" style="display: none; vertical-align: middle;"></a></div>
</div>
</div>

<div class="paper-box"><div class="paper-box-image"><div><div class="badge">计算机工程与应用 2024</div><img src="./images/papers/DeepTD-LSP.png" alt="DeepTD-LSP" width="600" height="600"></div></div>
<div class="paper-box-text">
<div class="pub-title">基于深度学习和时序拆解的长期时序预测模型</div>
<div class="pub-authors">宋晓宝，<span class="pub-me">邓力玮</span>，王浩<sup>&dagger;</sup>，等</div>
<div class="pub-venue"><span class="pub-venue__name">计算机工程与应用 2024</span><span class="pub-tag">北大核心</span></div>
<div class="pub-links"><a href="https://github.com/TCCofWANG/Deep_Time_Series">Project</a><a href="http://cea.ceaj.org/CN/10.3778/j.issn.1002-8331.2408-0176">PDF</a></div>
</div>
</div>

<div class="pub-subhead">Under Review</div>
<ul class="pub-list">
<li>
<div class="pub-title">Discrete Prototypical Memories for Federated Time Series Foundation Models</div>
<div class="pub-authors"><span class="pub-me">Liwei Deng</span>*, Qingxiang Liu*<sup>&dagger;</sup>, Xinhe Niu, Shengchao Chen, Sheng Sun, Yuankai Wu, Guodong Long, Yuxuan Liang<sup>&dagger;</sup></div>
<div class="pub-links"><a href="https://github.com/LiweiDengDavid/FeDPM">Project</a><a href="https://arxiv.org/abs/2604.04475">PDF</a></div>
</li>
<li>
<div class="pub-title">PISDNet: Prototype-Informed State Decoupling Network for Inductive Spatio-Temporal Forecasting With Dynamic Unobserved Nodes</div>
<div class="pub-authors">Xiaobao Song, Dong Wang, <span class="pub-me">Liwei Deng</span>, …, Hao Wang<sup>&dagger;</sup></div>
<div class="pub-venue"><span class="pub-venue__name">Under review at IEEE TII</span></div>
</li>
<li>
<div class="pub-title">Patch Attention Based Adaptive Multihead Graph Convolutional Networks for Traffic Flow Forecasting</div>
<div class="pub-authors"><span class="pub-me">Liwei Deng</span>, Hao Wang<sup>&dagger;</sup>, et al.</div>
<div class="pub-venue"><span class="pub-venue__name">Submitted to IEEE TAI</span></div>
<div class="pub-links"><a href="https://github.com/LiweiDengDavid/PA2MGCN">Project</a></div>
</li>
</ul>


# 📖 Education

<div class="cv-list">
  <div class="edu-row"><div class="edu-logo"><img src="./images/school/UTS.png" alt="UTS logo"></div><div class="cv-body"><div class="cv-title">University of Technology Sydney (UTS)</div><div class="cv-sub">Ph.D. student, <a href="https://www.uts.edu.au/research/centres/australian-artificial-intelligence-institute">Australian Artificial Intelligence Institute (AAII)</a></div><div class="cv-sub">Supervisor: Prof. <a href="https://guodonglong.github.io/">Guodong Long</a></div><div class="cv-sub cv-when">2026.04 – Present</div></div></div>
  <div class="edu-row"><div class="edu-logo"><img src="./images/school/SZU.png" alt="SZU logo"></div><div class="cv-body"><div class="cv-title">Shenzhen University (SZU)</div><div class="cv-sub">B.Eng., <a href="https://ceie.szu.edu.cn/">College of Electronics and Information Engineering</a></div><div class="cv-sub">Honors Degree · Outstanding Graduate</div><div class="cv-sub cv-when">2021.09 – 2025.07</div></div></div>
</div>

# 💻 Experience

<div class="cv-list">
  <div class="cv-row"><div class="cv-date">2025.10 – 2026.04</div><div class="cv-body"><div class="cv-title">Research Assistant</div><div class="cv-sub"><a href="https://www.hkust-gz.edu.cn/">The Hong Kong University of Science and Technology (Guangzhou)</a></div><div class="cv-sub">Supervisor: Prof. <a href="https://yuxuanliang.com/">Yuxuan Liang</a> · Worked closely with Dr. <a href="https://scholar.google.com/citations?user=f1_Rw48AAAAJ&amp;hl=zh-CN">Qingxiang Liu</a></div></div></div>
  <div class="cv-row"><div class="cv-date">2025.05 – 2025.09</div><div class="cv-body"><div class="cv-title">Research Intern</div><div class="cv-sub"><a href="https://www.csg.cn/">China Southern Power Grid Co., Ltd</a> &amp; <a href="https://www.gbu.edu.cn/">Great Bay University (GBU)</a></div><div class="cv-sub">Supervisors: Prof. <a href="https://www.gbu.edu.cn/detail/article/910">Kaixuan Qiu</a>, Prof. <a href="https://jasonzhangs001.github.io/shiyaozhang/">Shiyao Zhang</a>, Prof. <a href="https://ghchen.me/">Guanhua Chen</a></div><div class="cv-sub">Topic: RAG system and LLM application development</div></div></div>
  <div class="cv-row"><div class="cv-date">2024.09 – 2025.09</div><div class="cv-body"><div class="cv-title">Visiting Student</div><div class="cv-sub"><a href="https://www.gbu.edu.cn/">Great Bay University (GBU)</a></div><div class="cv-sub">Supervisor: Prof. <a href="https://jasonzhangs001.github.io/shiyaozhang/">Shiyao Zhang</a> · Worked closely with Dr. <a href="https://lionelsy.github.io/">Shuyu Zhang</a></div></div></div>
  <div class="cv-row"><div class="cv-date">2022.09 – 2025.01</div><div class="cv-body"><div class="cv-title">Research Assistant</div><div class="cv-sub"><a href="https://www.szu.edu.cn/">Shenzhen University (SZU)</a></div><div class="cv-sub">Supervisor: Prof. <a href="https://tccofwang.github.io/index.html">Hao Wang</a> · Worked closely with Mr. <a href="https://scholar.google.com.hk/citations?user=NlNF6b0AAAAJ&amp;hl=zh-CN">Xiaobao Song</a></div></div></div>
</div>

# 🤝 Service

<div class="cv-list">
  <div class="cv-row"><div class="cv-date">Reviewer</div><div class="cv-body">ICRA 2027 &nbsp;·&nbsp; FMTS @ NeurIPS 2026 &nbsp;·&nbsp; WebST @ WWW 2026</div></div>
</div>

# 🎖 Honors and Awards

<div class="cv-list">
  <div class="cv-row"><div class="cv-date">2025.07</div><div class="cv-body"><strong>Outstanding Graduate</strong>, Shenzhen University</div></div>
  <div class="cv-row"><div class="cv-date">2025.07</div><div class="cv-body"><strong>Graduated with Honors</strong>, Shenzhen University</div></div>
</div>

{% comment %}
Hidden until there is a talk to list. To show it again, remove the comment
tags here and restore "Invited Talks" in _data/navigation.yml.

# 💬 Invited Talks

- 
{% endcomment %}
