# Page Structure

This page defines the structure and purpose of each page in the ACM CTF 2.0 website.

---

## Main Navigation Pages

### 1. Home (`index.md`)
Purpose:
- Introduce the event
- Present the visual identity
- Provide the most important event details

Content:
- Hero section
- Date, time, and location
- Challenge categories
- Event description
- Reminder to bring a laptop
- CTA buttons

---

### 2. Schedule (`schedule.md`)
Purpose:
- Show the event flow and timeline

Content:
- Workshop timing
- Competition timing
- Important schedule milestones
- Any transition or break periods

---

### 3. Workshop (`workshop.md`)
Purpose:
- Present the official workshop content

Notes:
- This remains singular because there is only one workshop page in the main nav

Content:
- Workshop title
- Description
- Learning outcomes
- Links to supporting tutorial material

---

### 4. Resources (`resources.md`)
Purpose:
- Provide external learning materials

Content:
- Videos
- Tools
- Practice platforms
- Articles and writeups

Organization:
- Cryptography
- Web
- Forensics
- OSINT

---

### 5. Challenges (`challenges.md`)
Purpose:
- Prepare participants for the event categories

Content:
- Category previews
- Skill expectations
- Practice recommendations

Important:
- Do not include challenge answers or official event solutions

---

### 6. Rules (`rules.md`)
Purpose:
- Define event participation rules and constraints

Content:
- Allowed tools
- Team or participation rules
- Conduct expectations
- Submission rules

---

### 7. FAQ (`faq.md`)
Purpose:
- Answer common participant questions

Content:
- Event logistics
- Technical requirements
- Participation details
- Common concerns

---

### 8. About (`about.md`)
Purpose:
- Provide organizational and event context

Content:
- ACM PSU
- CCIS
- Organizers
- Event purpose and identity

---

### 9. Products (`products.md`)
Purpose:
- Support additional linked or related content in the project navigation

Content:
- Any supplementary offerings, linked materials, or structured supporting content associated with the website

---

## Supporting Tutorial Pages

These are not part of the main navigation, but they support workshop/tutorial content:

- `tutorial.md`
- `tutorial-crypto.md`
- `tutorial-web.md`
- `tutorial-forensics.md`
- `tutorial-osint.md`

These pages can be linked from the Workshop page or other internal content as needed.

---

## Structural Notes

- Main navigation is defined in `mkdocs.yml`
- Primary page content is written in Markdown
- Shared styling and behavior are handled through the overrides layer
- The website follows a documentation-style structure rather than a traditional dynamic application structure