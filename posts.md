---
layout: default
title: Posts
---

# Posts

<div class="category-grid" aria-label="Post categories">
  {% assign guide_posts = site.posts | where_exp: "post", "post.categories contains 'guides'" %}
  <a class="category-card" href="guides.html">
    <span class="category-icon" aria-hidden="true">◎</span>
    <span class="category-name">Guides</span>
    <span class="category-count">{{ guide_posts.size }} posts</span>
  </a>
  {% assign project_posts = site.posts | where_exp: "post", "post.categories contains 'projects'" %}
  <a class="category-card" href="projects.html">
    <span class="category-icon" aria-hidden="true">◇</span>
    <span class="category-name">Projects</span>
    <span class="category-count">{{ project_posts.size }} posts</span>
  </a>
  {% assign gaming_posts = site.posts | where_exp: "post", "post.categories contains 'gaming'" %}
  <a class="category-card" href="gaming.html">
    <span class="category-icon" aria-hidden="true">▰</span>
    <span class="category-name">Gaming</span>
    <span class="category-count">{{ gaming_posts.size }} posts</span>
  </a>
</div>

## Latest posts

{% for post in site.posts limit: 5 %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
