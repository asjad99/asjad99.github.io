
---
layout: page
permalink: /blog-posts/
title: "Blog"
nav: true
nav_order: 1
---
 
{% assign posts = site.posts | where_exp: "post", "post.tags contains '#blog'" %}
{% assign years = posts | group_by_exp: "post", "post.date | date: '%Y'" %}
 
<div class="blog-index">
  {% for year in years %}
  <section class="blog-year">
    <h2 class="blog-year-label">{{ year.name }}</h2>
    <ul class="blog-rows">
      {% for post in year.items %}
      <li>
        <a class="blog-row" href="{{ post.url | relative_url }}">
          <time class="blog-date" datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%b %d" }}</time>
          <span class="blog-title">{{ post.title }}</span>
        </a>
      </li>
      {% endfor %}
    </ul>
  </section>
  {% endfor %}
</div>
<style>
  .blog-index {
    --blog-mono: ui-monospace, "SF Mono", "JetBrains Mono", Menlo, Consolas, monospace;
    padding-top: 0.5rem;
  }
  .blog-year {
    display: grid;
    grid-template-columns: 5.5rem 1fr;
    column-gap: 0.5rem;
    margin-bottom: 2.5rem;
  }
  .blog-index h2.blog-year-label {
    font-family: var(--blog-mono);
    font-size: 0.95rem;
    font-weight: 400;
    letter-spacing: 0.04em;
    color: var(--global-text-color-light);
    margin: 0;
    padding-top: 0.9rem;
  }
  .blog-rows {
    list-style: none;
    margin: 0;
    padding: 0;
    border-top: 1px solid var(--global-divider-color);
  }
  .blog-rows li {
    border-bottom: 1px solid var(--global-divider-color);
    margin: 0;
    padding: 0;
  }
  .blog-row {
    display: grid;
    grid-template-columns: 6.5rem 1fr;
    align-items: baseline;
    column-gap: 1rem;
    padding: 0.8rem 0;
    color: var(--global-text-color);
    text-decoration: none;
  }
  .blog-date {
    font-family: var(--blog-mono);
    font-size: 0.8rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: var(--global-text-color-light);
    white-space: nowrap;
  }
  .blog-title {
    font-size: 1.3rem;
    line-height: 1.3;
  }
  .blog-row:hover .blog-title {
    color: var(--global-theme-color);
  }
  @media (max-width: 640px) {
    .blog-year {
      display: block;
    }
    .blog-index h2.blog-year-label {
      padding: 0 0 0.5rem;
    }
    .blog-row {
      grid-template-columns: 1fr;
      row-gap: 0.15rem;
    }
    .blog-title {
      font-size: 1.15rem;
    }
  }
</style>
