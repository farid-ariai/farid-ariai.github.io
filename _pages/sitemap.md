---
layout: profile
title: "Sitemap"
permalink: /sitemap/
description: "Main pages and individual publication records for Farid Ariai."
---

{% for link in site.data.navigation.main %}
- [{{ link.title }}]({{ link.url | relative_url }})
{% endfor %}

## Publication details

{% assign papers = site.publications | sort: 'date' | reverse %}
{% for paper in papers %}
- [{{ paper.title }}]({{ paper.url | relative_url }}) ({{ paper.date | date: '%Y' }})
{% endfor %}
