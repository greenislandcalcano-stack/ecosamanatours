---
layout: page
title: "Treasure Hunt & Snorkeling – Hidden Coves & Island Adventure"
permalink: /treasure-hunt/
description: "Turn your day at sea into a real-life pirate story along the Samaná Bay coastline. This exclusive family adventure combines easy snorkeling, a pirate treasure hunt, and relaxing beach time near Santa Bárbara de Samaná."
keywords: "pirate treasure hunt samana, adventure tour dominican republic, island treasure experience, family adventure samana, pirate tour samana"
image: /assets/images/pirate-hero.jpg
---

<style>
.parchment-opening{
  width:100%;
  display:flex;
  justify-content:center;
  align-items:center;
  padding:50px 20px 30px;
}

.parchment-opening img{
  width:100%;
  max-width:900px;
  height:auto;
  display:block;
}

.hero-ctas{
  display:flex;
  justify-content:center;
  gap:16px;
  flex-wrap:wrap;
  margin-top:30px;
}

.hero-meta{
  display:flex;
  justify-content:center;
  gap:22px;
  flex-wrap:wrap;
  margin-top:25px;
  font-weight:600;
}

.btn{
  display:inline-block;
  background:#179b5b;
  color:white;
  padding:14px 28px;
  border-radius:50px;
  text-decoration:none;
  font-weight:bold;
}

.btn.secondary{
  background:#0d6b5c;
}

.video-wrapper{
  margin:40px auto;
  max-width:900px;
}

.video-wrapper iframe{
  width:100%;
  aspect-ratio:16/9;
  border:none;
  border-radius:24px;
}

.snorkeling-video-grid{
  display:grid;
  grid-template-columns:minmax(0,3.16fr) minmax(0,1fr);
  gap:20px;
  align-items:start;
  max-width:900px;
  margin:30px auto 40px;
}
.snorkeling-video-grid figure{margin:0;min-width:0;}
.snorkeling-video-grid video{
  display:block;
  width:100%;
  height:auto;
  aspect-ratio:16/9;
  object-fit:contain;
  background:#092a35;
  border-radius:16px;
}
.snorkeling-video-grid .portrait-video video{aspect-ratio:608/1080;}
.snorkeling-video-grid figcaption{margin-top:8px;text-align:center;font-weight:600;}
@media (max-width:640px){
  .snorkeling-video-grid{grid-template-columns:minmax(0,1fr);}
  .snorkeling-video-grid .portrait-video{width:100%;max-width:340px;justify-self:center;}
}

.tour-content,
.tour-gallery,
.tour-pricing,
.tour-bottom-cta{
  padding:80px 20px;
}

.price-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:24px;
  margin-top:40px;
}

.price-box{
  background:#f5f5f5;
  padding:30px;
  border-radius:24px;
}

.price-box--highlight{
  background:#e8fff4;
  border:3px solid #179b5b;
}

.price{
  font-size:2rem;
  font-weight:bold;
  margin:20px 0;
}

.tour-gallery-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:24px;
}

.tour-gallery-grid figure{
  margin:0;
  min-width:0;
}

.tour-gallery-grid img{
  display:block;
  width:100%;
  height:auto;
  aspect-ratio:16/9;
  object-fit:cover;
  border-radius:20px;
}

.center{
  text-align:center;
}
</style>

<section class="parchment-opening">
  <img 
    src="/assets/images/parchment-pirate.png" 
    alt="Pirate Treasure Hunt parchment introduction">
</section>

<section class="tour-hero">
  <div class="container center">

    <h1>Treasure Hunt &amp; Snorkeling – Hidden Coves &amp; Island Adventure</h1>

    <p>
      Turn your day at sea into a real-life pirate story with one of the most original
      family excursions in Samaná.
    </p>

    <div class="hero-meta">
      <span>⏱ Half-day (4–5 hours)</span>
      <span>👨‍👩‍👧 Ideal for families</span>
      <span>🌊 Snorkeling + beach time</span>
    </div>

    {% if site.data.tour_availability.treasure_hunt == true %}
    {% include weekly-tour-departures.html tour="treasure" %}

    <div class="hero-ctas">
      <a class="btn" href="/book?tour=treasure-hunt">
        Book Now
      </a>

      <a class="btn secondary"
         href="https://wa.me/15046572553?text=Hi!%20I'd%20like%20to%20book%20the%20Pirate%20Treasure%20Hunt%20Tour.">
        Chat on WhatsApp
      </a>
    </div>
    {% else %}
    {% include tour-paused.html %}
    {% endif %}

  </div>
</section>

