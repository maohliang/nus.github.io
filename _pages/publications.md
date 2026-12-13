---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{ site.author.googlescholar }}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}

{% assign publications = site.publications | sort: "date" | reverse %}
{% for post in publications %}
<div class="list__item" style="margin-bottom: 2em;">
  <article class="archive__item">
    <h2 class="archive__item-title"><a href="{{ base_path }}{{ post.url }}">{{ post.title | escape }}</a></h2>
    <p>Published in <i>{{ post.venue | escape }}</i>, {{ post.date | date: "%Y" }}</p>
    {% if post.excerpt and post.excerpt != empty %}
      <div class="publication-abstract" style="display: block; visibility: visible; font-size: 0.9em; line-height: 1.6; margin: 0.75em 0;">
        <strong>Abstract / Summary</strong>
        {{ post.excerpt | markdownify }}
      </div>
    {% elsif post.content and post.content != empty %}
      <div class="publication-abstract" style="display: block; font-size: 0.9em; line-height: 1.6; margin: 0.75em 0;">
        <strong>Abstract / Summary</strong>
        {{ post.content | markdownify }}
      </div>
    {% endif %}
    {% if post.citation %}<p>Recommended citation: {{ post.citation }}</p>{% endif %}
    {% if post.paperurl %}<p><a href="{{ post.paperurl | escape }}">Publication link</a></p>{% endif %}
  </article>
</div>
{% endfor %}
