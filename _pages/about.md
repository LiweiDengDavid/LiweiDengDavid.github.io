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

My research interests include **Recommendation System** and **Time Series Forecasting**. <a href="{{ site.author.googlescholar }}"><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=google-scholar&label=Cited%20by&labelColor=f6f6f6&color=9cf&style=flat&logoColor=blue" alt="Cited by" style="vertical-align: middle;"></a>

​	

# 🔥 News

<div class="news-ticker" role="region" aria-label="Latest news" tabindex="0">
  <div class="news-ticker__track">
    <ul class="news-ticker__list">
      <li class="news-ticker__item"><strong class="news-ticker__date">2026.12.16</strong><span>🎉🎉 Our paper “Content Depth Matters in Short-Video Recommendation: Rethinking the Attention Economy” has been accepted by <strong>ICLR 2027</strong>! See you in California 🌴!</span></li>
      <li class="news-ticker__item"><strong class="news-ticker__date">2026.08.28</strong><span>🎉🎉 RuiJun Boss 🐨 and I got together 👫💕.</span></li>
      <li class="news-ticker__item"><strong class="news-ticker__date">2026.04.22</strong><span>🎉🎉 My Google Scholar citations have reached <strong>100</strong>! Thanks to all the researchers for their interest in our work.</span></li>
      <li class="news-ticker__item"><strong class="news-ticker__date">2026.04.08</strong><span>🎉🎉 I was excited to join AAII at the UTS as a Ph.D. student! Looking forward to an exciting research journey!</span></li>
      <li class="news-ticker__item"><strong class="news-ticker__date">2026.01.15</strong><span>🎉🎉 I was granted my student <strong>visa</strong> and will commence my PhD studies at the UTS in April 2026.</span></li>
      <li class="news-ticker__item"><strong class="news-ticker__date">2025.07.01</strong><span>🎉🎉 I graduated from Shenzhen University with an <strong>Honors Degree</strong> and received the <strong>Outstanding Graduate Award</strong>.</span></li>
      <li class="news-ticker__item"><strong class="news-ticker__date">2025.02.22</strong><span>🎉🎉 I received my <strong>first citation</strong> on Google Scholar.</span></li>
      <li class="news-ticker__item"><strong class="news-ticker__date">2021.09.01</strong><span>🎉🎉 I began my undergraduate studies at Shenzhen University (SZU).</span></li>
    </ul>
  </div>
</div>

# 📝 Publications 

\* equal contribution; <sup>&dagger;</sup> Corresponding author

## Recommender System

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2027</div><img src='./images/papers/SCOPE-Bench-cover.jpg' alt="sym" width="600" height="600"></div></div>
<div class='paper-box-text' markdown="1">

