# ACM CTF 2.0 Website Wiki

This wiki documents the structure, design direction, and implementation plan for the **ACM CTF 2.0** event website.

---

## Project Overview

The ACM CTF 2.0 website is a static event website built for the ACM club event at **Prince Sultan University** in collaboration with **CCIS**.

The site is designed to:
- present the event clearly and professionally
- provide workshop and event information
- organize external learning resources
- communicate rules, schedule, and FAQs
- reflect a cybersecurity / CTF visual identity

---

## Design Direction

The website uses a:

- dark navy background
- subtle grid / blueprint overlay
- cyan glowing accents
- minimal futuristic typography
- structured rectangular panels
- cybersecurity-themed visual style

### Key visual notes
- The homepage hero is centered and bold
- The main title includes a subtle glitch effect
- The layout should remain clean, readable, and responsive
- The design should feel official, not overly flashy

---

## Site Structure

The website uses the following 8-page structure:

1. **Home**  
   Hero section, countdown, event details, categories, and CTA

2. **Schedule**  
   Timeline of the event and workshop flow

3. **Workshop**  
   Official workshop page for the single live session

4. **Resources**  
   External videos, tools, platforms, and writeups by category

5. **Challenges**  
   Category previews and practice links only

6. **Rules**  
   Event rules, conduct, and participation requirements

7. **FAQ**  
   Common questions and answers

8. **About**  
   ACM PSU, CCIS, organizers, and event context

---

## Content Rules

### Workshop
The **Workshop** page is for the club’s official workshop content only.

It may include:
- workshop title
- short description
- learning outcomes
- button linking to the tutorial HTML page

### Resources
The **Resources** page is for **external** materials only.

It may include:
- YouTube videos
- articles
- tools
- CTF platforms
- writeups

These should be organized by category such as:
- Cryptography
- Web
- Forensics
- OSINT

### Challenges
The **Challenges** page must **not** include actual challenge answers or private event solutions.

It should include:
- category previews
- skill expectations
- practice recommendations
- external preparation links

---

## Technical Approach

This website is built as a **static site** for GitHub Pages.

### Stack
- HTML
- CSS
- JavaScript

### Requirements
- fully static
- responsive
- lightweight
- easy to edit
- GitHub Pages compatible

---

# ACM CTF 2.0 Website Wiki

This wiki documents the structure, design direction, and implementation plan for the **ACM CTF 2.0** event website.

---

## Project Overview

The ACM CTF 2.0 website is a static event website built for the ACM club event at **Prince Sultan University** in collaboration with **CCIS**.

The site is designed to:
- present the event clearly and professionally
- provide workshop and event information
- organize external learning resources
- communicate rules, schedule, and FAQs
- reflect a cybersecurity / CTF visual identity

---

## Design Direction

The website uses a:

- dark navy background
- subtle grid / blueprint overlay
- cyan glowing accents
- minimal futuristic typography
- structured rectangular panels
- cybersecurity-themed visual style

### Key visual notes
- The homepage hero is centered and bold
- The main title includes a subtle glitch effect
- The layout should remain clean, readable, and responsive
- The design should feel official, not overly flashy

---

## Site Structure

The website currently uses the following main navigation structure (defined in `mkdocs.yml`):

1. **Home** (`index.md`)  
   Hero section, countdown, event details, categories, and CTA

2. **Schedule** (`schedule.md`)  
   Timeline of the event and workshop flow

3. **Workshop** (`workshop.md`)  
   Official workshop page for the single live session

4. **Resources** (`resources.md`)  
   External videos, tools, platforms, and writeups by category

5. **Challenges** (`challenges.md`)  
   Category previews and practice links only

6. **Rules** (`rules.md`)  
   Event rules, conduct, and participation requirements

7. **FAQ** (`faq.md`)  
   Common questions and answers

8. **About** (`about.md`)  
   ACM PSU, CCIS, organizers, and event context

9. **Products** (`products.md`)  
   Additional supporting or structured content page

---

## Content Rules

### Workshop
The **Workshop** page is for the club’s official workshop content only.

It may include:
- workshop title
- short description
- learning outcomes
- button linking to tutorial pages

---

### Resources
The **Resources** page is for **external** materials only.

It may include:
- YouTube videos
- articles
- tools
- CTF platforms
- writeups

These should be organized by category such as:
- Cryptography
- Web
- Forensics
- OSINT

---

### Challenges
The **Challenges** page must **not** include actual challenge answers or private event solutions.

It should include:
- category previews
- skill expectations
- practice recommendations
- external preparation links

---

## Technical Approach

This website is built using **MkDocs** with the **Material for MkDocs** theme and deployed through **GitHub Pages**.

### Stack
- Markdown (content)
- HTML (templates/overrides)
- CSS (custom styling)
- JavaScript (custom behavior)

### Key characteristics
- fully static
- responsive
- lightweight
- easy to edit and maintain
- documentation-style architecture

---

## Content Architecture

### Main navigation pages
- `index.md`
- `schedule.md`
- `workshop.md`
- `resources.md`
- `challenges.md`
- `rules.md`
- `faq.md`
- `about.md`
- `products.md`

### Supporting tutorial pages
- `tutorial.md`
- `tutorial-crypto.md`
- `tutorial-web.md`
- `tutorial-forensics.md`
- `tutorial-osint.md`

These are linked from the Workshop page and are not part of the main navigation.

---

## Customization Layer

Custom UI and behavior are implemented using override files:

- `docs/overrides/main.html`
- `docs/overrides/main.css`
- `docs/overrides/main.js`

These files control:
- layout customization
- styling overrides
- interactive behavior

---

## Notes

- This is a **static documentation-style website**, not a backend application
- Content is written primarily in Markdown
- Layout and styling are controlled through the override layer
- The `site/` directory contains generated build output
- Navigation is managed centrally in `mkdocs.yml`
