---
layout: default
title: Taiwan
description: A photo gallery from Taiwan.
---

# Taiwan

<section class="gallery-photo-grid" aria-label="Taiwan photos">
  {% assign batches = site.taiwan_photos | sort: "title" %}
  {% for batch in batches %}
    {% for image in batch.gallery %}
    <figure class="gallery-photo">
      <img src="{{ image | relative_url }}" alt="{{ batch.title | escape }} photo {{ forloop.index }}" loading="lazy">
    </figure>
    {% endfor %}
  {% else %}
  <p class="gallery-empty">No photos yet. Add a batch in the <strong>Taiwan photos</strong> CMS collection using “Photos (select multiple)”.</p>
  {% endfor %}
</section>

<p><a href="photos.html">← Back to Photos</a></p>
