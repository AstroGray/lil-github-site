---
layout: default
title: Home
---

# Welcome to My Lil Blog

A place for my thoughts, projects, and things I'm learning.

---

## Recent Posts

{% for post in site.posts %}
- **[{{ post.title }}]({{ post.url | relative_url }})** — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
