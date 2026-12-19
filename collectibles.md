---
layout: default
title: Collectibles
description: A photo gallery of collectibles.
---

# Collectibles

<section class="gallery-photo-grid" aria-label="Collectibles photos">
  {% assign batches = site.collectible_photos | sort: "title" %}
  {% for batch in batches %}
    {% for image in batch.gallery %}
    <figure class="gallery-photo">
      <img src="{{ image | relative_url }}" alt="{{ batch.title | escape }} photo {{ forloop.index }}" loading="lazy">
    </figure>
    {% endfor %}
  {% else %}
  <p class="gallery-empty">No photos yet. Add a batch in the <strong>Collectibles photos</strong> CMS collection using “Photos (select multiple)”.</p>
  {% endfor %}
</section>

<p><a href="photos.html">← Back to Photos</a></p>
