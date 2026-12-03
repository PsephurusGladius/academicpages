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
  <p>My current research interests lie primarily in <strong>data-driven control</strong> and <strong>optimal experimental design</strong>, with a particular focus on the relationship between information acquisition and the achievement of ultimate objectives in decision-making. When our knowledge of a system is incomplete, decisions can serve both to exploit existing information in pursuit of an objective and to explore the system for new information relevant to that objective. I am interested in the theoretical and practical questions arising from this interplay between exploration and exploitation in control, as well as how practical problems can motivate further developments in control theory.</p>
  <p>More broadly, I am interested in <strong>decision-making under uncertainty and its mathematical foundations.</strong></p>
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
