---
layout: default
title: Projects
---

# Projects

{% assign project_posts = site.posts | where_exp: "post", "post.categories contains 'projects'" %}
{% for post in project_posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
