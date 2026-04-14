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