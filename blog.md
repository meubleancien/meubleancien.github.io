---
title: Blog
layout: blog
permalink: /blog/
---

# Posts

{% for post in site.posts %}
<p>
  <small>{{ post.date | date: "%b %-d, %Y" }}</small><br>
  <a href="{{ post.url | relative_url }}"><b>{{ post.title }}</b></a>
</p>
{% endfor %}
