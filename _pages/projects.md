---
layout: page
title: Projects
permalink: /projects/
description: Selected research and applied projects in AI safety, natural language processing, and data-driven systems.
nav: false
nav_order: 2
---

{% assign project_categories = 'Research,Applied' | split: ',' %}
{% for category in project_categories %}
<h2 id="{{ category | downcase }}" class="mt-4 mb-3">{{ category }} projects</h2>
<div class="row">
  {% assign projects = site.data.projects | where: 'category', category %}
  {% for project in projects %}
    <div class="col-md-6 mb-4">
      <section class="card h-100">
        <div class="card-body d-flex flex-column">
          <h3 class="h5 card-title">{{ project.title | escape }}</h3>
          <p class="small mb-2">{{ project.affiliation | escape }}<br>{{ project.period | escape }}</p>
          <p>{{ project.description | escape }}</p>
          <p class="small mb-3">{{ project.tags | join: ' · ' | escape }}</p>
          <div class="mt-auto">
            {% if project.publication_id %}
              {% assign paper = site.data.publications | where: 'id', project.publication_id | first %}
              <a class="mr-3" href="{{ paper.paper_url | escape }}" target="_blank" rel="noopener noreferrer" aria-label="Paper for {{ project.title | escape }}">Paper</a>
              <a href="{{ paper.code_url | escape }}" target="_blank" rel="noopener noreferrer" aria-label="Code for {{ project.title | escape }}">Code</a>
            {% elsif project.code_url %}
              <a href="{{ project.code_url | escape }}" target="_blank" rel="noopener noreferrer" aria-label="Code for {{ project.title | escape }}">Code</a>
            {% else %}
              <a href="{{ '/cv/' | relative_url }}#downloads">View portfolio</a>
            {% endif %}
          </div>
        </div>
      </section>
    </div>
  {% endfor %}
</div>
{% endfor %}
