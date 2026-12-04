---
layout: archive
title: "Citations"
permalink: /citations/
author_profile: true
---

{% if site.author.googlescholar %}
  You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.
{% endif %}

{% include base_path %}

{% capture rawContent -%}
  {%- include scholar.html -%}
{%- endcapture %}

{{ rawContent }}
