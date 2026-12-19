---
layout: default
title: Guides
---

# Guides

{% assign guide_posts = site.posts | where_exp: "post", "post.categories contains 'guides'" %}
{% for post in guide_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
