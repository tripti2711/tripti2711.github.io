# tripti2711.github.io

Personal portfolio of Tripti Garg: Senior AI Engineer and PhD researcher (IIT Roorkee).
Live at **https://tripti2711.github.io**.

Static site: plain HTML, CSS and a small vanilla JS file. There is no build step and no dependencies (fonts load from Google Fonts).
It is deployed by GitHub Pages from the `main` branch root.

```
index.html          home: about, experience, projects, research & publications, skills, education, contact
case-study.html     Enterprise Conversational SQL Analytics Platform (confidential-safe case study)
404.html            not-found page
assets/styles.css   design system (tokens, components, responsive rules)
assets/site.js      mobile menu + reveal-on-scroll (respects reduced motion)
robots.txt, sitemap.xml
.nojekyll           serve files as-is
```

## Content rules

- Every claim must trace to the résumé or verified project material: no invented metrics, users or outcomes.
- Client and employer engagements stay confidential: no client names, schemas, prompts, queries, data or source code.
- Professional projects, research projects and publications are kept in separate sections.
- DOIs are linked only after they have been verified at the publisher.

## Preview locally

```powershell
python -m http.server 8765
```

Open http://localhost:8765.

## Deploy

Commit and push to `main`; GitHub Pages republishes in about a minute.
