---
title: "Kaiyuan Zhang | 张开渊"
aliases:
    - "/about/"
menu:
    main:
        name: "Home"
        weight: 1
        params:
            icon: home
---

<div class="profile-links">
  <a class="profile-link profile-link--primary" href="/cv/Kaiyuan_Zhang_CV.pdf" target="_blank" rel="noopener">CV (PDF)</a>
  <a class="profile-link" href="https://github.com/zhangkaiyuan007" target="_blank" rel="noopener">GitHub</a>
  <a class="profile-link" href="/blog/">Blog</a>
  <a class="profile-link" href="mailto:zhangkaiyuan288@gmail.com">zhangkaiyuan288@gmail.com</a>
</div>

I am a junior Computer Science undergraduate at Southwest Jiaotong University and a research intern in the [PAIRS Lab](https://pairslab.github.io/) at HKUST(GZ), advised by [Prof. Fangqiang Ding](https://toytiny.github.io/). Earlier in my undergraduate years, I led the vision group of the Helios RoboMaster team, building SLAM and navigation for our autonomous sentry robot. In summer 2026, I interned at Galbot as an Embodied Algorithm Ecosystem Engineer and began working on robot learning.

My research focuses on how foundation models perceive, reason about, and act in the physical world in closed loop. Currently, I study when robot policies actually follow conditioning signals and how egocentric human video, gaze, and narration can supervise closed-loop VLM-to-motor interfaces without eye tracking at test time.

Looking ahead, I am interested in scaling closed-loop human-data interfaces to real-world robot manipulation, co-designing physical reflexes and contact event memory when foundation models reason more slowly than physical interaction, and enabling language models to continuously understand real-world environments.

## Research Experience
<div class="resume-item">
  <div class="resume-header">
    <strong>The Hong Kong University of Science and Technology (Guangzhou)</strong>
    <span class="resume-subheader">Summer 2026 – Present</span>
  </div>
  <div class="resume-subheader">
    <span>Research Intern, <a href="https://pairslab.github.io/" target="_blank" rel="noopener">PAIRS Lab</a>, advised by <a href="https://toytiny.github.io/" target="_blank" rel="noopener">Prof. Fangqiang Ding</a></span>
    <span>Guangzhou, China</span>
  </div>
  <ul class="resume-bullets">
    <li>Studied how fine-tuned robot policies use visual prompts via counterfactual evaluation in LIBERO-Object, RoboTwin 2.0, and on a real ARX X5 arm.</li>
    <li>Built a gaze-supervised, closed-loop VLM-to-motor interface pretrained on egocentric human videos (HD-EPIC) for multi-step instruction following.</li>
  </ul>
</div>

## Publications
<p class="paper-legend"><sup>*</sup> Equal contribution &nbsp;&middot;&nbsp; <sup>&dagger;</sup> Corresponding author</p>

<div class="paper">
  <div class="paper-body">
    <div class="paper-title">Deictic Policy: Learning Closed-Loop Instruction Grounding from Human Gaze</div>
    <div class="paper-authors"><strong>Kaiyuan Zhang</strong><sup>*</sup>, Yinuo Chen<sup>*</sup>, Yu Han, Fangqiang Ding</div>
    <div class="paper-desc"><span class="paper-venue paper-venue--review">Under Review</span></div>
    <div class="paper-summary">Pretrains a VLM pointer and 2D grounding head on narrated human-gaze videos so a text-free controller generalizes from 1–4 step demonstrations to unseen 12-step plans without eye tracking at test time.</div>
  </div>
</div>

<div class="paper">
  <div class="paper-body">
    <div class="paper-title">Making Visual Prompts Matter: Exploring Their Use in Robot Policy Fine-Tuning</div>
    <div class="paper-authors"><strong>Kaiyuan Zhang</strong><sup>*</sup>, Yu Han<sup>*</sup>, Yinuo Chen, Gen Li, Fangqiang Ding</div>
    <div class="paper-desc"><span class="paper-venue paper-venue--review">Under Review</span></div>
    <div class="paper-summary">Introduces counterfactual prompt evaluation across four policy families in simulation and on a real ARX X5 arm, showing that training demonstrations shape whether a policy ignores visual prompts, follows position, or grounds appearance.</div>
  </div>
</div>

<div class="paper">
  <div class="paper-body">
    <div class="paper-title">Cost-Efficient Mapping of Stateful Agentic AI Workflows in AI-Tool-Enabled Networks</div>
    <div class="paper-authors"><strong>Kaiyuan Zhang</strong>, Danyang Zheng<sup>&dagger;</sup>, Chao Wang, Chengzong Peng, Xiaojun Cao, Fei Teng</div>
    <div class="paper-desc"><span class="paper-venue">IEEE Global Communications Conference (GLOBECOM), 2026</span></div>
  </div>
</div>

## Industry Experience
<div class="resume-item resume-entry">
  <img class="resume-logo" src="/img/galbot.svg" alt="Galbot">
  <div class="resume-entry-body">
    <div class="resume-header">
      <strong>Galbot</strong>
      <span class="resume-subheader">Jun. – Sep. 2026</span>
    </div>
    <div class="resume-subheader">
      <span>Embodied Algorithm Ecosystem Engineer Intern</span>
      <span>Shenzhen, China</span>
    </div>
    <div class="resume-detail">Built the IOAI competition baseline, collected real-robot demonstrations, and fine-tuned &pi;<sub>0.5</sub>.</div>
  </div>
</div>

## Selected Projects
<div class="resume-item">
  <div class="resume-header">
    <strong class="resume-title">
      <a href="https://github.com/zhangkaiyuan007/neupan_cpp" target="_blank" rel="noopener">neupan_cpp</a>
      <img src="https://img.shields.io/github/stars/zhangkaiyuan007/neupan_cpp" alt="stars">
    </strong>
    <span class="resume-subheader">Jun. 2026</span>
  </div>
  <div class="resume-detail">Optimized C++ and ROS 2 implementation of NeuPAN with no PyTorch or cvxpy at runtime, reducing peak memory from 386 MB to 9 MB and planning time from 7.9 ms to 2.3 ms per frame on an Intel NUC.</div>
</div>

<div class="resume-item">
  <div class="resume-header">
    <strong>Helios RoboMaster Team</strong>
    <span class="resume-subheader">2024 – Present</span>
  </div>
  <div class="resume-detail">Vision group lead at Southwest Jiaotong University; integrated SLAM, motion planning, and decision-making on the team's autonomous sentry robot.</div>
</div>

## Education
<div class="resume-item">
  <div class="resume-header">
    <strong>Southwest Jiaotong University</strong>
    <span class="resume-subheader">2024 – 2028 (expected)</span>
  </div>
  <div class="resume-subheader">
    <span>B.Sc. in Computer Science</span>
    <span>Chengdu, China</span>
  </div>
</div>

## Honors & Awards
<div class="resume-item">
  <div class="award-row">
    <span>Robotac AIROBOTIC Innovation Challenge</span>
    <strong class="award-prize">National First Prize</strong>
    <span>Aug. 2026</span>
  </div>

  <div class="award-row">
    <span>RoboMaster University League Competition</span>
    <strong class="award-prize">National First Prize</strong>
    <span>Apr. 2026</span>
  </div>

  <div class="award-row">
    <span>RoboMaster University Championship Competition</span>
    <strong class="award-prize">National Third Prize</strong>
    <span>Aug. 2025</span>
  </div>

  <div class="award-row">
    <span>15th MathorCup Mathematics Application Challenge</span>
    <strong class="award-prize">National Second Prize</strong>
    <span>Jun. 2025</span>
  </div>

  <div class="award-row">
    <span>Southwest Jiaotong University Mingcheng Award</span>
    <strong class="award-prize">-</strong>
    <span>Jun. 2025</span>
  </div>

  <div class="award-row">
    <span>National University Student Mathematical Modeling</span>
    <strong class="award-prize">Sichuan Province Second Prize</strong>
    <span>Aug. 2025</span>
  </div>
</div>
