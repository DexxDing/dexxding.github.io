---
layout: profile
permalink: /
title: About
redirect_from:
  - /about/
  - /about.html
---

<div class="intro">
  <div class="identity">
    <h1>{{ site.author.name }}</h1>
    <p class="role">{{ site.author.bio }} <span>·</span> {{ site.author.employer }}, {{ site.author.location }}</p>
  </div>
  <div class="portrait">
    <img width="1080" height="824" src="/images/portrait.webp" alt="Dexuan Ding" fetchpriority="high">
  </div>
  <div class="bio">
    <p>I am a PhD student at Macquarie University, supervised by Dr. Yuankai Qi and Prof. Jian Yang. My research lies at the intersection of machine learning and biomedicine, with interests in representation learning, foundation models, and generative modelling.</p>
    <p>My current work spans <strong>medical imaging</strong> and <strong>proteomics</strong>. Broadly, I am interested in developing principled machine learning methods that connect information across biomedical modalities and biological scales, with the long-term goal of advancing disease understanding and biological discovery.</p>
    <p>Outside the lab, I enjoy cooking, playing tennis, and collecting memes.&nbsp;<span aria-hidden="true">🍳&nbsp;🎾&nbsp;🫠</span></p>
    <div class="contact">
      {% include email-button.html icon="envelope" %}
      <a href="{{ site.author.googlescholar | escape }}">
        <svg aria-hidden="true" viewBox="0 0 24 24"><path d="m1 9 11-6 11 6-11 6L1 9zm5 3v5q6 5 12 0v-5m4-2v6"/></svg>
        Google Scholar
      </a>
      <a href="https://www.linkedin.com/in/{{ site.author.linkedin }}">
        <svg aria-hidden="true" viewBox="0 0 24 24" class="linkedin"><path fill="currentColor" fill-rule="evenodd" stroke="none" d="M4 2h16a2 2 0 0 1 2 2v16a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2zm1.4 7.6v9h2.8v-9zm1.4-4.4a1.63 1.63 0 1 0 0 3.26 1.63 1.63 0 0 0 0-3.26zM10 9.6v9h2.8v-4.45c0-1.3.25-2.3 1.72-2.3 1.43 0 1.48 1.1 1.48 2.37v4.38h2.8v-4.95c0-2.5-.56-4.3-3.4-4.3-1.29 0-2.16.68-2.65 1.46V9.6z"/></svg>
        LinkedIn
      </a>
    </div>
  </div>
  <details class="reviewer">
    <summary aria-label="A note from Reviewer #2">
      <img src="/images/reviewer.webp" width="192" height="242" alt="">
    </summary>
    <div class="review-note">
      <span>Reviewer #2</span>
      “Please cite my memes.”
    </div>
  </details>
</div>

<section class="block" id="recent-news">
  <h2>Recent News</h2>
  <ul class="news">
    <li><time datetime="2026-12">Dec 2026</time><div>Our work <a href="/publications/#mvr">Reduce, Then Encode: Multiscale Volumetric Reduction for 2D Foundation Models in Brain MRI</a> has been accepted to <strong>ICLR 2027</strong>!</div></li>
    <li><time datetime="2025-12">Dec 2025</time><div>Our project “Alzheimer’s Disease Progression Prediction via Generative Diffusion Models” received the <strong>NVIDIA Academic Research Grant</strong>!</div></li>
    <li><time datetime="2025-03">Mar 2025</time><div>I will commence my Master of Research (MRes) program at Macquarie University in July 2025.</div></li>
    <li><time datetime="2025-01">Jan 2025</time><div>Our work <a href="/publications/#lego">Learnable Expansion of Graph Operators for Multi-Modal Feature Fusion</a> has been accepted to <strong>ICLR 2025</strong>!</div></li>
  </ul>
</section>

<section class="block" id="education">
  <h2>Education</h2>
  <ul class="entries">
    <li>
      <div><strong>Doctor of Philosophy</strong> in Computer Science<br>Macquarie University</div>
      <span>Oct 2026 – Present</span>
    </li>
    <li>
      <div><strong>Master of Research</strong> in Computer Science and Engineering<br>Macquarie University</div>
      <span>Jul 2025 – Jul 2026</span>
    </li>
    <li>
      <div><strong>Bachelor of Advanced Computing (Honours)</strong> in Machine Learning<br>The Australian National University (ANU)</div>
      <span>Feb 2021 – Dec 2024</span>
    </li>
  </ul>
</section>

<section class="block" id="honours--awards">
  <h2>Honours &amp; Awards</h2>
  <ul class="entries">
    <li>
      <div><strong>NVIDIA Academic Research Grant</strong><br>“Generative AI: Training and Model Development” for the project “Alzheimer’s Disease Progression Prediction via Generative Diffusion Models” (Sole Student Collaborator)</div>
      <span>2025</span>
    </li>
    <li><div><strong>Macquarie University Research Excellence Scholarship</strong></div><span>Jul 2025 – Jul 2029</span></li>
    <li><div><strong>Outstanding Reviewer</strong><br>ACM International Conference on Multimedia (ACM MM)</div><span>2024</span></li>
  </ul>
</section>
