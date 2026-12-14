# Solis Counselling

A WordPress-free recreation of `soliscounselling.ca` using only HTML, CSS/SCSS, and a few lines of JS.

## Description

A single-page brochure site:

- No forms, no database, no blog/feed, no search (the Yoast `SearchAction`
  in the original points at a WP search that no page links to).
- All copy and layout are static text blocks.
- Booking already happens off-site (Jane App) — the five “Book Now”
  buttons are plain external links and stay as-is.
- The only JavaScript behaviour is the mobile menu (WordPress’s
  navigation interactivity module), replaced here by ~30 lines in
  `js/main.js`.

## Structure

```
solis/
├── index.html        # semantic markup, SEO meta + JSON-LD kept by hand
├── css/style.css     # compiled output — this is what browsers load
├── scss/style.scss   # source; design tokens taken from the WP theme
├── js/main.js        # mobile-menu toggle only
└── images/           # webp and svg assets
```

Recompile after editing the SCSS:

```bash
npx sass scss/style.scss css/style.css
```

## How WordPress pieces were replaced

| WordPress piece                                                       | Static replacement                                                                                               |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Theme (`luxe-hair-salon`) global styles (`#global-styles-inline-css`) | Tokens in `style.scss`: primary `#10b981`, mono greys, spacing/font-size `clamp()` presets, 1200px content width |
| Block-library CSS (navigation, cover, buttons, columns…)              | Hand-written classes (`.hero`, `.btn`, grids) reproducing the same layout                                        |
| Self-hosted Open Sans / Lora / Bodoni Moda `@font-face`               | Google Fonts (same families for body/headings)                                                                   |
| `wp-content/uploads/...` images                                       | Local files in `images/` (see mapping below)                                                                     |
| Favicon PNGs (`cropped-icon-*.png`)                                   | `images/icon.svg` / `icon.webp` (already in the folder)                                                          |
| WP navigation JS module                                               | `js/main.js` toggle (Esc / link-click close, `aria-expanded`, focus handling)                                    |
| Yoast SEO meta + schema graph                                         | Kept manually in `<head>`; schema simplified                                                                     |
| WP-Optimize minified CSS, feeds, `wp-json`, speculation rules         | Dropped — not needed for a static page                                                                           |

## Image mapping (WP URL → local file)

| Page use                                              | WordPress file                                         | Local file                                                   |
| ----------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------ |
| Hero background                                       | `leaves-scaled.jpg.webp` (+ 5 `srcset` sizes)          | `images/banner.webp`                                         |
| About photo                                           | `sally.webp`                                           | `images/sally.webp`                                          |
| DBT / Gottman / Somatic / Compassionate Inquiry icons | `dbt.webp`, `gottman.webp`, `somatic2.webp`, `ci.webp` | `images/dbt.webp`, `gottman.webp`, `somatic.webp`, `ci.webp` |
| Favicon / logo (schema)                               | `logo-scaled.webp`, `cropped-icon-*.png`               | `images/logo.webp`, `images/icon.*`                          |

`images/self.webp`, `images/waiting.*` were unused by this page and are
copied over but not referenced.

## Small intentional deviations

- Phone and email in the Contact section are now `tel:` / `mailto:` links
  (plain text in WordPress).
- The mobile menu adds a “Book Now” button so a booking CTA stays
  reachable from the overlay (the hero “Book a session” button is the
  primary CTA; the header CTA was removed as redundant).
- Therapy grid goes 4 → 2 → 1 columns instead of WP’s abrupt 4 → 1 at 781px.
- Anchor scrolling is smooth (`scroll-behavior: smooth`) with a
  `prefers-reduced-motion` opt-out.

## Hosting

Drop this folder on any static host — no build step needed at deploy time:

- **Cloudflare Pages / Netlify / Vercel:** set root directory to this
  folder, no build command.
- **GitHub Pages:** push this folder as the site root.

Before pointing the real domain at it, update the absolute URLs in
`index.html` (`canonical`, OG tags, JSON-LD) if the domain changes, and
consider resizing `images/banner.webp` (6918×4612, ~1.5 MB) to ~2560px —
WordPress was serving a 2560w `srcset` variant.

## Preview

```bash
cd solis
python3 -m http.server 8765
# open http://localhost:8765
```
