---
title: "Posts"
layout: archive
excerpt: "Essays and engineering notes by Serdar Doğruyol on programming languages, Crystal, iyi, Kemal, HTTP benchmarking, and open source."
permalink: /posts
author_profile: false
---

<section class="posts-section">
  <h2 class="posts-section__title">Recent Writing</h2>
  {% for post in site.posts %}
    {% assign post_year = post.date | date: "%Y" | plus: 0 %}
    {% if post_year >= 2025 %}
      {% assign words = post.content | strip_html | number_of_words %}
      {% assign minutes = words | divided_by: site.words_per_minute %}
      {% if minutes < 1 %}{% assign minutes = 1 %}{% endif %}
      <article class="post-entry">
        <div class="post-entry__meta">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
          &middot; {{ minutes }} min read
        </div>
        <h3 class="post-entry__title">
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </h3>
        <p class="post-entry__excerpt">{{ post.description | default: post.excerpt | strip_html | truncatewords: 36 }}</p>
      </article>
    {% endif %}
  {% endfor %}
</section>

<section class="posts-section">
  <h2 class="posts-section__title">Archive</h2>
  <ul class="writing-list writing-list--compact">
    {% for post in site.posts %}
      {% assign post_year = post.date | date: "%Y" | plus: 0 %}
      {% if post_year < 2025 %}
        <li class="writing-list__item">
          <a href="{{ post.url | relative_url }}" class="writing-list__title">{{ post.title }}</a>
        </li>
      {% endif %}
    {% endfor %}
  </ul>
</section>
