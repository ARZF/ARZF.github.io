# ARZF Portfolio — Technical Notes

Source for the portfolio/resume site deployed at [arzf.github.io](https://arzf.github.io).
For the profile-facing overview, see the [root README](../README.md).

## Stack

- HTML5
- CSS3 (custom properties for dark/light theming, Flexbox/Grid for layout)
- Vanilla JavaScript (no frameworks, no build step)

## Deployment

Served via GitHub Pages from the `/docs` directory on the `main` branch, using the
GitHub Actions workflow at `.github/workflows/deploy.yml`.

**To update the live site:**
1. Edit files in `/docs`.
2. Commit and push to `main`.
3. The Actions workflow deploys automatically; changes are live within a few minutes.

> **Note:** GitHub Pages only uses one deployment source at a time. Confirm in
> **Settings → Pages** that the source is set to **"GitHub Actions"** — if it's set to
> "Deploy from a branch" instead, the workflow and the branch-based deploy can conflict
> or serve stale content.

## Local development

No build step required.

```bash
# Python
python -m http.server 8000 --directory docs

# or Node
npx serve docs
```

Then visit `http://localhost:8000`.

## File structure

```
docs/
├── index.html      # Page structure and content
├── styles.css       # All styling, incl. dark/light theme variables
├── script.js        # Theme toggle, smooth scroll, scroll-reveal animation
└── assets/          # resume.pdf and any images go here
```

## Design decisions

- **Color:** near-black background (`#0a0a0a`), off-white text (`#e0e0e0`), deep teal
  accent (`#00bcd4`).
- **Typography:** system font stack — no web font loading, no FOUC.
- **Layout:** mobile-first, 360px–1920px+.
- **Motion:** fade/slide-in on scroll, hover-lift on cards; kept subtle by design.
- **Accessibility:** semantic HTML, ARIA labels, keyboard-operable theme toggle,
  proper heading hierarchy.

## Open TODOs


- [ ] Add the actual resume PDF at `docs/assets/resume.pdf` and wire up the download link.
- [ ] Replace placeholder (`#`) project links with real GitHub repo URLs.
- [ ] Optional: unauthenticated GitHub API call for live stats, with rate-limit fallback.
- [ ] Optional: custom domain — add a `CNAME` file to `docs/` if one is acquired.

## Credits

Icons: inline SVG (GitHub, LinkedIn, email).
Fonts: system stack.
