---
layout: default
title: Home
---

<section class="hero">
  <h1>Jane Doe</h1>
  <p class="hero-tagline">Photographer &mdash; Landscapes, Portraits &amp; Street</p>
</section>

<section class="featured-gallery">
  <div class="photo-grid">
    <a href="{{ '/gallery/landscapes/' | relative_url }}" class="photo-card">
      <img src="https://picsum.photos/seed/landscape1/800/600" alt="Mountain landscape at golden hour" loading="lazy">
      <span class="photo-card-label">Landscapes</span>
    </a>
    <a href="{{ '/gallery/portraits/' | relative_url }}" class="photo-card">
      <img src="https://picsum.photos/seed/portrait1/800/600" alt="Portrait in natural light" loading="lazy">
      <span class="photo-card-label">Portraits</span>
    </a>
    <a href="{{ '/gallery/street/' | relative_url }}" class="photo-card">
      <img src="https://picsum.photos/seed/street1/800/600" alt="Street scene in the city" loading="lazy">
      <span class="photo-card-label">Street</span>
    </a>
  </div>
</section>

<section class="intro">
  <p>I'm a photographer based in Portland, Oregon, drawn to natural light and quiet moments. Browse my <a href="{{ '/gallery/landscapes/' | relative_url }}">galleries</a> or learn more <a href="{{ '/about/' | relative_url }}">about me</a>.</p>
</section>
