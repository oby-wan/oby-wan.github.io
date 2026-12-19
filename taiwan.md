---
layout: default
title: Taiwan
description: A photo gallery from Taiwan.
---

# Taiwan

<section class="gallery-photo-grid" aria-label="Taiwan photos">
  {% assign photos = site.taiwan_photos | sort: "title" %}
  {% for photo in photos %}
  <figure class="gallery-photo">
    <img src="{{ photo.image | relative_url }}" alt="{{ photo.caption | default: photo.title | escape }}" loading="lazy">
    {% if photo.caption %}<figcaption>{{ photo.caption | escape }}</figcaption>{% endif %}
  </figure>
  {% else %}
  <p class="gallery-empty">No photos yet. Add one from the <strong>Taiwan photos</strong> collection in the CMS.</p>
  {% endfor %}
</section>

<p><a href="photos.html">← Back to Photos</a></p>
