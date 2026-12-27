---
title: CV
permalink: /cv/
published: false   # hidden for now; delete this line and add CV to the nav in _layouts/default.html
youtube_id: ""   # the part after v= in the YouTube link
---

# CV

## Video

{% if page.youtube_id != "" %}
<div class="video"><iframe src="https://www.youtube-nocookie.com/embed/{{ page.youtube_id }}" title="Video CV" allowfullscreen loading="lazy"></iframe></div>
{% else %}
*Video CV coming soon.*
{% endif %}

## Document

{% assign pdf = site.static_files | where: "path", "/assets/cv.pdf" | first %}
{% if pdf %}[Download full CV (PDF)]({{ '/assets/cv.pdf' | relative_url }}){% else %}*PDF coming soon.*{% endif %}

{% comment %}
Template: delete the comment tags and this line when ready.

## Experience

- **Role**, Institution (year – present)

## Education

- **Degree**, University (year)

## Publications and achievements

- Item

## Skills

- Item
{% endcomment %}
