# DAE-A SNS Landing

Static HTML + CSS build of the Figma design **"DAE-A SNS Landing — EN (1920)"**.

- Figma: https://www.figma.com/proto/xXgShVpO8ofd1OBpGgc2Q3/DAE-A-SNS-Landing?node-id=7-2
- Open `index.html` in a browser — no build step. Works with GitHub Pages.

## Structure

```
index.html
css/style.css
assets/          ← image files (export from Figma, see below)
```

## Assets to export from Figma

Select each layer in Figma → Export panel → export with the file name below into `assets/`.

| File | Figma layer | Format |
|---|---|---|
| `logo-header.svg` | Header › DAE-A SNS logo | SVG |
| `logo-footer.svg` | Footer › Brand › DAE-A SNS logo | SVG |
| `arrow-blue.svg` | Product Row (Fluoropolymer) › Arrow › icon/arrow-right | SVG |
| `arrow-cyan.svg` | Product Row (DAS-PSMT) › Arrow › icon/arrow-right | SVG |
| `arrow-green.svg` | Product Row (Recycling) › Arrow › icon/arrow-right | SVG |
| `arrow-cleanroom.svg` | Cleanroom card › Arrow › icon/arrow-right | SVG |
| `intro3-poster.jpg` | Hero › Video card › intro3 1 | JPG |
| `intro3.mp4` | Original video file (8.2s loop) | MP4 |

## Notes

- Fonts: Open Sans + Noto Sans KR from Google Fonts.
- The language switcher (中文 / 日本語 / 한국어) has no target URLs yet — set the `href`s in `index.html` when those pages exist.
- Responsive breakpoints at 1440 / 1024 / 640px were added; the Figma file only has the 1920px desktop frame.
