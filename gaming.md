---
layout: default
title: Gaming
---

# Gaming

{% assign gaming_posts = site.posts | where_exp: "post", "post.categories contains 'gaming'" %}
{% for post in gaming_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
