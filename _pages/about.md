---
layout: about
title: About
permalink: /
#subtitle: <a href='#'>Affiliations</a>. Address. Contacts. Motto. Etc.

profile:
  align: left
  image: jungin.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p class="profile-affiliation"><a href="https://etri.re.kr/eng/sub6/sub6_0101.etri?departCode=187" target="_blank" rel="noopener noreferrer">Korea AI Safety Institute, ETRI</a></p>
  links:
    - label: jungin3486@gmail.com
      url: mailto:jungin3486@gmail.com
      icon: fa-solid fa-envelope
    - label: Google Scholar
      url: https://scholar.google.com/citations?user=jLI2V78AAAAJ&hl=ko&oi=ao
      icon: ai ai-google-scholar
    - label: GitHub
      url: https://github.com/inistory
      icon: fa-brands fa-github
    - label: LinkedIn
      url: https://www.linkedin.com/in/inistory/
      icon: fa-brands fa-linkedin
    - label: CV
      url: /assets/pdf/JunginKim_CV_AI.pdf
      download: Jungin_Kim_CV.pdf
    - label: Portfolio
      url: /assets/pdf/JunginKim_Portfolio_AI.pdf
      download: Jungin_Kim_Portfolio.pdf

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: true
  limit: 5

# latest_posts:
#   enabled: true
#   scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
#   limit: 3 # leave blank to include all the blog posts
---

## About

I am currently with the [Korea AI Safety Institute](https://etri.re.kr/eng/sub6/sub6_0101.etri?departCode=187) at the Electronics and Telecommunications Research Institute (ETRI). I study when language models and AI agents behave unsafely, and how to evaluate and improve their safety.

I completed my M.S. in Computer Science at Yonsei University in 2025, advised by [Prof. Yo-Sub Han](https://toc.yonsei.ac.kr/~emmous/) in the [Theory of Computation Lab](https://toc.yonsei.ac.kr/). I also interned at the [Statistical Artificial Intelligence Lab](https://sail.kaist.ac.kr/en) at KAIST with [Prof. Jaesik Choi](https://sail.kaist.ac.kr/en/members/jaesik). Previously, I received my B.S. in Computer Software from Sangmyung University in 2022, working with [Prof. Hyun-chul Kim](https://cosmos.smu.ac.kr/~hkim/) in the [Network Data Science Lab](https://cosmos.smu.ac.kr/).

I’m always happy to meet new people in the field or to chat about new research directions. Feel free to [reach out](mailto:jungin3486@gmail.com)!

## Research interests

- **AI Safety:** Evaluating and improving the safety of language models and AI agents
- **LLM Watermarking:** Identifying generated content and tracing its provenance

{% if page.announcements.enabled %}
{% include news.liquid limit=page.announcements.limit %}
{% endif %}

<div class="section-heading">
  <h2 id="selected-publications">Selected publications</h2>
  <a href="{{ '/publications/' | relative_url }}">All publications</a>
</div>

{% assign featured_publications = site.data.publications | where: 'selected', true %}
{% include publication_list.liquid papers=featured_publications %}

<div class="section-heading">
  <h2 id="academic-service">Academic service</h2>
</div>

<ul class="background-list service-list">
  <li>
    <div><strong>Reviewer (ACL Rolling Review)</strong><span>Association for Computational Linguistics (ACL)</span></div>
    <span class="background-year">Sep 2023–Present</span>
  </li>
</ul>
