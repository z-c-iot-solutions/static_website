---
title: News
lang: en
permalink: /en/news.html
summary: "Workshops, talks, videos and more: see what we have been doing."
---

<div class="section">
  <div class="wrap">
    <span class="eyebrow">News</span>
    <h2>What we are up to</h2>
    <p class="lede">Workshops, talks, videos and more: see what we have been doing.</p>
    {% if site.data.news.size > 0 %}
    {% include news-cards.html %}
    {% else %}
    <p>Updates are coming soon.</p>
    {% endif %}
  </div>
</div>
