# SQRIVO

The holding page for [sqrivo.com](https://sqrivo.com), shown until the full company website launches.

![The SQRIVO holding page](assets/share.png)

SQRIVO Technologies is a new technology company. We plan to build software, intelligent systems,
games and robotics that solve real problems. *Curiosity Builds the Future.*

The page is one static file: plain HTML, CSS and JavaScript, with no build step. A squirrel peeks
out from behind circuit traces that draw themselves in, and signals run along them. It follows the
visitor's light or dark setting, has a pause button, and stays still for anyone who prefers reduced
motion. Its only outside requests are Google Tag Manager, which runs Google Analytics, and
Microsoft Clarity, which makes heatmaps and recordings of visits. The code for both is at the top
of `index.html`.

## Preview it

Open `index.html` in a browser, or run a local server:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: text, styles, drawing and animation |
| `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` | Browser tab and phone home screen icons |
| `assets/share.png` | Preview image shown when the link is shared |
| `assets/funnel-display.woff2` | Funnel Display font (licence alongside it) |
| `sitemap.xml`, `robots.txt` | Tell search engines which pages there are and that they may read them all |
| `brand/` | SQRIVO's logo, and cover images for its social profiles |

## Rights

The Funnel Display font is under the SIL Open Font License; its licence is in `assets/`. Everything
else is © 2026 SQRIVO Technologies. The SQRIVO name, logo and images may not be reused without
permission.
