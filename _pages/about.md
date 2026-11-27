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
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}



# About Me

<span class='anchor' id='about-me'></span>
I am a Ph.D. candidate at the <strong>Artificial Intelligence & Machine Learning (U-AIM)</strong> Lab at KAIST (Korea Advanced Institute of Science and Technology), advised by Prof. [Chang D. Yoo](http://sanctusfactory.com/family.php).

My research interests lie at the intersection of generative modeling, computer vision, and multimodal learning. My work spans visual generation and editing, cross-modal generation, and the analysis and enhancement of generative models. I have also explored the interplay between diffusion models and vision-language models (VLMs), as well as post-training methods for multimodal reasoning.

My broader research interest is in advancing generative and multimodal foundation models, with an emphasis on improving their capabilities in generation, understanding, and reasoning.

<!-- 
My research interest includes neural machine translation and computer vision. I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->


# News

<span class='anchor' id='news'></span>

<div id="news-list" markdown="1">

- *Oct. 2026*: &nbsp; Recognized as an __Outstanding Reviewer__ for CVPR 2026.
- *Sep. 2026*: &nbsp; One paper accepted to __NeurIPS 2026__.
- *Jul. 2026*: &nbsp; Became __Lead Project Coordinator__ of the KAIST AX Deep Tech Bridge Center.
- *May 2026*: &nbsp; Recognized as a __Gold Reviewer__ for ICML 2026.
- *May 2026*: &nbsp; One paper accepted to __ICML 2026__ (__Spotlight__).
- *Feb. 2026*: &nbsp; One paper accepted to __CVPR 2026__.
- *Jan. 2026*: &nbsp; One paper accepted to __ICLR 2026__.
- *Jul. 2025*: &nbsp; Started a research internship at __Microsoft Research Asia (MSRA)__, Beijing.
- *Jun. 2025*: &nbsp; Two papers accepted to __ICCV 2025__.
- *May 2025*: &nbsp; One paper accepted to __ICML 2025__ (__Spotlight__).
- *Feb. 2025*: &nbsp; One paper accepted to __CVPR 2025__.
- *Oct. 2024*: &nbsp; __1st place winner__ of the '2nd Seoul National University Bundang Hospital (SNUBH) Datathon'.
- *Jun. 2024*: &nbsp; Two papers accepted to __ECCV 2024__.
- *Apr. 2024*: &nbsp; One paper accepted to the __CVPR 2024 Workshop__ (OpenSUN3D).
- *Jan. 2024*: &nbsp; One paper published in __IEEE Access__.
- *Nov. 2023*: &nbsp; __Best Paper Award__ at the Winter Conference of Korean Artificial Intelligence Association (KAIA).
- *Oct. 2023*: &nbsp; One paper published in __IEEE Access__.
- *Apr. 2023*: &nbsp; One paper published in __IEEE Access__.
- *Feb. 2023*: &nbsp; One paper accepted to __ICASSP 2023__ (__Oral__).
</div>

<!-- Only the 5 most recent news items are shown; older ones fold under the button. Add new items at the top of the list. -->
<button id="news-toggle" class="news-toggle" style="display:none;">Show more ▼</button>

<script>
(function () {
  var N = 5;
  var btn = document.getElementById('news-toggle');
  var older = Array.prototype.slice.call(document.querySelectorAll('#news-list li'), N);
  var open = false;
  if (!btn || older.length === 0) { return; }
  function render() {
    older.forEach(function (li) { li.style.display = open ? '' : 'none'; });
    btn.textContent = open ? 'Show less ▲' : 'Show more ▼';
  }
  btn.style.display = 'inline-block';
  btn.onclick = function () { open = !open; render(); };
  render();
})();
</script>


# Publications 

<span class='anchor' id='publications'></span>

<i class="fas fa-star" style="color:#e6a700;"></i> selected publications &nbsp;·&nbsp; [*] equal contribution


<div class='paper-box'><div class='paper-box-image'><div class="badge">NeurIPS 2026</div><img src='images/neurips2026.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

<i class="fas fa-star" style="color:#e6a700;" title="Selected publication"></i> [**C15**] [**Logit-Conditioned Diffusion Decoding for Frozen Discrete-Token VLMs**](https://arxiv.org/pdf/2603.13389)

<span class="me">**Ji Woo Hong** </span>, Gwanhyeong Koo, Hee Suk Yoon, Eunseop Yoon, SooHwan Eom, Qi Dai, Chong Luo, Chang D. Yoo

*Neural Information Processing Systems (**NeurIPS**), 2026*

[[Project Page]](https://jiwoohong93.github.io/dcdd/)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ICML 2026</div><img src='images/icml2026.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C14**] [**Decomposed On-Policy Distillation for Vision-Language Reasoning: Steering Gradients for Visual Grounding**](https://arxiv.org/pdf/2606.00564)

Hee Suk Yoon, Eunseop Yoon, Jaehyun Jang, SooHwan Eom, <span class="me">**Ji Woo Hong** </span>, Mark A. Hasegawa-Johnson, Qi Dai, Chong Luo, Chang D. Yoo

*International Conference on Machine Learning (**ICML**), 2026, <span class="hl">**Spotlight (536/23918=2.2%)**</span>*

[[code]](https://github.com/hee-suk-yoon/Decomposed_OPD)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">CVPR 2026</div><img src='images/cvpr2026.jpg' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C13**] [**PDCR: Perception-Decomposed Confidence Reward for Vision-Language Reasoning**](https://arxiv.org/pdf/2605.13467)

Hee Suk Yoon, Eunseop Yoon, <span class="me">**Ji Woo Hong** </span>, SooHwan Eom, Gwanhyeong Koo, Mark A. Hasegawa-Johnson, Qi Dai, Chong Luo, Chang D. Yoo

*Computer Vision and Pattern Recognition (**CVPR**), 2026*

[[code]](https://github.com/hee-suk-yoon/PDCR)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ICLR 2026</div><img src='images/iclr2026.jpg' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C12**] [**A Hidden Semantic Bottleneck in Conditional Embeddings of Diffusion Transformers**](https://arxiv.org/pdf/2602.21596)

Trung X. Pham, Kang Zhang, <span class="me">**Ji Woo Hong** </span>, Chang D. Yoo

*International Conference on Learning Representations (**ICLR**), 2026*

[[OpenReview]](https://openreview.net/forum?id=FetaeuGsEs)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ICCV 2025</div><img src='images/iccv2025_1.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C11**] [**Occlusion-robust Stylization for Drawing-based 3D Animation**](https://arxiv.org/pdf/2508.00398)

Sunjae Yoon, Gwanhyeong Koo, Younghwan Lee, <span class="me">**Ji Woo Hong** </span>, Chang D. Yoo

*International Conference on Computer Vision (**ICCV**), 2025*

[[Project Page]](https://dbstjswo505.github.io/Drawing-based-3D-Animation-page/)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ICCV 2025</div><img src='images/iccv2025_2.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C10**] [**TARO: Timestep-Adaptive Representation Alignment with Onset-Aware Conditioning for Synchronized Video-to-Audio Synthesis**](https://arxiv.org/pdf/2504.05684)

Tri Ton, <span class="me">**Ji Woo Hong** </span>, Chang D. Yoo

*International Conference on Computer Vision (**ICCV**), 2025*

[[Project Page]](https://triton99.github.io/taro-site/)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ICML 2025</div><img src='images/icml2025.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C9**] [**FlowDrag: 3D-aware Drag-based Image Editing with Mesh-guided Deformation Vector Flow Fields**](https://arxiv.org/pdf/2507.08285)

Gwanhyeong Koo, Sunjae Yoon, Younghwan Lee, <span class="me">**Ji Woo Hong** </span>, Chang D. Yoo

*International Conference on Machine Learning (**ICML**), 2025, <span class="hl">**Spotlight (313/12107=2.6%)**</span>*

[[Project Page]](https://kookie12.github.io/FlowDrag-Projecct-Page/)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">CVPR 2025</div><img src='images/cvpr2025.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

<i class="fas fa-star" style="color:#e6a700;" title="Selected publication"></i> [**C8**] [**ITA-MDT:Image-Timestep-Adaptive Masked Diffusion Transformer Framework for Image-Based Virtual Try-On**](https://arxiv.org/pdf/2503.20418)

<span class="me">**Ji Woo Hong** </span>, Tri Ton, Trung X. Pham, Gwanhyeong Koo, Sunjae Yoon, Chang D. Yoo

*Computer Vision and Pattern Recognition (**CVPR**), 2025*

[[Project Page]](https://jiwoohong93.github.io/ita-mdt/)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ECCV 2024</div><img src='images/eccv2024_1.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">


[**C7**] [**Dilutional Noise Initialization for Dilution Video Editing**](https://arxiv.org/abs/2409.13037v1)

Sunjae Yoon, Gwanhyeong Koo, <span class="me">**Ji Woo Hong** </span>, and Chang D. Yoo

*European Conference on Computer Vision (**ECCV**), 2024*

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="badge">ECCV 2024</div><img src='images/eccv2024_2.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">


[**C6**] [**FlexiEdit: Frequency-Aware Latent Refinement for Enhanced Non-Rigid Editing**](https://arxiv.org/abs/2407.17850)

Gwanhyeong Koo, Sunjae Yoon, <span class="me">**Ji Woo Hong** </span>, and Chang D. Yoo

*European Conference on Computer Vision (**ECCV**), 2024*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">CVPRW 2024</div><img src='images/cvprw2024.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C5**] [**Zero-shot Dual-Path Integration Framework for Open-Vocabulary 3D Instance Segmentation**](https://arxiv.org/pdf/2408.08591)

Tri Ton *, <span class="me">**Ji Woo Hong** </span> *, SooHwan Eom, Jun Yeop Shim, Junyeong Kim, and Chang D. Yoo. 

*Computer Vision and Pattern Recognition Workshop (OpenSUN3D: 2nd Workshop on Open-Vocabulary 3D Scene Understanding) (**CVPRW**), 2024*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">Access 2024</div><img src='images/access2024.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**J5**] [**Causal Localization Network for Radar Human Localization with micro-Doppler signature**](https://ieeexplore.ieee.org/document/10387441)

Sunjae Yoon Gwanhyeong Koo, Jun Yeop Shim, Soohwan Eom, <span class="me">**Ji Woo Hong** </span>, Chang D. Yoo

*IEEE Access, 2024*

[[code]](https://github.com/dbstjswo505/CLNet)

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ICASSP 2023</div><img src='images/icassp2023.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C4**] [**Counterfactual Two-stage Debiasing Network for Video Corpus Moment Retrieval**](https://ieeexplore.ieee.org/document/10095182)

Sunjae Yoon, <span class="me">**Ji Woo Hong** </span>, SooHwan Eom, Hee Suk Yoon, Eunseop Yoon, Daehyeok Kim, Junyeong Kim, Chanwoo Kim, and Chang D. Yoo

*The International Conference on Acoustics, Speech and Signal Processing (**ICASSP**), 2023, <span class="hl">**Oral**</span>*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">Access 2023</div><img src='images/access2023_2.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**J4**] [**Self-Supervised Visual Representation Learning via Residual Momentum**](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10287941)

Trung X. Pham, Axi Niu, Zhang Kang, Tee Joshua Tian Jin, <span class="me">**Ji Woo Hong** </span>, and Chang D. Yoo. 

*IEEE Access, 2023*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">Access 2023</div><img src='images/access2023_1.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**J3**] [**Joint Path Alignment Framework for 3D Human Pose and Shape Estimation from Video**](https://ieeexplore.ieee.org/document/10109716)

<span class="me">**Ji Woo Hong** </span>, Sunjae Yoon, Junyeong Kim, and Chang D. Yoo  

*IEEE Access, 2023*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ECCV 2022</div><img src='images/eccv2022.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C3**] [**Selective Query-guided Debiasing for Video Corpus Moment Retrieval**](https://arxiv.org/pdf/2210.08714.pdf) 

[[code]](https://github.com/dbstjswo505/SQuiDNet)

Sunjae Yoon, <span class="me">**Ji Woo Hong** </span>, Eunseop Yoon, Dahyun Kim , Junyeong Kim, Hee Suk Yoon, and Chang D. Yoo

*European Conference on Computer Vision (**ECCV**), 2022*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ICASSP 2022</div><img src='images/icassp2022.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C2**] [**SEMANTIC ASSOCIATION NETWORK FOR VIDEO CORPUS MOMENT RETRIEVAL**](https://ieeexplore.ieee.org/document/9747523) 

Dahyun Kim *, Sunjae Yoon *, <span class="me">**Ji Woo Hong** </span>, and Chang D. Yoo

*The International Conference on Acoustics, Speech and Signal Processing (**ICASSP**), 2022. <span class="hl">**Oral**</span>*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">Sensors 2022</div><img src='images/sensors2022_2.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**J2**] [**CE-BART: Cause-and-Effect BART for Visual Comonsense Generation**](https://www.mdpi.com/1424-8220/22/23/9399)

Junyeong Kim, <span class="me">**Ji Woo Hong** </span>, Sunjae Yoon, and Chang D. Yoo  

*MDPI Sensors, 2022*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">Sensors 2022</div><img src='images/sensors2022_1.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**J1**] [**Dual-Scale Doppler Attention for Human Identification**](https://www.mdpi.com/1424-8220/22/17/6363) 

[[code]](https://github.com/dbstjswo505/DSDA)

Sunjae Yoon, Dahyun Kim, <span class="me">**Ji Woo Hong** </span>, and Chang D. Yoo

*MDPI Sensors, 2022*

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div class="badge">ICIP 2021</div><img src='images/icip2021.png' alt="sym" width="100%"></div>
<div class='paper-box-text' markdown="1">

[**C1**] [**WEAKLY-SUPERVISED MOMENT RETRIEVAL NETWORK FOR VIDEO CORPUS MOMENT RETRIEVAL**](https://ieeexplore.ieee.org/document/9506218) 

[[code]](https://github.com/dbstjswo505/WMRN)

Sunjae Yoon *, Dahyun Kim *, <span class="me">**Ji Woo Hong** </span> , Junyeong Kim, Kookhoi Kim and Chang D. Yoo

*International Conference on Image Processing (**ICIP**), 2021*

</div>
</div>



# Work Experience

<span class='anchor' id='work-experience'></span>

<div style="display:flex; align-items:center; flex-wrap:wrap; padding:1em 0;">
<div style="flex:0 0 90px; display:flex; justify-content:center;">
<img src='images/microsoft.svg' alt="Microsoft" style="width:52px;">
</div>
<div style="flex:1; padding-left:1em; min-width:240px;" markdown="1">

**Research Intern** @ [Microsoft Research Asia (MSRA)](https://www.microsoft.com/en-us/research/lab/microsoft-research-asia/) — Visual Computing Group

<span class="muted">*Jul. 2025 - Dec. 2025 · Beijing, China*</span>

Advisors: [Chong Luo](https://www.microsoft.com/en-us/research/people/cluo/) and [Qi Dai](https://www.microsoft.com/en-us/research/people/qid)

</div>
</div>


# Awards

<span class='anchor' id='awards'></span>

- *Oct. 2026* CVPR 2026 Outstanding Reviewer.
- *May 2026* ICML 2026 Gold Reviewer.
- *Oct. 2024* 1st place winner of the '2nd Seoul National University Bundang Hospital (SNUBH) Datathon.'
- *Nov. 2023* Winner of Best Paper Award, Winter Conference of Korean Artificial Intelligence Association (KAIA). 


# Educations

<span class='anchor' id='educations'></span>

__Korea Advanced Institute of Science and Technology (KAIST)__

- *Now* : __Ph.D. candidate__ in Electrical Engineering (Artificial Intelligence & Machine Learning).

&emsp;&emsp;&emsp;Advisor: Prof. Chang D. Yoo

- *Aug. 2022* : __M.S.__ in Robotics Program (Artificial Intelligence & Machine Learning).

&emsp;&emsp;&emsp;Thesis: "Temporal Procrustes Alignment Framework for 3D Human Pose and Shape Estimation from Video"

&emsp;&emsp;&emsp;Advisor: Prof. Chang D. Yoo


__Michigan State University (MSU)__

- *May 2019* : __B.S.__ in Mechanical Engineering, minor in Computer Science.



# Projects

<span class='anchor' id='projects'></span>

- __KAIST AX Deep Tech Bridge Center (Lead Project Coordinator)__

&emsp;&emsp;&emsp;IITP grant funded by the Korea Government (MSIT): *Jul. 2026 - present*


- __Development and Study of AI Technologies to Inexpensively Conform to Evolving Policy on Ethics (Lead Project Coordinator)__

&emsp;&emsp;&emsp;IITP grant funded by the Korea Government (MSIT): *Mar. 2022 - Dec. 2026*


- __Development of framework for analyzing, detecting, mitigating of bias in AI model and training data (Lead Project Coordinator)__

&emsp;&emsp;&emsp; IITP grant funded by the Korea Government (MSIT): *Jan. 2021 – Dec. 2022*


# Reviewer

<span class='anchor' id='reviewer'></span>

- __Conference on Computer Vision and Pattern Recognition (CVPR)__: *2025, 2026*
- __International Conference on Computer Vision (ICCV)__: *2025*
- __European Conference on Computer Vision (ECCV)__: *2024*
- __Conference on Neural Information Processing Systems (NeurIPS)__: *2026*
- __International Conference on Machine Learning (ICML)__: *2026*
- __International Conference on Acoustics, Speech & Signal Processing (ICASSP)__: *2023, 2024*

# Teaching Assistant

<span class='anchor' id='teaching-assistant'></span>

- __Statistical Learning Theory__: *2024 Spring, 2024 Fall*
- __Introduction to Machine Learning__: *2023 Fall*
- __Signals and Systems__: *2022 Fall, 2023 Spring*
- __Seongnam-KAIST Next Generation ICT Research Center. EE Co-op+ Joint Research Program__: *2023 Fall, 2024 Spring, 2024 Fall*

<!-- # Internships
- *2025.7 - 2025.12*, Microsoft Research Asia (MSRA), Shanghai.
&emsp;&emsp;&emsp;Mentor: Chong Luo -->
