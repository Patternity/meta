# Project Cards and Pages — Patternity

This document defines how the README of a public Patternity repository
describes the project to the organization website, https://patternity.dev/.

The key words MUST, MUST NOT, SHOULD and MAY are used as in RFC 2119.

---

## Purpose

The README is the single source of a project's public description.
The website reads it and produces three views:

| View | Where | Built from |
| --- | --- | --- |
| Mini card | first screen of the website | name, tagline, status |
| Large card | repository list | name, status, description, links |
| Project page | see below | the project's own site, or a page built from the README |

Stars, forks, watchers and the version are added automatically.

All markup is optional. An unmarked repository still gets both cards: the
repository name and the first paragraph of its README are used.

---

## Project page

The project page is chosen in this order:

1. **The project's own site.** When GitHub Pages is enabled for the
   repository and opens as a web page, that site is the project page. It is
   detected automatically and needs no markup. A custom domain is followed.
2. **A page built from the README** at `https://patternity.dev/<address>/`,
   when the README sets `site-landing` and marks at least one section.
3. **The repository on GitHub**, otherwise.

The cards link to the project page.

---

## Fields

A field is an HTML comment, which GitHub does not show:

```markdown
<!-- site-name: Proof-of-Game -->
```

The same field MAY wrap visible text instead, so that it is not repeated:

```markdown
<!-- site-description -->
Text that readers of the README also see.
<!-- /site-description -->
```

| Field | Value | Without it |
| --- | --- | --- |
| `site-name` | public name of the project | repository name |
| `site-tagline` | one sentence, up to 130 characters | shortened description |
| `site-description` | one or two sentences, up to 240 characters | first paragraph of the README, then the GitHub description |
| `site-status` | state of the project, for example `Draft v1` | not shown |
| `site-track` | `protocol`, `applied` or `engineering` | not shown |
| `site-links` | Markdown links: `[Specification](SPEC.md) [Demo](https://…)` | none |
| `site-image` | one Markdown image: `![What it shows](docs/screen.png)` | none |
| `site-landing` | address of the page: lowercase letters, digits, hyphens | no page is built |

Each field MUST be set at most once. Longer texts are shortened. Name,
tagline, description and status are plain text.

`site-track`, `site-image` and `site-landing` affect only the page built from
the README.

---

## Sections

Sections form the body of the page built from the README, in README order.

A visible section wraps existing README content. Its first heading becomes
the section title:

```markdown
<!-- site-section -->
## How it works

Text, lists, tables, code and images.
<!-- /site-section -->
```

`<!-- site-section: Another title -->` sets a different title for the site.

A hidden section exists only on the site. The title is on the first line:

```markdown
<!-- site-section: Why it exists
Text shown only on the website. **Markdown** works here.
-->
```

A hidden section MUST NOT contain `-->`, because it ends the comment.
Sections MUST NOT be nested.

Relative links and images work as in the README. Diagrams that GitHub draws
from code, such as Mermaid, appear as code: use an image instead. Alerts
(`[!NOTE]`) and task lists lose their special look and SHOULD NOT be used in
sections.

---

## Rules

- Website text MUST be in English. A README in another language SHOULD use
  hidden fields and hidden sections.
- Text MUST follow `STYLE.md` and `AI_GUIDE.md`, and MUST NOT claim more than
  the repository documents.
- `site-status` MUST be updated together with the state of the project.
- An address MUST be unique, MUST NOT be `assets` or `index`, and MUST NOT
  equal the name of a repository with GitHub Pages enabled: GitHub serves
  that repository's site there. It SHOULD NOT change after publication.
- A page SHOULD have three to five sections: what the project is, how it
  works, how to try it, what is not finished.

Markup inside code blocks is ignored, so it can be shown as an example.
A mistake never stops the website: the build prints a warning and leaves out
the incorrect part.

---

## Template

```markdown
<!-- site-name: Project Name -->
<!-- site-tagline: What it does, in one sentence. -->
<!-- site-description: What it does and for whom, in one or two sentences. -->
<!-- site-status: Experimental -->
<!-- site-track: engineering -->
<!-- site-links: [Documentation](docs/README.md) -->
<!-- site-image: ![What the image shows](docs/screenshot.png) -->
<!-- site-landing: project-name -->

# Project Name

<!-- site-section -->
## How it works

…
<!-- /site-section -->
```

---

## Preview

From a checkout of the website repository, with a local README:

```bash
GITHUB_TOKEN=$(gh auth token) node scripts/build.mjs --readme REPOSITORY=path/to/README.md
python3 -m http.server 8000 --directory dist
```

Published changes appear on the website with its next build, within about
six hours, or after a manual run of its workflow.

---

End of document.
