---
layout: default
title: Home
permalink: /
---

<div class="intro">
  <div class="intro-header">
    {% if site.author.avatar %}
    <img class="avatar" src="{{ site.author.avatar | relative_url }}" alt="Portrait of {{ site.author.name }}" width="120" height="120" decoding="async">
    {% endif %}
    <div class="intro-copy">
      <p class="meta-line">signal processing / conservation tech / embedded systems </p>
      <h1>Stefano Ciapponi</h1>
      <p class="lead">I build end-to-end signal processing systems for resource-constrained devices, with a focus on bioacoustics, embedded audio, and efficient neural inference.</p>
    </div>
  </div>
  <p class="prose">I am a Signal Processing Researcher at Fondazione Bruno Kessler (FBK) and a PhD candidate at the University of Trento. My work sits between algorithm design and deployment: models, DSP, and systems that need to run in the field.</p>
  <p class="inline-links">
    <a href="mailto:{{ site.author.email }}">email</a>
    <a href="{{ site.author.github }}">github</a>
    <a href="{{ site.author.linkedin }}">linkedin</a>
  </p>
</div>

## current roles

<ul class="plain-list">
  <li><span class="muted">FBK</span> — Signal Processing Researcher</li>
  <li><span class="muted">University of Trento</span> — PhD Candidate, Electrical and Computer Engineering</li>
  <li><span class="muted">University of Trento</span> — Teaching Assistant, Introduction to Computer Programming (C++) and Computer Architectures</li>
</ul>

## research focus

<div class="prose">
  <p>Algorithm-system co-design for temporal signals on edge hardware. Current work includes on-device bioacoustic monitoring, neural audio codec evaluation for low-resource pipelines, and compact neural vocoders for embedded speech synthesis.</p>
</div>

## selected work

<div class="entry-list">
  <article class="entry">
    <p class="entry-meta">2025 / conservation technology / ICASSP 2026</p>
    <h3><a href="https://arxiv.org/abs/2509.20103">WrenNet: Enabling Multi-Species Bird Classification on Low-Power Bioacoustic Loggers</a></h3>
    <p>Species-aware bird classification for resource-constrained acoustic monitoring devices, with a semi-learnable DDSP frequency-warping front end and deployment-oriented efficiency constraints.</p>
    <p class="entry-links">
      <a href="https://arxiv.org/abs/2509.20103">paper</a>
      <a href="https://github.com/wren-framework/wrennet">code</a>
      <a href="{{ '/projects/#wrennet' | relative_url }}">notes</a>
    </p>
  </article>

  <article class="entry">
    <p class="entry-meta">2025 / human-centered audio / EUSIPCO 2025</p>
    <h3><a href="https://ieeexplore.ieee.org/document/11226634">Exploiting Neural Audio Codecs</a></h3>
    <p>Evaluation of neural audio codecs for edge-to-gateway compression, with real-time operation on Raspberry Pi 3B+ and downstream intent classification / ASR tasks.</p>
    <p class="entry-links">
      <a href="https://ieeexplore.ieee.org/document/11226634">paper</a>
      <a href="https://github.com/Exploiting-NACs">code</a>
      <a href="{{ '/projects/#nacs' | relative_url }}">notes</a>
    </p>
  </article>

  <article class="entry">
    <p class="entry-meta">2023 / embedded audio</p>
    <h3><a href="{{ '/tinyvocos-companion/' | relative_url }}">TinyVOCOS: Neural Vocoders on MCUs</a></h3>
    <p>A compact neural vocoder architecture for microcontroller deployment, exploring quality and resource trade-offs for edge speech synthesis.</p>
    <p class="entry-links">
      <a href="https://ieeexplore.ieee.org/document/10704173">paper</a>
      <a href="{{ '/tinyvocos-companion/' | relative_url }}">project page</a>
    </p>
  </article>
</div>

## education

<ul class="plain-list">
  <li><span class="muted">2023–2026</span> — PhD, Electrical and Computer Engineering, University of Trento</li>
  <li><span class="muted">2021–2023</span> — MS, Information and Computer Engineering, University of Bologna</li>
  <li><span class="muted">2018–2021</span> — BS, Computer Science, University of Milano-Bicocca</li>
</ul>
