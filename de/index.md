---
title: Startseite
lang: de
permalink: /de/
summary: "Demos, Workshops und Schulungen zu IoT und LPWAN, von Telegram-Splitting (mioty) und LoRaWAN bis Thread und Matter. Für Unternehmen, Ingenieurteams und Hochschulen."
---

<div class="hero">
  {% include hero-map.html %}
  <div class="wrap">
    <span class="eyebrow">Wir funken auf Ihrer Wellenlänge</span>
    <h1>Ihre IoT-Idee? Bringen wir auf Sendung.</h1>
    <p class="lede">
      Wir zeigen, erklären und bauen mit: In Demos, Workshops und Schulungen
      machen wir Unternehmen, Ingenieurteams und Hochschulen fit für
      IoT und energiesparende Weitbereichsnetze (LPWAN). Und wenn aus der Idee ein Projekt wird, begleiten
      wir Sie bis zum laufenden Betrieb. Mit viel Praxis statt
      Folienschlacht.
    </p>
    <div class="cta-row">
      <a href="/en/ts-unb-demo.html" style="display:inline-block; padding:12px 20px; border:1px solid var(--pulse); border-radius:6px; color:var(--pulse); font-family:var(--mono); text-decoration:none;">3D-Demo ausprobieren (auf Englisch)</a>
    </div>
    <p style="margin-top:20px; font-family: var(--mono); font-size:13px; color: var(--muted);">
      <span style="color:var(--pulse);">Aktueller Fokus:</span> Telegram-Splitting (mioty) · LoRaWAN · Thread · Matter
    </p>
  </div>
</div>

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Unser Angebot</span>
    <h2>Sehen. Verstehen. Selber machen.</h2>
    <p class="lede">
      Welche Funktechnik passt zu Ihrem Vorhaben? Telegram Splitting
      Ultra Narrow Band (TS-UNB, bekannt als mioty) und LoRaWAN bringen kleine Datenmengen sparsam über weite Strecken. Thread
      und Matter vernetzen Geräte im Smart Home und in Gebäuden. Wir zeigen
      Ihnen, was wann sinnvoll ist.
    </p>
    <div class="grid-3" style="margin-top:36px;">
      <div class="card">
        <h3>Demos</h3>
        <p>Technik live erleben: Wir zeigen Ihnen den Weg der Daten vom Sensor bis zur Plattform und beantworten Ihre Fragen.</p>
      </div>
      <div class="card">
        <h3>Workshops</h3>
        <p>Lernen durch Ausprobieren: Ihr Team testet die Technik selbst. Bringen Sie gerne Ihr eigenes Projekt mit.</p>
      </div>
      <div class="card">
        <h3>Schulungen &amp; Lehre</h3>
        <p>Von den Grundlagen bis ins Detail, verständlich erklärt. Für Unternehmen, Ingenieurteams und Hochschulen.</p>
      </div>
    </div>
    <p style="margin-top:28px;"><a class="btn primary" href="/de/contact.html">Demo oder Workshop anfragen</a></p>
  </div>
</div>

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Zum Ausprobieren</span>
    <h2>Funk zum Anfassen</h2>
    <p class="lede">
      Wie kommt ein Messwert vom Sensor in die IoT-Plattform? Schauen Sie
      einfach zu: In unserer 3D-Simulation zu Telegram-Splitting (TS-UNB)
      drehen Sie den Aufbau, öffnen die Geräte und schicken selbst
      Daten auf die Reise. Signalstärke (RSSI) und Signalqualität (SNR)
      sehen Sie gleich mit.
    </p>
    <p><a href="/en/ts-unb-demo.html" style="color:var(--pulse);">Simulation starten (auf Englisch)</a></p>
  </div>
</div>

{% if site.data.news.size > 0 %}
<div class="section">
  <div class="wrap">
    <span class="eyebrow">Aktuelles</span>
    <h2>Das läuft gerade bei uns</h2>
    {% include news-cards.html limit=3 %}
    <p style="margin-top:28px;"><a href="/de/news.html" style="color:var(--pulse);">Alle Neuigkeiten</a></p>
  </div>
</div>
{% endif %}

{% if site.data.feedback.size > 0 %}
<div class="section">
  <div class="wrap">
    <span class="eyebrow">Feedback</span>
    <h2>Das sagen andere über uns</h2>
    {% include feedback.html %}
  </div>
</div>
{% endif %}

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Über uns</span>
    <h2>Aus Neugier wurde IoT</h2>
    <p class="lede">
      Angefangen haben wir in der Telekommunikation. Dann wollten wir mehr
      wissen: erst über Embedded-Systeme, dann über IoT in der Praxis,
      schließlich über Software. Heute bringen wir alles zusammen und geben
      gerne weiter, was wir dabei gelernt haben.
    </p>
  </div>
</div>
