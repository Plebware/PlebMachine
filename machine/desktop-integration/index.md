---
layout: default
title: "Desktop Integration."
description: "How PlebMachine works with Linux desktop environments, especially Xfce, while respecting the user's existing configuration."
---

<div class="pw-home">
  <section class="pw-hero pw-hero-single"><div class="pw-hero-copy">
    <p class="pw-eyebrow">PlebMachine / Desktop Integration</p><h1>Desktop Integration.</h1>
    <p class="pw-hero-lead">How PlebMachine works with Linux desktop environments, especially Xfce, while respecting the user's existing configuration.</p>
    <div class="pw-actions">
      <a class="pw-button" href="{{ '/machine/' | relative_url }}">Browse all PlebMachine sections →</a>
      <a class="pw-button pw-button-secondary" href="{{ '/' | relative_url }}">PlebMachine home</a>
    </div>
  </div></section>
  <section class="pw-section" aria-labelledby="section-reading">
    <div class="pw-section-head"><div><p class="pw-eyebrow">Articles and resources.</p><h2 id="section-reading">Latest in Desktop Integration.</h2></div></div>
    {% assign project_section_path = page.path | remove: '/index.md' | append: '/' %}
    {% assign project_section_posts = '' | split: '' %}
    {% for post in site.posts %}{% if post.path contains project_section_path %}{% assign project_section_posts = project_section_posts | push: post %}{% endif %}{% endfor %}
    {% assign project_section_posts = project_section_posts | sort: 'date' | reverse %}
    {% if project_section_posts.size > 0 %}
      <div class="pw-article-grid">{% for post in project_section_posts %}
        <article class="pw-article-card"><span class="pw-article-mode">PlebMachine · Desktop Integration</span><h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>{% if post.description %}<p>{{ post.description | escape }}</p>{% elsif post.excerpt %}<p>{{ post.excerpt | strip_html | truncate: 150 }}</p>{% endif %}<a class="pw-read-link" href="{{ post.url | relative_url }}">Read more →</a></article>
      {% endfor %}</div>
    {% else %}<p class="pw-section-intro">This section is ready for its first articles and resources. New material filed here will appear automatically.</p>{% endif %}
  </section>
</div>
