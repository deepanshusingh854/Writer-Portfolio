# Deepanshu Kumar Singh – Writer Portfolio

A static one-page site (HTML, CSS, vanilla JS). No build step, no backend.

```
index.html          all content
css/style.css       design (colours are variables at the top)
js/main.js          nav highlighting only
assets/favicon.svg
assets/images/      placeholder SVGs: replace with your photos
```

## Deploy on GitHub Pages
1. Create a GitHub repository (e.g. `portfolio`) and upload everything in this folder, keeping `index.html` in the root.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute, the site is live at `https://YOUR-USERNAME.github.io/portfolio/`.

## Replace placeholders
Search `index.html` for `REPLACE`, `your-email` and `TODO`.

| What | Where |
|---|---|
| Portrait | Save as `assets/images/hero-portrait.jpg` (square, ~1200px), then change the `src` in the hero `<img>` |
| Book cover | `assets/images/book-cover.jpg` (2:3), update `src` in the book section |
| Book links | Two `REPLACE-WITH-...` links in the book section |
| Article images | `article-1.jpg` … `article-6.jpg` (square, ~800px), update each `src` |
| Medium links | `REPLACE-WITH-MEDIUM-URL-1` … `-6` |
| Email and profiles | Contact section: email, Fiverr, Upwork, LinkedIn, Medium |
| SEO / sharing | `canonical`, `og:url` and `og:image` in `<head>`. Add a 1200×630 `assets/images/og-image.jpg` |

Each article is one `<a class="article">` block: change its link, image, title, category and description in place. Keep descriptions to roughly 15–25 words and use compressed JPG/WebP images (under ~150 KB each) for fast loading. Update each image's `alt` text too.

## Notes
- Fonts (Cormorant Garamond, Lora) load free from Google Fonts, with Georgia as fallback. To self-host, download them and add `@font-face` rules.
- The hero headline overlaps the portrait on desktop and stacks beneath it on mobile for legibility.
