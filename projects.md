---
layout: default
title: Projects
permalink: /projects/
---

<div class="page-intro">
  <p class="meta-line">projects</p>
  <h1>Projects</h1>
  <p class="section-note">A small set of research and engineering projects around edge audio, bioacoustics, and efficient neural systems. Each entry is meant to be easy to extend over time.</p>
</div>

<div class="entry-list">
  <article class="entry" id="wrennet">
    <p class="entry-meta">2025–ongoing · conservation technology · bioacoustics / embedded ML</p>
    <h3>WrenNet</h3>
    <p>Species-aware bird classification for low-power bioacoustic loggers. The project explores efficient model design for on-device monitoring, including a semi-learnable DDSP frequency-warping front end and deployment constraints shaped by real acoustic sensing hardware.</p>
    <p class="entry-links">
      <a href="https://arxiv.org/abs/2509.20103">paper</a>
      <a href="https://github.com/wren-framework/wrennet">code</a>
    </p>
    <p class="note">Publication: ICASSP 2026.</p>
  </article>

  <article class="entry" id="nacs">
    <p class="entry-meta">2024–2025 · human-centered audio · compression / edge inference</p>
    <h3>Exploiting Neural Audio Codecs</h3>
    <p>Research on neural audio codec behavior in resource-constrained audio pipelines. The work evaluates edge-to-gateway compression settings with downstream intent classification and ASR, including real-time operation on Raspberry Pi 3B+.</p>
    <p class="entry-links">
      <a href="https://ieeexplore.ieee.org/document/11226634">paper</a>
      <a href="https://github.com/Exploiting-NACs">code</a>
    </p>
    <p class="note">Publication: EUSIPCO 2025.</p>
  </article>

  <article class="entry" id="tinyvocos">
    <p class="entry-meta">2023–2024 · embedded audio · neural vocoders / MCUs</p>
    <h3>TinyVocos</h3>
    <p>A scalable neural vocoder architecture for small-footprint edge devices. The project investigates the quality/performance trade-off for speech synthesis on microcontrollers, with attention to memory, latency, and power.</p>
    <p class="entry-links">
      <a href="{{ '/tinyvocos-companion/' | relative_url }}">project page</a>
      <a href="https://ieeexplore.ieee.org/document/10704173">paper</a>
    </p>
    <p class="note">Publication: 2024 IEEE 5th International Symposium on the Internet of Sounds (IS2).</p>
  </article>
</div>
