---
layout: page
title: Publications
permalink: /publications/
description: Papers on code generation, watermarking, code analysis, and harmful language detection.
nav: true
nav_order: 1
---

[Google Scholar](https://scholar.google.com/citations?user=jLI2V78AAAAJ&hl=ko&oi=ao)

{% assign publication_years = site.data.publications | group_by: 'year' | sort: 'name' | reverse %}
{% for year in publication_years %}
<h2 id="year-{{ year.name }}" class="mt-4 mb-3">{{ year.name }}</h2>
{% include publication_list.liquid papers=year.items %}
{% endfor %}