**Liwei Deng**, Jing Jiang, Zhiwei Li<sup>&dagger;</sup>, Yang Wang, Guodong Long. “Content Depth Matters in Short-Video Recommendation: Rethinking the Attention Economy” accepted by *International Conference on Learning Representations* (ICLR) [Project](https://liweidengdavid.github.io/SCOPE-Bench/) [PDF](https://arxiv.org/abs/2608.13990) [Code](https://github.com/LiweiDengDavid/SCOPE-Bench)

</div>
</div>

*Under Review:*

- **Liwei Deng**, Jing Jiang, Zhiwei Li<sup>&dagger;</sup>, Allison Clarke, Qinghua Lu, Guodong Long. “RecTaste-Bench: Do Short-Video Recommenders Have Good Taste?”

## Intelligent Transportation

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TII 2026</div><img src='./images/papers/STD2Vformer.png' alt="sym" width="600" height="600"></div></div>
<div class='paper-box-text' markdown="1">
**Liwei Deng**, Hao Wang<sup>&dagger;</sup>, et al., "STD2Vformer: A Free-Form Spatiotemporal Forecasting Model," published by *IEEE Transactions on Industrial Informatics* (TII) [Project](https://github.com/LiweiDengDavid/STD2Vformer) [PDF](https://ieeexplore.ieee.org/document/11417930)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TNNLS 2025</div><img src='./images/papers/D2Vformer.png' alt="sym" width="600" height="600"></div></div>
<div class='paper-box-text' markdown="1">

Xiaobao Song, Hao Wang<sup>&dagger;</sup>, **Liwei Deng**, et al.,"D2Vformer: A Flexible Time Series Prediction Model Based on Time Position Embedding"  published by *IEEE Transactions on Neural Networks and Learning Systems* (TNNLS)  [Project](https://github.com/TeamofHaoWang/D2Vformer) [PDF](https://ieeexplore.ieee.org/document/11277393) [中文解读](https://mp.weixin.qq.com/s/6v5dryjE4lk4nlFWeMz-JA)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">RA-L 2025 & ICRA 2026</div><img src='./images/papers/SAC-GRU.png' alt="sym" width="600" height="600"></div></div>
<div class='paper-box-text' markdown="1">

Shiyao Zhang, **Liwei Deng**, Shuyu Zhang<sup>&dagger;</sup>, Weijie Yuan<sup>&dagger;</sup>, and Hong Zhang, "Unveiling Uncertainty-Aware Autonomous Cooperative Learning Based Planning Strategy" published by *IEEE Robotics and Automation Letters* (RA-L) [PDF](https://ieeexplore.ieee.org/document/11204522)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Artificial Intelligence Review 2024</div><img src='./images/papers/Time Series Survey.png' alt="survey" width="600" height="600"></div></div>
<div class='paper-box-text' markdown="1">

Xiaobao Song, **Liwei Deng**, Hao Wang<sup>&dagger;</sup> and et al. "Deep Learning-based Time Series Forecasting" published by *Artificial Intelligence Review*  [Project](https://github.com/TCCofWANG/Deep-Learning-based-Time-Series-Forecasting) <span style="display: inline-flex; align-items: center; gap: 4px; white-space: nowrap;"><a href="https://doi.org/10.1007/s10462-024-10989-8">PDF</a><a href="https://scholar.google.com/citations?view_op=view_citation&amp;hl=en&amp;user=KFB6PKcAAAAJ&amp;citation_for_view=KFB6PKcAAAAJ:u-x6o8ySG0sC"><img class="show_paper_citations" data-paper-id="KFB6PKcAAAAJ:u-x6o8ySG0sC" alt="Google Scholar citations" style="display: none; vertical-align: middle;"></a></span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">计算机工程与应用 2024</div><img src='./images/papers/DeepTD-LSP.png' alt="sym" width="600" height="600"></div></div>
<div class='paper-box-text' markdown="1">

宋晓宝，**邓力玮**，王浩<sup>&dagger;</sup>等人 "基于深度学习和时序拆解的长期时序预测模型" published by *计算机工程与应用* (北大核心) [Project](https://github.com/TCCofWANG/Deep_Time_Series) [PDF](http://cea.ceaj.org/CN/10.3778/j.issn.1002-8331.2408-0176)

</div>
</div>

*Under Review:*

- **Liwei Deng**\*, Qingxiang Liu<sup>\* &dagger;</sup>, Xinhe Niu, Shengchao Chen, Sheng Sun, Yuankai Wu, Guodong Long, Yuxuan Liang<sup>&dagger;</sup>.“Discrete Prototypical Memories for Federated Time Series Foundation Models” [Project](https://github.com/LiweiDengDavid/FeDPM) [PDF](https://arxiv.org/abs/2604.04475)
- Xiaobao Song, Dong Wang, **Liwei Deng**, …, Hao Wang<sup>&dagger;</sup>. “PISDNet: Prototype-Informed State Decoupling Network for Inductive Spatio-Temporal Forecasting With Dynamic Unobserved Nodes” under review at *IEEE Transactions on Industrial Informatics* (TII).
- **Liwei Deng**, Hao Wang<sup>&dagger;</sup> and et al.“Patch Attention Based Adaptive Multihead Graph Convolutional Networks for Traffic Flow Forecasting” submitted to *IEEE Transactions on Artificial Intelligence* (TAI) [Project](https://github.com/LiweiDengDavid/PA2MGCN)



# 📖 Educations

<table style="border-collapse: collapse; border: none;">
  <tr>
    <td style="border: none; vertical-align: middle;">
      <img src="./images/school/UTS.png" alt="UTS logo" style="width:200px; vertical-align: middle;">
    </td>
    <td style="border: none; vertical-align: middle;">
      University of Technology Sydney (UTS) <br>
      <a href="https://www.uts.edu.au/research/centres/australian-artificial-intelligence-institute">Australian Artificial Intelligence Institute (AAII)</a> <br>
      PhD. Student, supervised by <a href="https://guodonglong.github.io/">Prof. Guodong Long</a>. <br>
      <i>2026.04 - Present</i>
    </td>
  </tr>
  <tr>
    <td style="border: none; vertical-align: middle;">
      <img src="./images/school/SZU.png" alt="SZU logo" style="width:200px; vertical-align: middle;">
    </td>
    <td style="border: none; vertical-align: middle;">
      Shenzhen University (SZU) <br>
      <a href="https://ceie.szu.edu.cn/">College of Electronics and Information Engineering</a> <br>
      Graduated with <b>Honors Degree</b> and Awarded <b>Outstanding Graduate Honor</b> of SZU <br>
      <i>2021.09 - 2025.07</i>
    </td>
  </tr>
</table>


# 💻 Internships

- *2025.10 - 2026.04*, **Research Assistant**, [The Hong Kong University of Science and Technology (Guangzhou)](https://www.hkust-gz.edu.cn/)
  - Supervised by Prof. [Yuxuan Liang](https://yuxuanliang.com/), and worked closely with Dr. [Qingxiang Liu](https://scholar.google.com/citations?user=f1_Rw48AAAAJ&hl=zh-CN).

- *2025.05 - 2025.09*, **Research Intern**, [China Southern Power Grid Co., Ltd](https://www.csg.cn/) & [Great Bay University (GBU)](https://www.gbu.edu.cn/)
  - Supervised by Prof. [Kaixuan Qiu](https://www.gbu.edu.cn/detail/article/910), Prof. [Shiyao Zhang](https://jasonzhangs001.github.io/shiyaozhang/), and Prof. [Guanhua Chen](https://ghchen.me/).
  - Topic: RAG system and LLM application development.

- *2024.09 - 2025.09*, **Visiting Student**, [Great Bay University](https://www.gbu.edu.cn/)
  - Supervised by Prof. [Shiyao Zhang](https://jasonzhangs001.github.io/shiyaozhang/), and worked closely with Dr. [Shuyu Zhang](https://lionelsy.github.io/).

- *2022.09 - 2025.01*, **Research Assistant**, [Shenzhen University](https://www.szu.edu.cn/)
  - Supervised by Prof. [Hao Wang](https://tccofwang.github.io/index.html), and worked closely with Mr. [Xiaobao Song](https://scholar.google.com.hk/citations?user=NlNF6b0AAAAJ&hl=zh-CN).


# 🤝 Service

**Reviewer**

- **ICRA 2027**
- **NeurIPS 2026 @ FMTS**
- **WWW 2026 @ WebST**

# 🎖 Honors and Awards

- *2025.07*, **Outstanding Graduate**, Shenzhen University
- *2025.07*, **Graduated with Honors**, Shenzhen University

# 💬 Invited Talks

- 
