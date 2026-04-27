---
layout: page
title: People
---

# People

{% for person in site.data.people %}
## {{ person.name }}

**{{ person.role }}**

{{ person.bio }}

{% if person.links.github or person.links.scholar or person.links.pubmed or person.links.website %}
**Links:**
{% if person.links.github %}[GitHub]({{ person.links.github }}){% endif %}
{% if person.links.scholar %} · [Google Scholar]({{ person.links.scholar }}){% endif %}
{% if person.links.pubmed %} · [PubMed]({{ person.links.pubmed }}){% endif %}
{% if person.links.website %} · [Website]({{ person.links.website }}){% endif %}
{% endif %}

{% endfor %}
