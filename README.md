# Princes May Tapang — Personal BSEMC Portfolio

A static personal portfolio built with semantic HTML and a single external CSS file.
No JavaScript is required. The design uses a warm editorial "creative studio" identity with
custom SVG illustrations.

## Pages and sections

- `index.html` — the complete single-page portfolio
- Home / hero with name, program, school, tagline, portrait, and project links
- About Me
- Skills and Tools
- Projects (two featured projects)
- Creative Works (three original concept pieces)
- Contact
- `styles.css` — all layout, responsive, accessibility, and motion styles

## File structure

```
tapang-princes-portfolio/
├── index.html
├── styles.css
├── README.md
└── assets/
    ├── favicon.svg
    ├── profile/
    │   └── portrait.svg
    ├── projects/
    │   ├── portfolio-mockup.svg
    │   └── presentation-mockup.svg
    └── creative/
        ├── logo-design.svg
        ├── poster-design.svg
        └── social-graphic.svg
```

## Run locally

Double-click `index.html`, or serve the folder from XAMPP / any static server:

```
http://localhost/tapang-princes-portfolio/
```

All fonts are loaded from Google Fonts. If the site is opened offline, the CSS font
fallbacks (Georgia, Segoe UI, Consolas, and cursive) keep it readable.

## Publish to GitHub Pages

1. Sign in to GitHub and create a new **public** repository.
2. For a personal site, name it `username.github.io` (replace `username` with the exact
   GitHub username). Any repository name also works as a project site.
3. Upload `index.html`, `styles.css`, and the full `assets/` folder to the repository root.
   Keep `index.html` at the top level.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and the `/(root)` folder, then save.
7. Wait for the deployment to finish and open the published URL.
8. Test every navigation link, the contact link, and the layout on a phone.

For a `username.github.io` repository, the site URL is `https://username.github.io`.
For a differently named repository, it is `https://username.github.io/repository-name/`.

## Content and asset notes

- The profile portrait, project previews, logo sheet, poster, and social graphic are
  original SVG concept artwork created specifically for this portfolio, with AI-assisted
  production. They are labelled as concept/preview artwork on the site.
- Before final submission, replace any concept preview with the student's own exported
  final work where available, and update the descriptions and year if needed.
- The three typefaces used through Google Fonts (Fraunces, Manrope, Space Mono, and Caveat)
  are licensed under the SIL Open Font License.
- The phone number is included as the student's chosen professional contact detail. The
  activity sheet advises against publishing sensitive personal information; if a school
  email is available, it can replace the number inside the `contact-card--primary` link.

## Accessibility and responsive behaviour

- Semantic landmarks, one `h1`, ordered headings, and descriptive image alternatives
- Visible keyboard focus styles and a skip link
- Sticky navigation with a scrollable mobile nav row
- Responsive breakpoints down to small phones, with no horizontal page overflow
- `prefers-reduced-motion` support for the ticker, stamp, float, and reveal animations
- Colour combinations chosen for readable contrast at their sizes

## Suggested ZIP filename for submission

```
tapang-princes-portfolio.zip
```
