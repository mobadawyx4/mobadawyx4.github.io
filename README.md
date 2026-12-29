# mobadawyx4.github.io

Personal homepage of **Mohamed Badawy** — Bug Hunter & Cybersecurity Student.

Live at: <https://mobadawyx4.github.io/>

## What this site is

A dark, minimal, static personal homepage with:

- A top navigation bar (`MOBADAWYx4`, Projects, About)
- A centered hero: circular portrait, name, title, and social links
  (GitHub, LinkedIn, Facebook, X, Bugcrowd, Medium)
- A **Projects** section with four project cards (featured: Tasmee3 — سمّع; then MetaClean, bug-bounty-toolkit, VideoMusicRemover AI)
- An **About** section
- A simple 404 page

Built with plain HTML/CSS — no build step, no JavaScript, no external requests,
no CDN, no webfonts, no analytics. A restrictive Content-Security-Policy meta tag
is set on every page.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Main page |
| `styles.css` | All styles (dark theme, accent `#f1c15b`, responsive, `prefers-reduced-motion` support) |
| `404.html` | Custom GitHub Pages 404 page |
| `assets/photo.webp` | 640×640 portrait (WebP, metadata stripped) |
| `assets/favicon.svg` | Site icon |
| `assets/tasmee3-logo.png` | Tasmee3 (سمّع) logo used on the featured project card (512×512 PNG, from the Tasmee3 repo) |
| `README.md` | This file |

## How to update

1. Edit `index.html` (text, links, project cards) and/or `styles.css` (design).
2. Preview locally:

   ```bash
   python3 -m http.server 8000
   # then open http://localhost:8000/
   ```

3. Commit and push to `main`:

   ```bash
   git add -A
   git commit -m "Describe the change"
   git push
   ```

GitHub Pages serves this repository from the root of the `main` branch, so the
site redeploys automatically after each push.

## Photo replacement

When replacing `assets/photo.webp`:

- Use a square image, **640×640**, WebP, ideally under 120 KB.
- **Strip all metadata before publishing** (no EXIF/GPS/XMP/IPTC). The published
  copy must carry no location or camera data.
  - `exiftool -all= assets/photo.webp`
  - Or export from Pillow without passing `exif`/`icc_profile` and re-run
    `exiftool -all=` afterwards.
- Verify the result:

  ```bash
  exiftool -s -G1 -a -u -ImageSize -FileSize -EXIF:all -GPS:all assets/photo.webp
  ```

  Only `ImageSize`, `FileSize`, and `MIMEType` should be reported.
- Never commit the original photo with EXIF/GPS data.
- Update the `og:image`/`twitter:image` alt text in `index.html` if the portrait
  changes.
