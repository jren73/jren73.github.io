---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% for post in site.publications reversed %}
  {% unless post.preprint or post.redirect_to %}
    {% include archive-single-publication.html %}
  {% endunless %}
{% endfor %}

{% assign preprints = site.publications | where: "preprint", true %}
{% if preprints.size > 0 %}
<h2 id="preprints">Preprints</h2>
{% for post in preprints reversed %}
  {% include archive-single-publication.html %}
{% endfor %}
{% endif %}
