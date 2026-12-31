---
title: Accueil
lang: fr
permalink: /fr/
summary: "Démos, ateliers et formations sur les technologies IoT et LPWAN, du telegram splitting (mioty) et de LoRaWAN à Thread et Matter. Pour les entreprises, les ingénieurs et les universités."
---

<div class="hero">
  {% include hero-map.html %}
  <div class="wrap">
    <span class="eyebrow">Signal capté</span>
    <h1>Ondes radio [IN], déploiements fonctionnels [OUT] : l'IoT & l'IIoT</h1>
    <p class="lede">
      Nous aidons les équipes à transformer une idée d'objet connecté en un
      déploiement fonctionnel : le bon capteur, une connectivité solide, et
      un déploiement conçu pour durer. Nous croyons que le savoir se transmet, pas qu'il se garde. Avec nos démos, nos ateliers et nos formations, nous
      aidons les entreprises, les ingénieurs et les universités à maîtriser
      les technologies IoT et les réseaux longue portée à basse
      consommation (LPWAN), par la pratique plutôt que par
      les diapositives.
    </p>
    <p style="margin-top:20px; font-family: var(--mono); font-size:13px; color: var(--muted);">
      <span style="color:var(--pulse);">Focus actuel :</span> telegram splitting (mioty) · LoRaWAN · Thread · Matter
    </p>
  </div>
</div>

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Notre offre</span>
    <h2>Voir. Comprendre. Pratiquer.</h2>
    <p class="lede">
      Quelle technologie sans fil pour votre projet ? Le Telegram
      Splitting Ultra Narrow Band (TS-UNB, connu sous le nom de mioty) et
      LoRaWAN transportent de petites quantités de données sur de longues
      distances, avec très peu d'énergie. Thread et Matter relient les
      appareils de la maison et des bâtiments connectés. Nous vous montrons
      laquelle choisir, et quand.
    </p>
    <div class="grid-3" style="margin-top:36px;">
      <div class="card">
        <h3>Démos</h3>
        <p>La technologie en direct : nous vous montrons le trajet des données, du capteur à la plateforme, et répondons à vos questions.</p>
      </div>
      <div class="card">
        <h3>Ateliers</h3>
        <p>Apprendre par la pratique : votre équipe teste elle-même la technologie. Venez avec votre propre projet si vous le souhaitez.</p>
      </div>
      <div class="card">
        <h3>Formation &amp; enseignement</h3>
        <p>Des bases aux détails, expliqués clairement. Pour les entreprises, les ingénieurs et les universités.</p>
      </div>
    </div>
    <p style="margin-top:28px;"><a class="btn primary" href="/fr/contact.html">Demander une démo ou un atelier</a></p>
  </div>
</div>

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Simulation interactive</span>
    <h2>La radio comme si vous y étiez</h2>
    <p class="lede">
      Suivez un message, du capteur jusqu'à la plateforme IoT, dans notre
      simulation 3D du telegram splitting (TS-UNB). Tournez la maquette,
      ouvrez les appareils et envoyez vos propres données.
    </p>
    <p><a href="/en/ts-unb-demo.html" style="color:var(--pulse);">Lancer la simulation (en anglais)</a></p>
  </div>
</div>

{% if site.data.news.size > 0 %}
<div class="section">
  <div class="wrap">
    <span class="eyebrow">Actualités</span>
    <h2>Quoi de neuf chez nous ?</h2>
    {% include news-cards.html limit=3 %}
    <p style="margin-top:28px;"><a href="/fr/news.html" style="color:var(--pulse);">Toutes les actualités</a></p>
  </div>
</div>
{% endif %}

{% if site.data.feedback.size > 0 %}
<div class="section">
  <div class="wrap">
    <span class="eyebrow">Témoignages</span>
    <h2>Ils parlent de nous</h2>
    {% include feedback.html %}
  </div>
</div>
{% endif %}

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Qui sommes-nous</span>
    <h2>Description</h2>
    <p class="lede">
      Nous sommes une équipe animée par: une véritable
      passion pour l'IoT et l'IIoT, et l'envie de partager ce que nous
      savons. Tout a commencé dans les télécoms. De là, la curiosité nous a
      menés plus loin vers les systèmes embarqués, l'IoT,
      puis le développement logiciel.
    </p>
  </div>
</div>