---
title: Start
---

# About me

I'm finishing med school (two more years to go) and bringing a master's thesis in data analytics to an end in the background. Right now I'm on Erasmus in Erlangen.

I like conversations somewhat more than others do... and people, especially meeting new ones. Also cooking, birds, and bacteria (the useful ones, mostly).

Where I'm heading: a residency in pulmonology (that's the plan for now) and a PhD (topic wide open). I also hang around startup events, where I usually end up leading the team. Still learning that part.

## Latest posts

<ul class="posts">
{% for post in site.posts limit:3 %}
  <li><time>{{ post.date | date: "%Y-%m-%d" }}</time> — <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>

See [all posts]({{ '/blog/' | relative_url }}) and my [projects]({{ '/projects/' | relative_url }}).
