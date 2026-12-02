---
layout: page
title: Papers, research and writing
---

I'm Priya, an engineering leader and IEEE Senior Member working where AI systems engineering, platform architecture and engineering management meet. I write about applied AI, agentic systems, AI governance and strategy, and software engineering practice, moving between academic and practitioner work. One idea often shows up here as a research paper, a talk and a shorter practitioner article.

{% assign n = site.pages | where: "kind", "paper" | where_exp: "p", "p.listing != true" %}{% if n.size > 0 %}
## Papers
{% include piece-list.html kind="paper" %}
{% endif %}

{% assign n = site.pages | where: "kind", "blog" | where_exp: "p", "p.listing != true" %}{% if n.size > 0 %}
## Blog posts
{% include piece-list.html kind="blog" %}
{% endif %}

{% assign n = site.pages | where: "kind", "talk" | where_exp: "p", "p.listing != true" %}{% if n.size > 0 %}
## Talks
{% include piece-list.html kind="talk" %}
{% endif %}

---

Also on [Dev.to](https://dev.to/lakshmi_priyagopalsamy_e) and at [lakshmipriyagopalsamy.com](https://lakshmipriyagopalsamy.com/publications/). Written content is licensed under [CC BY 4.0](https://github.com/lakshmipriyagopalsamy/publication_repo/blob/main/LICENSE) unless a piece says otherwise.
