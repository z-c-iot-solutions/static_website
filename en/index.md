---
title: Home
lang: en
permalink: /en/
summary: "Demos, workshops and training on IoT and LPWAN technologies, from telegram splitting (mioty) and LoRaWAN to Thread and Matter. For companies, engineers and universities."
---

<div class="hero">
  {% include hero-map.html %}
  <div class="wrap">
    <span class="eyebrow">Signal acquired</span>
    <h1> Radio waves [IN], working deployments [OUT]: IoT & IIoT, done right..</h1>
    <p class="lede">
 We help teams turn a connected-device idea into a working deployment: the
      right sensor, solid connectivity, and a rollout built to last. We
      also share what we know: through demos, workshops and hands-on
      teaching, we help companies, engineers and universities get to grips
      with IoT and low-power wide-area network (LPWAN) technologies. Even as you scale independently, the same
      standard of support remains available whenever you need it.
       </p>
<div class="cta-row">
<a href="/en/ts-unb-demo.html" style="display:inline-block; padding:12px 20px; border:1px solid var(--pulse); border-radius:6px; color:var(--pulse); font-family:var(--mono); text-decoration:none;">Open the TS-UNB demo</a>
    </div>
    <p style="margin-top:20px; font-family: var(--mono); font-size:13px; color: var(--muted);">
<span style="color:var(--pulse);">Current focus:</span> telegram splitting (mioty) · LoRaWAN · Thread · Matter </p>
  </div>
</div>

<div class="section">
  <div class="wrap">
    <span class="eyebrow">What we offer</span>
    <h2>See it. Get it. Build it.</h2>
    <p class="lede">
      Which wireless technology fits your project? Telegram Splitting
      Ultra Narrow Band (TS-UNB, known as mioty) and LoRaWAN carry small amounts of data over long distances on very little
      power. Thread and Matter connect devices in smart homes and buildings.
      We show you what makes sense when.
    </p>
    <div class="grid-3" style="margin-top:36px;">
      <div class="card">
        <h3>Demos</h3>
        <p>See the technology live: we show you how data travels from the sensor to the platform, and answer your questions.</p>
      </div>
      <div class="card">
        <h3>Workshops</h3>
        <p>Learn by doing: your team tries out the technology in practice. Bring your own project if you like.</p>
      </div>
      <div class="card">
        <h3>Teaching</h3>
        <p>From the basics to the details, clearly explained. For companies, engineers and universities.</p>
      </div>
    </div>
    <p style="margin-top:28px;"><a class="btn primary" href="/en/contact.html">Ask for a demo or workshop</a></p>
  </div>
</div>

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Live simulation</span>
    <h2>See TS-UNB in action</h2>
    <p class="lede">
      Telegram splitting (TS-UNB) made visible: follow a sensor message from the end point to the IoT platform in our
      interactive 3D simulation. Turn the bench, open the devices, send data
      and see how RSSI and SNR are added on the way.
    </p>
    <p><a href="/en/ts-unb-demo.html" style="color:var(--pulse);">Start the 3D simulation</a></p>
  </div>
</div>

{% if site.data.news.size > 0 %}
<div class="section">
  <div class="wrap">
    <span class="eyebrow">News</span>
    <h2>What we are up to</h2>
    {% include news-cards.html limit=3 %}
    <p style="margin-top:28px;"><a href="/en/news.html" style="color:var(--pulse);">All updates</a></p>
  </div>
</div>
{% endif %}

{% if site.data.feedback.size > 0 %}
<div class="section">
  <div class="wrap">
    <span class="eyebrow">Feedback</span>
    <h2>What people say about us</h2>
    {% include feedback.html %}
  </div>
</div>
{% endif %}

<div class="section">
  <div class="wrap">
    <span class="eyebrow">Who we are</span>
    <h2>Description</h2>
    <p class="lede">
    We're a team driven by: a genuine passion for IoT and IIoT, and
      for sharing what we know. We started in telecoms. From there,
      curiosity pulled us further into embedded systems, hands-on IoT work, and
      eventually software development.
    </p>



  </div>
</div>