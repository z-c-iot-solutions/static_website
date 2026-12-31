---
title: Community-Projekte
lang: de
permalink: /de/community.html
published: false
---

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Neues aus dem Netz</span>
    <h2>Projekte aus der Community</h2>
    <p class="lede">
      Gebaut, getestet, geteilt: Projekte und Experimente aus Landwirtschaft,
      Industrie, Smart City, Umwelt und mehr. Sie haben auch etwas gebaut?
      <a href="https://github.com/your-org/your-repo/blob/main/CONTRIBUTING.md">So machen Sie mit</a>.
    </p>

    <div class="filter-bar">
      <span class="chip is-active" data-field="all">Alle</span>
      <span class="chip" data-field="agriculture">Landwirtschaft</span>
      <span class="chip" data-field="industrial">Industrie</span>
      <span class="chip" data-field="smart-city">Smart City</span>
      <span class="chip" data-field="environment">Umwelt</span>
      <span class="chip" data-field="other">Sonstiges</span>
    </div>

    <div class="node-log">
      {% assign posts = site.community | where: "lang", "de" | sort: "date" | reverse %}
      {% for post in posts %}
      <div class="node-entry" data-field="{{ post.field | slugify }}">
        <div class="node-meta">
          <span class="id">PROJEKT</span><br>
          {{ post.date | date: "%Y-%m-%d" }}<br>
          {{ post.author }}
        </div>
        <div class="node-body">
          <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
          <p>{{ post.summary }}</p>
          <div class="node-tags"><span>{{ post.field }}</span></div>
        </div>
      </div>
      {% else %}
      <div class="node-entry">
        <div class="node-meta"><span class="id">—</span></div>
        <div class="node-body">
          <p>Noch Funkstille. Machen Sie den Anfang und zeigen Sie Ihr Projekt!</p>
        </div>
      </div>
      {% endfor %}
    </div>
  </div>
</div>
