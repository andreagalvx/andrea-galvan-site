# andreagalvan.com

Personal brand website of Andrea Galvan, Creative Tech Founder of North Bloom Collective.

Static site. `index.html` holds the page, styles and scripts; images live in `img/`. Deployed on Vercel from `main`.

## Brand logos

The "Brands I've worked with" grid shows a logo tile for each company. Until a logo is added, the tile shows the brand name in italic. To add one, put the file in `img/logos/` (SVG or a transparent PNG) and add `logo:"img/logos/<file>"` to that brand's entry in the `work` list in `index.html`.  Optional flags: `pale:1` darkens very light logos in the grayscale view, `tall:1` gives stacked logos more height, `mid:1` is an in-between size. Logos show in grayscale and turn to full color on hover. Personal brands show initials instead of a logo.
