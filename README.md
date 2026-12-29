# Web Effects Lab

10 standalone, zero-dependency interactive web effects built with HTML5 Canvas, SVG filters, CSS masks, scroll choreography, and lightweight physics — by [Dhvanil Patel](https://dhvanil.in).

## Effects

| # | Effect | Folder | Core Technique |
| :-: | :--- | :--- | :--- |
| 01 | **Paper Burn** | [`01-paper-burn/`](./01-paper-burn/) | Canvas 2D procedural burn rim, `destination-out` mask & embers |
| 02 | **Sunset Scroll** | [`02-sunset-scroll/`](./02-sunset-scroll/) | Scroll interpolation across daylight, golden hour & night |
| 03 | **Glass Shatter** | [`03-glass-shatter/`](./03-glass-shatter/) | Radial polygonal shards with gravity, spin & specular glints |
| 04 | **Silk Page** | [`04-silk-page/`](./04-silk-page/) | Verlet cloth physics grid with spring constraints & drag |
| 05 | **Flashlight Mode** | [`05-flashlight-mode/`](./05-flashlight-mode/) | CSS radial spotlight mask with pointer tracking & toggles |
| 06 | **Particle Text** | [`06-particle-text/`](./06-particle-text/) | Canvas pixel-sampled typography with spring scattering |
| 07 | **Pond Ripple** | [`07-pond-ripple/`](./07-pond-ripple/) | Expanding concentric water rings & ambient koi animation |
| 08 | **Portal Zoom** | [`08-portal-zoom/`](./08-portal-zoom/) | Scroll-driven architectural arch zoom & parallax reveal |
| 09 | **Ink Reveal** | [`09-ink-reveal/`](./09-ink-reveal/) | Organic ink splatter brush using `destination-out` compositing |
| 10 | **Liquid Glass** | [`10-liquid-glass/`](./10-liquid-glass/) | SVG `feDisplacementMap` refraction pill & draggable lens |

## Run Locally

No build step required. Serve the folder with any static server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` and explore all 10 demos.

## Author

- **Dhvanil Patel** — [dhvanil.in](https://dhvanil.in) · [LinkedIn](https://www.linkedin.com/in/patel-dhvanil-1427b6307/) · [GitHub](https://github.com/dhvanil1403-lab)
