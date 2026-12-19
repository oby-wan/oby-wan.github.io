# My Blog

Personal notes and guides about computers, software, games, and whatever else I happen to get working.

## Recent posts

{% for post in site.posts limit: 3 %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}

[View all posts](posts.html)
