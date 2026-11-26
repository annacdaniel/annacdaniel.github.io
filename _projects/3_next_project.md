---
layout: page
title: Your next project
description: Placeholder. Copy this file to add a new project.
img: assets/img/project_placeholder.jpg
importance: 2
category: research
---

To add a project:

1. Copy this file in `_projects/` and give it a new name, e.g. `4_my_project.md`.
2. Edit the title, description, image and category at the top.
3. Export your slides from PowerPoint, Keynote or Google Slides as a PDF and put it in `assets/pdf/slides/`.
4. Show it on the page with one line:

```liquid
{% raw %}{% include pdf_slides.liquid file="assets/pdf/slides/my-project.pdf" title="My talk" %}{% endraw %}
```
