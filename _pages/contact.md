---
layout: page
title: contact
permalink: /contact/
description: I am looking for a PhD position starting in 2027. Questions about my work, collaborations and opportunities are very welcome.
nav: true
nav_order: 5

# Optional contact form, powered by Formspree (free tier: 50 messages/month).
# 1. Sign up at https://formspree.io and create a form.
# 2. Paste the form ID (the part after formspree.io/f/) below.
# Leave it empty to hide the form.
formspree_id:
---

<div class="contact-cards">
  <a class="contact-card" href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}" target="_blank" rel="noopener">
    <i class="fa-brands fa-linkedin fa-2x"></i>
    <span class="contact-card__label">LinkedIn</span>
    <span class="contact-card__hint">Connect with me</span>
  </a>
  <div class="contact-card">
    <i class="fa-solid fa-envelope fa-2x"></i>
    <span class="contact-card__label">{% al_email_protect_link site.data.socials.email %}</span>
    <span class="contact-card__hint">Click to copy my email address</span>
  </div>
  {% if site.data.socials.github_username %}
  <a class="contact-card" href="https://github.com/{{ site.data.socials.github_username }}" target="_blank" rel="noopener">
    <i class="fa-brands fa-github fa-2x"></i>
    <span class="contact-card__label">GitHub</span>
    <span class="contact-card__hint">Code for my projects</span>
  </a>
  {% endif %}
</div>

{% if page.formspree_id %}

### Send me a message

<form class="contact-form" action="https://formspree.io/f/{{ page.formspree_id }}" method="POST">
  <label>Your name <input type="text" name="name" required></label>
  <label>Your email <input type="email" name="email" required></label>
  <label>Message <textarea name="message" rows="6" required></textarea></label>
  <input type="text" name="_gotcha" style="display:none" tabindex="-1" autocomplete="off">
  <button type="submit">Send</button>
</form>
{% endif %}

<style>
  .contact-cards { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1rem; margin: 1.5rem 0 2rem; }
  .contact-card {
    display: flex; flex-direction: column; align-items: center; gap: 0.4rem; padding: 1.5rem 1rem; text-align: center;
    background: var(--global-card-bg-color); border: 1px solid var(--global-divider-color); border-radius: 10px;
    color: var(--global-text-color); text-decoration: none;
  }
  .contact-card i { color: var(--global-theme-color); }
  a.contact-card:hover { border-color: var(--global-theme-color); text-decoration: none; }
  .contact-card__label { font-weight: 600; }
  .contact-card__hint { font-size: 0.85rem; color: var(--global-text-color-light); }
  .contact-form { display: grid; gap: 0.9rem; max-width: 560px; }
  .contact-form label { display: grid; gap: 0.3rem; font-weight: 500; }
  .contact-form input, .contact-form textarea {
    font: inherit; padding: 0.5rem 0.7rem; border-radius: 6px; border: 1px solid var(--global-divider-color);
    background: var(--global-card-bg-color); color: var(--global-text-color);
  }
  .contact-form button {
    justify-self: start; padding: 0.5rem 1.4rem; border: 0; border-radius: 999px; cursor: pointer;
    background: var(--global-theme-color); color: var(--global-hover-text-color); font-weight: 600;
  }
</style>
