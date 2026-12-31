---
title: Aktuelles
lang: de
permalink: /de/news.html
summary: "Workshops, Vorträge, Videos und mehr: Hier sehen Sie, was wir machen."
---

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Aktuelles</span>
    <h2>Das läuft gerade bei uns</h2>
    <p class="lede">Workshops, Vorträge, Videos und mehr: Hier sehen Sie, was wir machen.</p>
    {% if site.data.news.size > 0 %}
    {% include news-cards.html %}
    {% else %}
    <p>Bald gibt es hier Neues von uns.</p>
    {% endif %}
  </div>
</div>
