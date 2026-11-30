---
permalink: /
title: "Dexun Zhang"
layout: luost-home
redirect_from:
  - /about/
  - /about.html
---

<section class="card border-0 shadow-sm" aria-labelledby="interests">
<div class="card-body p-4">
<h2 class="h4" id="interests">Interests</h2>

<div class="research-interests">
  <p>My research interests lie broadly in <strong>control, optimization, and learning</strong>, especially in the structural questions that arise in these areas and the mathematics behind them. I am interested in how the structure and dynamics of a system shape its behavior, and how a better understanding of them can inform the way we model and interact with the system. More generally, I am drawn to the gap between our theoretical descriptions of a system and what it actually does, and to how theoretical understanding can remain meaningful in practice.</p>
</div>

</div>
</section>

{% capture services %}
<details class="cv-expand cv-expand--dated">
  <summary class="cv-expand__summary">
    <span class="cv-expand__main">
      <span class="cv-expand__title">Teaching Assistant, Calculus A(1)</span>
      <span class="cv-expand__org"><span class="cv-org-tu">Tsinghua University</span></span>
    </span>
    <span class="cv-expand__date">Sep. 2026 -- Present</span>
  </summary>
  <div class="cv-expand__content">
    <ul>
      <li>Provided Q&amp;A support and led problem-solving sessions.</li>
    </ul>
  </div>
</details>

{% endcapture %}

{% include luost/experience_card.html services=services %}
