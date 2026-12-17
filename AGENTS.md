# nafilah.app website

Jekyll site for nafilah.app (landing page, privacy, terms, feedback), served by GitHub Pages from
`master` (CNAME `nafilah.app`). Pushing to `master` publishes. Part of the Nafilah workspace: read
`../AGENTS.md` first.

- Home page: `_layouts/default.html`; its features and languages are lists in `_config.yml`.
  Other pages: `_pages/` (`terms.md`, `feedback.md`). The app links to `/` and `/terms/`: keep those URLs.
- Styles: `assets/site.css`, plain CSS, light and dark. No JavaScript, web fonts or third-party requests.
- The hero's arches are the vector shapes from the owner's own header art,
  `~/Documents/Projects/Nafilah/Brand/Header Art/header.ai`. Don't use the generated ones in
  `App Store/Product Page Header/`.
- Phone images: `assets/phone-light.webp` and `phone-dark.webp` (900 px wide), a home screen screenshot
  from an iPhone 17 Pro Max simulator (location Chicago) inside the frame in
  `~/Documents/Projects/Nafilah/App Store/Device Frames/`. The screen sits at +75+66 in the frame.
  `assets/social.png` is the link preview image.
- Preview locally only if needed (`bundle exec jekyll serve`); the site rarely changes.
