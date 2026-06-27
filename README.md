# Kultur_Kiosk_Landing_on_grid

Landing page for **Kultur Kiosk** — a one-day culture event in the Jungbusch quarter of Mannheim.

> Kunst · Fotografie · Handmade · Mode · Food · Musik · Workshops · Lesung
> Sonntag, 12. Juli 2026 · 13–19 Uhr · Holzstraße 11, 68159 Mannheim · Eintritt frei

## About

A single-file static landing page on a dark, grid-based design. Built from the original
three-page event flyer. Includes the two workshops (Beginner DJ Workshop · Ferry Tales,
and the analog photography workshop "Von der Fotografie zum Bild" by Bianca Staff),
location with map link, and sponsor credits.

## Structure

| File | Purpose |
|------|---------|
| `index.html` | The entire landing page (HTML + inline CSS) |
| `favicon.svg` | KK favicon |
| `og-image.png` | Social-share preview image (the original poster) |

## Local preview

```bash
python3 -m http.server 8765
# open http://localhost:8765
```

## Deploy

Deployed as a static site on [Vercel](https://vercel.com):

```bash
npx vercel        # preview deploy
npx vercel --prod # promote to production
```

---
Flyer: benyhill.cc
