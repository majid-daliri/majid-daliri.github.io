---
permalink: /contact/
title: "Contact"
show_page_header: false
excerpt: "Contact me"
author_profile: false
email: "daliri [dot] majid [at] nyu.edu"
---

{% assign author = site.author %}
{% assign email_link = page.email | replace: ' [dot] ', '&#46;' | replace: ' [at] ', '&#64;' %}
{% assign icons = '/assets/contact-icons.svg' | relative_url %}
<section class="contact-card" aria-labelledby="contact-name">
  <div class="contact-card__body">
    <div class="contact-card__identity">
      <h1 id="contact-name">{{ author.name | escape }}</h1>
      <p>PhD student at NYU</p>
      <address>
        <a class="contact-card__email" href="mailto:{{ email_link }}" title="{{ email_link }}">
          <svg width="17" height="17" aria-hidden="true" focusable="false"><use href="{{ icons }}#email"></use></svg>
          <span>Email me</span>
        </a>
      </address>
    </div>
    <img class="contact-card__portrait" src="{{ author.avatar | prepend: '/images/' | relative_url }}?v={{ site.time | date: '%s' }}"
         alt="Portrait of {{ author.name | escape }}" width="970" height="940">
  </div>
  <ul class="contact-card__profiles" aria-label="Online profiles">
    {% if author.googlescholar %}
    <li><a href="{{ author.googlescholar | escape }}">
      <svg width="16" height="16" aria-hidden="true" focusable="false"><use href="{{ icons }}#googlescholar"></use></svg>
      <span>Google Scholar</span>
    </a></li>
    {% endif %}
    <li><a href="https://www.linkedin.com/in/daliri-majid">
      <svg width="16" height="16" aria-hidden="true" focusable="false"><use href="{{ icons }}#linkedin"></use></svg>
      <span>LinkedIn</span>
    </a></li>
    {% if author.github %}
    <li><a href="https://github.com/{{ author.github | escape }}">
      <svg width="16" height="16" aria-hidden="true" focusable="false"><use href="{{ icons }}#github"></use></svg>
      <span>GitHub</span>
    </a></li>
    {% endif %}
    {% if author.twitter %}
    <li><a href="https://twitter.com/{{ author.twitter | escape }}">
      <svg width="16" height="16" aria-hidden="true" focusable="false"><use href="{{ icons }}#twitter"></use></svg>
      <span>Twitter</span>
    </a></li>
    {% endif %}
  </ul>
</section>
