---
title: All posts
permalink: /blog/
---

# All posts

<ul class="posts">
{% for post in site.posts %}
  <li><time>{{ post.date | date: "%Y-%m-%d" }}</time> — <a href="{{ post.url | relative_url }}">{{ post.title }}</a><br>
  <span class="meta">{{ post.excerpt | strip_html | truncate: 140 }}</span></li>
{% endfor %}
</ul>
