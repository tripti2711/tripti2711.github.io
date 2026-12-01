# Portfolio website

Static site, plain HTML/CSS/JS with no build step and nothing to install. Fonts load from Google Fonts.

```
index.html        homepage
case-study.html   AI SQL Assistant case study
assets/styles.css design system (same tokens as the Figma file)
assets/site.js    mobile menu + reveal-on-scroll
```

## Before publishing: replace the placeholders

Search both HTML files for `[` and replace:

- `[Dates]`, `[Company]`, `[University]`, `[Role]`, `[Organisation]`: experience
- `[University] · [Year]` and `[Add publications…]`: research section
- `[your-email]`, `[linkedin-url]`, `[github-url]`, `[scholar-url]`: contact buttons
- `[Project 3 — …]`: third project card (or delete the card)
- `[Your role…]`, `[Start – end]`: case study hero
- Portrait: put a photo at `assets/portrait.jpg` and swap the `.portrait` div for
  `<img src="assets/portrait.jpg" alt="Tripti Garg" style="border-radius:8px">`
- Screenshots: put images in `assets/` and swap each `.shot` div for an `<img>`.
  Use synthetic or anonymised data only.

Keep the honesty rules: status tags only where verified, the "Design concept" label on the mock-up, and no accuracy numbers until a real evaluation has run.

## Publish free on GitHub Pages (about 10 minutes)

1. Create a GitHub account if you don't have one.
2. Create a **new public repository** named `<your-username>.github.io` (exactly that name gives you
   the address `https://<your-username>.github.io`).
3. Upload the **contents** of this `website` folder (not the folder itself) to the repository:
   on the repo page choose **Add file → Upload files**, drag in `index.html`, `case-study.html`,
   `README.md`, `.nojekyll` and the `assets` folder, then **Commit changes**.
4. Go to **Settings → Pages**, set **Source: Deploy from a branch**, **Branch: main / (root)**, then **Save**.
5. Wait 1–2 minutes and open `https://<your-username>.github.io`.

Every later change: edit the file on GitHub (or upload a new version) and the site updates in about a minute.

Alternatives with the same free result: drag the folder onto **app.netlify.com/drop**, or import the
repository on **vercel.com**.

## Preview locally

From this folder:

```powershell
python -m http.server 8765
```

Then open http://localhost:8765.
