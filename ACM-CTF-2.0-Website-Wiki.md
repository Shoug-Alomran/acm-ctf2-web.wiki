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

## Planned File Structure

```text
acm-ctf2-web/
├── index.html
├── schedule.html
├── workshop.html
├── resources.html
├── challenges.html
├── rules.html
├── faq.html
├── about.html
├── styles.css
├── script.js
└── assets/
    ├── images/
    ├── logos/
    └── reference/