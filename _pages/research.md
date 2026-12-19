---
layout: profile
title: "Research"
permalink: /research/
description: "Research on information retrieval, training and evaluating language models, civic participation and university assessment."
lead: "I study how language models use evidence, how training changes their behaviour and what we learn by examining individual errors."
---

{% assign areas = site.data.research.projects | group_by: "area" %}
{% for area in areas %}
## {{ area.name }}

{% for project in area.items %}
<h3 id="{{ project.id }}">{{ project.heading | escape }}</h3>

{{ project.description }}

{% endfor %}
{% endfor %}
## Research proposal

### Does migration background affect AI recommendations?

I have proposed a study of whether language models change their recommendations when an otherwise identical applicant is described as having a refugee or migrant background. The proposed comparisons hold qualifications, citizenship and other relevant circumstances constant.
