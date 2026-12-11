---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
noindex: true
sitemap: false
---

{% include base_path %}

An index of the academic and professional content available
on this website. An [XML sitemap]({{ base_path }}/sitemap.xml)
is also available for search engines.

## Pages

{% for post in site.pages %}
  {% if post.title and post.url != "/404.html" and post.url != "/sitemap/" %}
    {% include archive-single.html %}
  {% endif %}
{% endfor %}

## Publications

{% for post in site.publications reversed %}
  {% include archive-single.html %}
{% endfor %}

## Conference Presentations

{% for post in site.talks reversed %}
  {% include archive-single.html %}
{% endfor %}

## Teaching

{% for post in site.teaching reversed %}
  {% include archive-single.html %}
{% endfor %}
