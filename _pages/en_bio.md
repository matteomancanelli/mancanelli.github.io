---
layout: custom-awards
title: Biography
toc: false
permalink: /bio
redirect_from:
  - /en/bio
  - /en/biography
lang: en
canonical: true
translation: 
  - it: bio
---

<h2>Current Activity</h2>
{% assign current = site.current | sort: "sort_key" | reverse %}
{% for elem in current %}
{% assign uid = forloop.index | prepend: "current-" %}
{% include cv-entry.html entry=elem uid=uid %}
{% endfor %}


<h2>Research Visits</h2>
{% assign visits = site.visits | sort: "sort_key" | reverse %}
{% for elem in visits %}
{% assign uid = forloop.index | prepend: "visit-" %}
{% include cv-entry.html entry=elem uid=uid %}
{% endfor %}


<h2>Education</h2>
{% comment %} No period on purpose: degree years are not shown. sort_key only orders the entries. {% endcomment %}
{% assign education = site.education | sort: "sort_key" | reverse %}
{% for elem in education %}
{% assign uid = forloop.index | prepend: "edu-" %}
{% include cv-entry.html entry=elem uid=uid %}
{% endfor %}
