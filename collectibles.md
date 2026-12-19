---
layout: default
title: Collectibles
description: A photo gallery of collectibles.
---

# Collectibles

<section class="gallery-photo-grid" aria-label="Collectibles photos">
  {% assign photos = site.collectible_photos | sort: "title" %}
  {% for photo in photos %}
  <figure class="gallery-photo">
    <img src="{{ photo.image | relative_url }}" alt="{{ photo.caption | default: photo.title | escape }}" loading="lazy">
    {% if photo.caption %}<figcaption>{{ photo.caption | escape }}</figcaption>{% endif %}
  </figure>
  {% else %}
  <p class="gallery-empty">No photos yet. Add one from the <strong>Collectibles photos</strong> collection in the CMS.</p>
  {% endfor %}
</section>

<p><a href="photos.html">← Back to Photos</a></p>
