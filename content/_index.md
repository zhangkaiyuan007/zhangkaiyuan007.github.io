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

My research focuses on how foundation models perceive, reason about, and act in the physical world. So far, I have studied a recurring gap in robot learning: conditioning a policy on instructions or visual cues does not guarantee the policy utilizes them, as higher benchmark scores often mask shortcut behavior. My work diagnoses how fine-tuned policies actually use conditioning signals, shows how training data shapes information utilization, and uses human data to build cleaner interfaces connecting high-level reasoning to motor control across multi-step tasks.

Looking ahead, I am interested in designing interfaces that connect foundation-model reasoning and human signals to robot control, co-designing multi-sensory robot hardware and real-time interfaces tailored to foundation-model agents, and building interactive agents that continuously perceive and understand everyday human environments.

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
    <li>Conduct research on instruction grounding, visual prompting, and learning from human data for robot manipulation, leading two first-author manuscripts currently under review.</li>
    <li>Built the lab's 100 Hz PICO 4 Pro VR teleoperation and data-collection system (<strong>pico-tele</strong>) for bimanual ARX X5 arms, with decoupled multi-camera recording, automated episode quality checks, and direct export to LeRobot.</li>
  </ul>
</div>

## Publications
<p class="paper-legend"><sup>*</sup> Equal contribution &nbsp;&middot;&nbsp; <sup>&dagger;</sup> Corresponding author</p>

<div class="paper">
  <div class="paper-media">
    <video autoplay loop muted playsinline preload="metadata" poster="/media/teaser_deictic.jpg">
      <source src="/media/teaser_deictic.mp4" type="video/mp4">
    </video>
  </div>
  <div class="paper-body">
    <div class="paper-title">Deictic Policy: Learning Closed-Loop Instruction Grounding from Human Gaze</div>
    <div class="paper-authors"><strong>Kaiyuan Zhang</strong><sup>*</sup>, Yinuo Chen<sup>*</sup>, Yu Han, Fangqiang Ding<sup>&dagger;</sup></div>
    <div class="paper-desc"><span class="paper-venue paper-venue--review">Under Review</span></div>
    <div class="paper-summary">Replaces raw text conditioning in control with a visual interface: a pretrained VLM tracks the active step and predicts a 2D target map, supervised by egocentric human gaze videos and robot demonstrations with operator gaze, allowing short-horizon policies to generalize to longer, unseen multi-step instructions without test-time gaze.</div>
  </div>
</div>

<div class="paper">
  <div class="paper-media">
    <video autoplay loop muted playsinline preload="metadata" poster="/media/teaser_prompts.jpg">
      <source src="/media/teaser_prompts.mp4" type="video/mp4">
    </video>
  </div>
  <div class="paper-body">
    <div class="paper-title">Making Visual Prompts Matter: Exploring Their Use in Robot Policy Fine-Tuning</div>
    <div class="paper-authors"><strong>Kaiyuan Zhang</strong><sup>*</sup>, Yu Han<sup>*</sup>, Yinuo Chen, Gen Li, Fangqiang Ding<sup>&dagger;</sup></div>
    <div class="paper-desc"><span class="paper-venue paper-venue--review">Under Review</span></div>
    <div class="paper-summary">Conditioning a robot policy on a visual prompt does not guarantee the policy utilizes it, and higher success rates often mask shortcut behavior. Through counterfactual tests in simulation and on a real arm, we show how training data governs whether policies ignore prompts, follow locations, or ground appearance, calling attention to verifying and shaping information utilization over stacking new methods.</div>
  </div>
</div>

<div class="paper">
  <div class="paper-media paper-media--light">
    <img src="/media/teaser_globecom.png" alt="Stateful agentic workflow mapping overview" loading="lazy">
  </div>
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
    <ul class="resume-bullets">
      <li>Contributed to the Galbot developer kit and debugged issues in the mapping module on the Galbot G1 robot.</li>
      <li>Built competition baseline implementations and task scenario packages (IOAI).</li>
    </ul>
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
    <strong>helios_navi</strong>
    <span class="resume-subheader">2024 – Present</span>
  </div>
  <div class="resume-detail">Full ROS 2 navigation, mapping, decision-making, and software-in-the-loop simulation stack for the Helios RoboMaster autonomous sentry robot (vision group lead at Southwest Jiaotong University).</div>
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
