---
layout: default
title: Home
tab_title: John Hoeksema
---

<section class="intro">
  <img class="intro-photo" src="/assets/images/home/portrait.jpg" alt="John at Yosemite" width="480" height="600">
  <h1>Hi, I'm John!</h1>
  <p>I build across the whole stack and have enjoyed simulations lately (see below). I'm looking for a forward deployed engineering role in NYC.</p>
</section>

<nav class="link-bar" aria-label="Contact">
  <a href="mailto:johnmarchoeksema@gmail.com">email</a>
  <a href="https://github.com/hoeksemaa">github</a>
  <a href="https://www.linkedin.com/in/johnhoeksema/">linkedin</a>
  <a href="https://x.com/trillionjohns">x</a>
  <a href="/assets/Hoeksema-Resume.pdf">resume</a>
</nav>

<h2 class="section-label">Selected work</h2>

<div class="plates">
  <a class="plate" href="https://kowloon-walled-city-gamma.vercel.app/">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="/assets/images/home/kowloon.jpg">
      <img src="/assets/images/home/kowloon.webp" alt="3D model of Kowloon Walled City through one day" width="320" height="320">
    </picture>
    <span class="plate-caption"><span class="plate-num">01</span><span class="plate-title">Kowloon Walled City</span></span>
  </a>
  <a class="plate" href="https://antioch-demo-hoeksema.vercel.app/">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="/assets/images/home/porchbench.jpg">
      <img src="/assets/images/home/porchbench.webp" alt="A courier carries a package up to a simulated front porch" width="360" height="360">
    </picture>
    <span class="plate-caption"><span class="plate-num">02</span><span class="plate-title">Package Delivery Sim</span></span>
  </a>
  <a class="plate" href="https://exploremars.app/">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="/assets/images/home/explore-mars.jpg">
      <img src="/assets/images/home/explore-mars.webp" alt="3D globe of Mars, turning" width="280" height="280">
    </picture>
    <span class="plate-caption"><span class="plate-num">03</span><span class="plate-title">3D Mars Globe</span></span>
  </a>
</div>

<h2 class="section-label">Recent writings</h2>

<div class="post-list">
{%- for post in site.posts limit:3 %}
<a class="post-item" href="{{ post.url }}"><span class="post-title">{{ post.title }}</span><span class="post-date">{{ post.date | date: "%Y %b %d" | upcase }}</span></a>
{%- endfor %}
</div>
