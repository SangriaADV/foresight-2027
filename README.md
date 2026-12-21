# 2027, a value shift · Sangría Foresight 2027

A scrolling web experience of Sangría's Foresight 2027 POV. It is a static page hosted on GitHub Pages and embedded on Wix at **www.sangria.agency/2027**, the same way Above the Noise is embedded at sangria.agency/atn.

```
docs/ ──(push to main)──> GitHub Action ──> GitHub Pages ──> Wix page /2027 (full-screen embed)
```

## What's in here

- `docs/index.html`: the whole site (HTML, CSS and JS in one file). Fonts load from Google Fonts (Inter Tight).
- `docs/img/`: the masthead portrait (`face.jpg`), the six "Coming in 2027" photos and the intro logo video (`breathe.mp4`).
- `.github/workflows/pages.yml`: publishes `docs/` to GitHub Pages on every push to `main` that touches `docs/`.

Images are AI-generated in Canva. The data deck behind "The gap, in numbers" is internal: the page cites figures with credits and never reproduces its charts.

## One-time setup

1. **Repo settings → Pages → Source: GitHub Actions.**
2. Go to **Actions → "Publish to GitHub Pages" → Run workflow** (or push any change to `docs/`).
3. The site is then live at https://sangriaadv.github.io/foresight-2027/

## Wix: the /2027 page

Wix has no folders, so "/2027" is a page whose URL slug is `2027`.

1. In the Wix editor for sangria.agency, **add a new blank page** named `2027`.
2. Page settings → **SEO basics → URL slug: `2027`**. Set the page title to "2027, a value shift · Sangría" and, if you want, hide it from the site menu.
3. Hide the site header and footer on this page (the experience has its own nav), and make the page background `#110b0b`.
4. **Add → Embed code → Embed a site**, paste the GitHub Pages URL, then:
   - stretch it to full width, with no margins;
   - set its height to the full screen: `100vh` in Wix Studio, or about 900 px in the classic editor;
   - pin it to the top of the page.
   The page scrolls inside the embed, so its pinned sections, scroll effects and the "Back to top" button all work inside the frame.
5. Publish, then open www.sangria.agency/2027 on desktop and on a phone.

## Making changes

Edit `docs/index.html` (or swap files in `docs/img/`), commit and push to `main`. The action republishes in about a minute, and the Wix page picks it up on the next load because it embeds the live URL.
