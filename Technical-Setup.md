# Technical Setup

This page documents the actual technical structure of the ACM CTF 2.0 website project.

---

## Framework

The website is built using **MkDocs** with the **Material for MkDocs** theme.

It is deployed as a static site through **GitHub Pages**.

---

## Project Configuration

### Site Metadata

- **Site name:** ACM CTF 2.0
- **Site description:** Official website for ACM CTF 2.0 cybersecurity competition
- **Site URL:** https://shoug-alomran.github.io/acm-ctf2-web/
- **Repository URL:** https://github.com/Shoug-Alomran/acm-ctf2-web
- **Repository name:** acm-ctf2-web

---

## Theme Setup

The site uses the **Material** theme with custom overrides.

### Theme configuration
- **Theme:** Material for MkDocs
- **Custom overrides directory:** `docs/overrides`
- **Favicon:** `image/index/acm.png`

### Color palette
- **Scheme:** slate
- **Primary:** cyan
- **Accent:** blue

### Fonts
- **Text font:** Barlow
- **Code font:** Share Tech Mono

### Enabled features
- `navigation.tracking`
- `navigation.top`
- `content.code.copy`
- `content.tooltips`

---

## Build Hook

The project uses a custom build hook:

- `build_hooks.py`

Configured through:

```yaml
hooks:
  - build_hooks.py
````

---

## Navigation Structure

The site currently uses the following navigation:

* Home → `index.md`
* Schedule → `schedule.md`
* Workshop → `workshop.md`
* Resources → `resources.md`
* Challenges → `challenges.md`
* Rules → `rules.md`
* FAQ → `faq.md`
* About → `about.md`
* Products → `products.md`

---

## Markdown Extensions

The site uses the following Markdown extensions:

* `pymdownx.superfences`
* `pymdownx.tabbed`
* `pymdownx.details`
* `pymdownx.highlight`
* `attr_list`
* `md_in_html`

These extensions support enhanced formatting, tabs, expandable sections, code highlighting, and HTML inside Markdown.

---

## Extra Site Data

The following event metadata is configured under `extra`:

* **Date:** April 25, 2026
* **Time:** 10:00 AM - 1:00 PM
* **Location:** Auditorium B105, 2nd Floor

The site also includes a GitHub social link.

---

## Plugins

The project currently uses:

* `search`

---

## Copyright

```text
© 2026 ACM CTF 2.0 · ACM Student Chapter · Prince Sultan University
```

---

## Actual Project Structure

```text
acm-ctf2-web/
├── .github/
├── .vscode/
├── docs/
│   ├── assets/
│   ├── image/
│   │   └── index/
│   │       └── acm.png
│   ├── overrides/
│   │   ├── main.css
│   │   ├── main.html
│   │   └── main.js
│   ├── about.md
│   ├── challenges.md
│   ├── faq.md
│   ├── index.md
│   ├── products.md
│   ├── resources.md
│   ├── rules.md
│   ├── schedule.md
│   ├── tutorial-crypto.md
│   ├── tutorial-forensics.md
│   ├── tutorial-osint.md
│   ├── tutorial-web.md
│   ├── tutorial.md
│   └── workshop.md
├── site/
├── .gitignore
├── build_hooks.py
├── mkdocs.yml
├── README.md
└── requirements.txt
```

---

## Content Architecture

### Primary navigation pages

These pages are part of the main site navigation:

* `index.md`
* `schedule.md`
* `workshop.md`
* `resources.md`
* `challenges.md`
* `rules.md`
* `faq.md`
* `about.md`
* `products.md`

### Tutorial pages

These pages support workshop/tutorial content:

* `tutorial.md`
* `tutorial-crypto.md`
* `tutorial-web.md`
* `tutorial-forensics.md`
* `tutorial-osint.md`

### Custom styling and behavior

Custom UI behavior is handled through override files:

* `docs/overrides/main.css`
* `docs/overrides/main.html`
* `docs/overrides/main.js`

---

## Notes

* This is a **static documentation-style website**, not a backend application
* Content is primarily written in Markdown
* Styling and layout behavior are customized through the override layer
* The `site/` directory contains generated build output
* The project is designed to remain lightweight, editable, and compatible with GitHub Pages