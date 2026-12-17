---
layout: single
title: Welcome
permalink: /
classes: wide
---

<p class="portfolio-intro-label">
  HEALTHCARE IT · LEADERSHIP · TECHNICAL EDUCATION
</p>

<p class="portfolio-intro-text">
  Hi, I am Filip! Welcome to my portfolio, where I share
  my professional journey, academic accomplishments, and
  experiences working with technology and developing others.
</p>

<!-- ==========================================
     Homepage Navigation Banners
     ========================================== -->

<nav class="portfolio-links" aria-label="Explore my portfolio">

  {% for item in site.data.home_links.links %}

  <a class="portfolio-links__item"
     href="{{ item.url | relative_url }}">

    <img
      class="portfolio-links__image"
      src="{{ item.image | relative_url }}"
      alt=""
      width="1536"
      height="1024"
      loading="lazy">

    <span class="portfolio-links__title">
      {{ item.title }}
    </span>

  </a>

  {% endfor %}

</nav>


<!-- ==========================================
     Let Us Connect
     ========================================== -->

<section class="portfolio-contact">

  <h2>Let Us Connect</h2>

  <p>
    I enjoy connecting with others who share an interest in
    technology, leadership, and continuous learning.
    Feel free to reach out to exchange ideas or discuss
    opportunities to collaborate.
  </p>

  <div class="portfolio-contact__actions">

    <a class="portfolio-contact__button portfolio-contact__button--primary"
       href="https://github.com/ma-ant-post"
       target="_blank"
       rel="noopener noreferrer">
      <i class="fab fa-github" aria-hidden="true"></i>
      GitHub
    </a>

    {% if site.email and site.email != "" %}
    {% unless site.email contains "example.com" %}
    <a class="portfolio-contact__button portfolio-contact__button--secondary"
       href="mailto:{{ site.email | escape }}">
      <i class="fas fa-envelope" aria-hidden="true"></i>
      Email Me
    </a>
    {% endunless %}
    {% endif %}

  </div>

</section>
