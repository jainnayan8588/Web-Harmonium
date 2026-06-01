# Premium Web Harmonium

A premium single-file web harmonium and Indian music practice instrument created by **Nayan Jain**.

This app includes harmonium, piano, grand piano, layered voice modes, raga highlighting, tanpura-style drone, composition playback, practice/recording tools, performance mode, FTUE guide controls, diagnostics, and embedded creator attribution.

## Creator

**Created by Nayan Jain**

The project contains visible and embedded attribution in the UI, metadata, footer, watermark, diagnostics/about sections, and source comments. Since this is a browser-based HTML app, it cannot be made technically copy-proof, but authorship has been embedded in multiple places.

## Files

```text
.
├── index.html                 # Main app, deploy this directly
├── README.md                  # Project overview and run instructions
├── CHANGELOG.md               # Build history
├── QA_CHECKLIST.md            # Manual testing checklist
├── NOTICE.md                  # Attribution and ownership notice
├── .gitignore                 # Basic git ignore rules
└── assets/screenshots/preview.png  # Optional preview screenshot, if available
```

## Running locally

You can open `index.html` directly in a browser, but for best results run a local static server:

```bash
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

## Recommended manual QA before sharing

Run through the checklist in `QA_CHECKLIST.md`, especially on:

- Chrome desktop
- Safari desktop
- Android Chrome
- iPhone Safari

## Deployment

This is a static web app. It can be deployed to:

- GitHub Pages
- Netlify
- Vercel
- Any static hosting provider

For GitHub Pages, keep `index.html` at the repository root and enable Pages from the repository settings.

## Notes

The app loads an external harmonium sample when available and includes built-in fallback/playable synthetic voices so the app remains usable if the sample fails.
