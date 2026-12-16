---
layout: default
---

# DCursed Outfits

<ul>
  {% for doc in site.data.navigation %}
  <li><a href="{{ doc.url | relative_url }}">{{ doc.title | escape }}</a></li>
  {% endfor %}
</ul>
