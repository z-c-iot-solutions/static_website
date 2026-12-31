---
title: Actualités
lang: fr
permalink: /fr/news.html
summary: "Ateliers, conférences, vidéos et plus encore : découvrez ce que nous faisons."
---

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Actualités</span>
    <h2>Quoi de neuf chez nous ?</h2>
    <p class="lede">Ateliers, conférences, vidéos et plus encore : découvrez ce que nous faisons.</p>
    {% if site.data.news.size > 0 %}
    {% include news-cards.html %}
    {% else %}
    <p>Des nouvelles arrivent bientôt.</p>
    {% endif %}
  </div>
</div>