<section class="container mt-3">
  <h2 class="center">Video Highlights</h2>

  <div class="snorkeling-video-grid">
    <figure>
      <video controls playsinline preload="none" width="1280" height="720"
             poster="{{ '/assets/videos/snorkeling-samana-bay.webp' | relative_url }}"
             aria-label="Aerial view of snorkeling in Samaná Bay">
        <source src="{{ '/assets/videos/snorkeling-samana-bay.mp4' | relative_url }}" type="video/mp4">
        <a href="{{ '/assets/videos/snorkeling-samana-bay.mp4' | relative_url }}">Watch the snorkeling video</a>.
      </video>
      <figcaption>Snorkeling in Samaná Bay</figcaption>
    </figure>
    <figure class="portrait-video">
      <video controls playsinline preload="none" width="608" height="1080"
             poster="{{ '/assets/videos/crystal-clear-samana.webp' | relative_url }}"
             aria-label="Crystal-clear waters of Samaná">
        <source src="{{ '/assets/videos/crystal-clear-samana.mp4' | relative_url }}" type="video/mp4">
        <a href="{{ '/assets/videos/crystal-clear-samana.mp4' | relative_url }}">Watch the clear-water video</a>.
      </video>
      <figcaption>Crystal-clear waters of Samaná</figcaption>
    </figure>
  </div>

  <div class="video-wrapper">
    <iframe
      src="https://www.youtube.com/embed/19JSsa_QgZ4"
      title="Pirate Treasure Hunt Video Highlights"
      allowfullscreen>
    </iframe>
  </div>

  <div class="video-wrapper">
    <iframe
      src="https://www.youtube.com/embed/U79d0XBAgFA"
      title="Pirate Treasure Hunt Video Highlights"
      allowfullscreen>
    </iframe>
  </div>
</section>

<section class="tour-content">
  <div class="container">

    <h2>Overview</h2>

    <p>
      This exclusive EcoSamana experience combines easy snorkeling,
      playful treasure-hunt challenges, and relaxing tropical beach time
      into one unforgettable half-day adventure.
    </p>

    <p>
      Guests become the pirate crew, the coastline becomes the treasure map,
      and every stop feels like part of a cinematic Caribbean story.
    </p>

    <h2>Explore Samaná Bay</h2>
    <p>Enjoy coastal views on the boat ride and explore sheltered snorkeling spots near Cayo Vigía and elsewhere along the bay when sea conditions permit. The crew selects suitable stops for the group, with guidance for beginners and a focus on responsible reef care.</p>
    <p>The vessel, itinerary and snorkeling stops depend on weather and operational availability; please confirm the details with our team before booking.</p>

    <h2>What’s Included</h2>

    <ul>
      <li>Boat and certified crew</li>
      <li>Snorkeling gear and life jackets</li>
      <li>Pirate treasure hunt experience</li>
      <li>Treasure chest surprises</li>
      <li>Soft drinks and water</li>
      <li>Beach time</li>
      <li>Optional hotel pickup</li>
    </ul>

  </div>
</section>

<section class="tour-pricing">
  <div class="container">

    <h2 class="center">Prices</h2>
    {% unless site.data.tour_availability.treasure_hunt == true %}<p class="center">Indicative rates for reference only. Reservations are currently paused.</p>{% endunless %}

    <div class="price-grid">

      <div class="price-box">
        <h3>Shared Boat</h3>
        <div class="price">US$55</div>
        <p>Perfect for couples and small families.</p>
      </div>

      <div class="price-box price-box--highlight">
        <h3>Private Family Tour</h3>
        <div class="price">US$650</div>
        <p>Private pirate adventure for your own group.</p>
      </div>

      <div class="price-box">
        <h3>Groups</h3>
        <div class="price">Custom</div>
        <p>School groups, agencies and events.</p>
      </div>

    </div>

  </div>
</section>

<section class="tour-gallery">
  <div class="container">

    <h2 class="center">Treasure Hunt &amp; Snorkeling Highlights</h2>

    <div class="tour-gallery-grid">

      <figure>
        <img src="/assets/images/vigia-snorkeling-01.jpg" alt="Snorkeling near Cayo Vigía in Samaná Bay">
      </figure>

      <figure>
        <img src="/assets/images/snorkeling-001.jpg" alt="Guests snorkeling in Samaná">
      </figure>

      <figure>
        <img src="{{ '/assets/images/samana-catamaran-harbor.webp' | relative_url }}" alt="Sailing catamaran overlooking Samaná harbor" loading="lazy" decoding="async" width="1672" height="941">
      </figure>

      <figure>
        <img src="/assets/images/snorkeling-garza.jpg" alt="Tropical beach treasure hunt">
      </figure>

      <figure>
        <img src="{{ '/assets/images/samana-sailing-pirate-flag.webp' | relative_url }}" alt="Pirate flag and sailboats on the waters of Samaná Bay" loading="lazy" decoding="async" width="1672" height="941">
      </figure>

    </div>

  </div>
</section>

{% if site.data.tour_availability.treasure_hunt == true %}
<section class="tour-bottom-cta center">
  <div class="container">

    <h2>Ready to join the pirates of Samaná?</h2>
    {% include secure-payment.html %}

    <p>
      Book your Pirate Treasure Hunt today and give your family a story they will never forget.
    </p>

    <br>

    <a class="btn" href="/book?tour=treasure-hunt">
      Book Treasure Hunt &amp; Snorkeling
    </a>

  </div>
</section>
{% endif %}
