# Wet 2 Dry

Mobile-first marketing website for **Wet 2 Dry** — a basement waterproofing and
plumbing company ("from flooded to bone dry").

## What's here
- `index.html` — the entire site. One self-contained file: no build step, no
  external JavaScript, no image dependencies (all graphics are inline SVG/CSS,
  including the animated "watch it drain" basement illustration). The only
  external request is Google Fonts.

## Run it
Open `index.html` in any browser, or serve the folder:
```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy ($0)
Works on any static host — GitHub Pages, Netlify, Cloudflare Pages, Vercel.
For GitHub Pages: Settings → Pages → deploy from the `main` branch root.

## Before going live
Phone, email, service area and hours are **placeholders** — search the file for
`(313) 555-0199`, `hello@wet2dry.example` and the hours block and replace them
with the real details. Reviews are sample copy.

## Features
- Sticky nav with mobile slide-out drawer menu
- Animated basement-draining illustration (pure CSS, reduced-motion safe)
- Sections: hero, warning signs, services, process, why-us stats, reviews, contact
- Accessible: semantic landmarks, focus styles, ARIA labels
