# Lakshmi Priya Gopalsamy — Papers, Research & Writing

Hi, I'm Priya — an engineering leader and IEEE Senior Member working at the intersection of AI systems engineering, platform architecture, and engineering management. This repository is the home for my white papers, peer-reviewed research, and technical/practitioner writing: drafts, published versions, abstracts, and links to where each piece lives publicly.

My areas of expertise are distributed systems architecture, large-scale data infrastructure, and AI-driven operations, and I lead and scale high-performing engineering teams in Fortune 500 enterprise environments.

I write about applied AI, agentic systems, AI governance and strategy, and software engineering practice — usually moving between the academic and practitioner worlds rather than staying in one lane. A single idea often shows up here in more than one form: a research paper, a conference talk, and a shorter practitioner article.

**Read it as a website:** [lakshmipriyagopalsamy.github.io/publication_repo](https://lakshmipriyagopalsamy.github.io/publication_repo/)

**Find me elsewhere:**
- Personal site / publications index: [lakshmipriyagopalsamy.com/publications](https://lakshmipriyagopalsamy.com/publications/)
- Dev.to: [dev.to/lakshmi_priyagopalsamy_e](https://dev.to/lakshmi_priyagopalsamy_e)
- Also publish via: Zenodo, Eudoxus Press, Computer Fraud & Security, Stack Overflow Blog, Medium, LinkedIn

---

## Repository structure

```
.
├── papers/    Peer-reviewed papers, research commentaries, and academic manuscripts
├── blogs/     Practitioner articles and technical blog posts
├── talks/     Conference/meetup talks — abstracts, slide outlines, scripts
├── assets/    Shared images, diagrams, and figures referenced across pieces
├── _templates/  Copy-and-fill templates for a new paper, blog post or talk
├── _layouts/, _includes/, _config.yml   Website setup (GitHub Pages / Jekyll)
├── LICENSE
└── README.md  You are here
```

Each paper, blog post, or talk gets its own subfolder named `venue-or-platform-short-title/`, containing at minimum a `README.md` with the abstract/summary, status, and links. Source files (`.md`, `.docx`, `.pdf`, slide decks) live alongside it.

## Publishing something new

1. Make a folder: `papers/<venue-short-title>/`, `blogs/<short-title>/` or `talks/<event-short-title>/`.
2. Copy the matching template from [`_templates/`](_templates/) into it as `README.md` and fill in the header (title, venue, status, date, link) and the text.
3. Commit and push to `main`. The website rebuilds in about a minute, and the new piece appears on the home page and in its section list automatically: there is no index table to edit.

To update a piece (say, a paper is accepted), change its `status`, add `date`, `link` and `doi`, and push.

To preview the site locally: `bundle install && bundle exec jekyll serve`, then open http://localhost:4000/publication_repo/.

### `papers/`
Academic and white papers — including manuscripts under review, preprints, and published versions. The [papers list](papers/README.md) is generated from each paper's header.

**A note on manuscripts under double-blind review:** full text for anything currently under double-blind review is kept out of this public repo (or in a private branch/fork) until review concludes, to preserve reviewer anonymity requirements. Only title, abstract, venue, and status are listed publicly in the meantime.

### `blogs/`
Practitioner and technical writing published on Dev.to, Medium, Stack Overflow Blog, etc., or published here first. See the [blog list](blogs/README.md).

### `talks/`
Conference and meetup talks — abstract, outline, and (once delivered) slides or recordings. See the [talks list](talks/README.md).

---

## Status legend

Used throughout the subfolder READMEs:

| Status | Meaning |
| --- | --- |
| `draft` | In progress, not yet submitted/published |
| `under review` | Submitted to a venue, awaiting decision |
| `published` | Publicly available — link included |
| `archived` | Superseded or withdrawn |

## License

Written content in this repository is licensed under [CC BY 4.0](LICENSE) unless a specific piece notes otherwise (e.g., copyright transferred to a publisher upon acceptance). Code snippets, if any, are MIT licensed.
